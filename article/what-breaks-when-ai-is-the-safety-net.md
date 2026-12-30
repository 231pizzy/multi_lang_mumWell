# What breaks when your AI is the safety net: lessons from building MumWell

*MumWell is a multilingual maternal mental health platform with an AI companion, a 90-day recovery programme and voice consultations. These are the failures that shaped how it handles AI dependencies, including the ones I got wrong.*

---

Two things were true on the day I rebuilt MumWell's backend. Neither AI key worked, and both failures were my fault.

The Gemini key had been hardcoded in source. Google detected it, treated it as leaked and disabled it. The OpenRouter key returned `User not found`. The therapist chat, the 90-day programme generator, the specialist recommendations and the consultation reports all depend on a model, and for a while none of them could produce a word.

That is an unusual place to start an article on resilient AI, but it set the terms for everything after. MumWell supports mothers through pregnancy and the postpartum period, some of whom are in genuine distress when they type to it. In that setting "the AI is down" is a safety question as well as an availability one. This article is about what I changed because of that, what I deliberately did not build, and one gap I found in my own code while writing it.

## What MumWell depends on

Every text-based AI call, from chat to programme generation to report writing, goes through one function, `generateText`, in a single file. Behind it sit two interchangeable providers: Google's Gemini API (`gemini-2.5-flash`) and OpenRouter, which defaults to routing to the same model. Voice consultations run separately, in the browser, through Vapi, which wires together Deepgram Nova-2 for speech recognition, GPT-4o for the conversation, and either Vapi's own voice (English) or Azure neural voices (Swedish, German, French, Spanish).

```text
Browser ──► Express API ──► llm.js ──► Gemini  (or OpenRouter, chosen by config)
   │
   └──► Vapi ──► Deepgram Nova-2 ─► GPT-4o ─► voice (Vapi / Azure)
```

Callers never see a provider. They pass `{ system, prompt, json, temperature }` and get text back, or an `HttpError` with a translated message. That boundary is the most useful decision in the codebase, and it was cheap: about 100 lines, no framework.

## 1. A leaked key is also an outage

The first lesson was about secrets, and it is the least glamorous. A key in source control is a ticking dependency, because the provider may revoke it without warning and you find out when users do. The fix was boring: keys live in `server/.env`, the server refuses to start without a valid configuration, and when no provider is configured every AI route returns a clean 503 (`ai.notConfigured`) instead of throwing deep inside a request.

If your only provider can be taken away by an automated scanner, you don't have a provider. You have a loan.

## 2. The free tier is a design constraint

After the rebuild, the 90-day programme generator started failing with "AI service unavailable". The cause was not an outage. We were on Gemini's free tier, which allows 5 requests per minute for `gemini-2.5-flash`, and that quota is shared by every feature in the product.

The generator asked for 90 days of content in six parallel batches of 15 days. Six requests in one burst against a limit of five per minute meant at least one got a 429, and a single failed batch failed the whole programme, because a half-written plan is worse than none.

The fix, in the commit titled "fixed 90 days programme generation issue", had three parts:

- **Fewer, larger batches.** Batches of 30 days mean three parallel calls, safely under five.
- **Honour the provider's own advice.** Gemini's 429 body says how long to wait (`"retryDelay": "24s"`). `llm.js` parses that, or a `Retry-After` header, into `retryAfterMs`, and the retry loop sleeps exactly that long plus half a second.
- **Cap the wait.** If the provider asks us to wait more than 65 seconds, we stop and fail. A wait that long means a daily quota, not a per-minute one, and sitting through it would hold a user's request open for nothing.

Generation now takes about 100 seconds. That is slow, and it is also the honest cost of staying inside a quota. One thing I want to be clear about is why a fallback provider would not have solved this. Switching to OpenRouter on a 429 would have hidden a capacity problem, bought a second bill, and sent a mother's health profile to a second company. Respecting the retry delay was the better engineering choice and the better privacy choice.

## 3. Models return almost-valid JSON

The programme generator and the therapist both ask the model for JSON. Gemini is told to return `application/json`, and I still don't trust the result, for three reasons that came up in practice:

1. Responses sometimes arrive wrapped in a Markdown fence or with a sentence of prose around them. `parseJsonResponse` strips fences and falls back to extracting the outermost `{ ... }`.
2. A model asked for exactly 30 days will occasionally return 29, or skip a field on day 17. Each entry is normalised, and a missing or incomplete day throws, which triggers the batch retry instead of shipping a hole in the plan.
3. The model will sometimes use em dashes after being told not to. A `stripDashes` pass on every output string is a small, ugly, effective fix, and I'd rather have it than argue with the prompt.

The therapist has one further layer. If the structured reply fails to parse, the server makes a second call asking for plain text and substitutes a neutral analysis object (`riskLevel: 0`). The mother gets an answer rather than an error. But notice what that substitution does: it gives up the model's risk assessment. Which brings me to the part I care about most.

## 4. In a health product, the model cannot be the only safety signal

Mother-facing AI that decides, alone, when to escalate is a single point of failure that also happens to be non-deterministic. So crisis detection in MumWell has two independent paths:

- The model rates each message from 0 to 10 for risk, and 7 or above triggers escalation.
- A keyword backstop (`safety.js`) checks every message against regular expressions in all five languages, regardless of the user's UI language, because people write in whatever language they feel things in. It covers suicidal statements, self-harm and statements about harming a baby.

Either signal is enough. When a crisis is detected, the server emails a helpline contact with the context a responder needs, enforces a cooldown against repeat alerts, and the reply itself is steered by a safety protocol in the system prompt. One of the tests exists purely to pin this down: *flags crisis language even when the model under-rates risk*.

The voice path goes further. During a call, each finished sentence the mother says is posted to the server, which runs only the keyword check (no LLM in the loop) and, on a hit, alerts the helpline immediately and injects a system message into the live call so the voice model follows the safety protocol. If that check request fails, the client swallows the error on purpose, because the end-of-call report re-checks the whole transcript. The alert is delayed in that case, not lost.

The design principle is simple to state: the cheapest, most deterministic check should be the one that cannot be taken down by a provider. A regular expression has no rate limit.

### A gap I found while writing this

I set out to claim that the keyword backstop works "even if the model call fails". It's what the comment in `safety.js` says. Then I traced the chat path to confirm, and it doesn't, quite.

In `generateTherapistReply`, the keyword check runs after the model call. If the structured call fails, there is a plain-text retry, which is fine. But if that also fails, because the provider is down or the key is dead, `generateText` throws a 502, the controller never reaches the crisis logic, and a message such as "I want to die" produces an error toast and no helpline email. The voice path doesn't have this problem, because it never involved the model. The chat path does.

The fix is small: run `crisisMatches(message)` and raise the alert before calling the model, so escalation never depends on the provider, and return a static, translated crisis-resources reply if generation fails. I mention it because it is the best argument in this article for the principle above, and because I only found it by writing the argument down. Writing is a decent code review.

## 5. Why I didn't build a runtime fallback (yet)

Most articles on this topic show a primary/fallback pair and a `try/catch`. MumWell has the abstraction that makes that possible, but it selects one provider from configuration (`LLM_PROVIDER`, or whichever key is present) and does not switch mid-request. That was deliberate for now, for three reasons:

**Prompts don't port.** Our system prompts encode tone, safety behaviour and a strict JSON contract. A different model behind the same prompt can follow the contract less reliably or soften a safety instruction. Today OpenRouter routes to the same Gemini model by default, so behaviour is close, but the moment the fallback is a different model family it needs its own evaluation, not just an API key.

**Data governance changes with every hop.** See the next section.

**Most of our failures weren't outages.** They were a revoked key, a quota and malformed output. A second provider fixes none of those. Better handling of each did.

If I add runtime failover, this is the shape I'd want, including the parts the usual example leaves out: classification of the error, a total deadline instead of per-call timeouts that add up, and a record of which provider answered.

```js
const TOTAL_BUDGET_MS = 20_000;

function isRecoverable(err) {
  // Timeouts, 5xx and network errors may succeed elsewhere.
  // 401/403 (bad key) and 400 (bad request) will not, and must page a human instead.
  return err.name === "TimeoutError" || err.status >= 500 || err.code === "ECONNRESET";
}

export async function generateWithFailover(request, providers) {
  const deadline = Date.now() + TOTAL_BUDGET_MS;
  let lastError;

  for (const provider of providers) {
    const remaining = deadline - Date.now();
    if (remaining <= 0) break;
    try {
      const text = await provider.call(request, AbortSignal.timeout(Math.min(remaining, 12_000)));
      logger.info("LLM answered", { provider: provider.name, fallback: provider !== providers[0] });
      return text;
    } catch (err) {
      lastError = err;
      // A 429 is a capacity signal: honour Retry-After in the caller, don't hop providers.
      if (err.status === 429 || !isRecoverable(err)) throw err;
      logger.warn("LLM provider failed", { provider: provider.name, status: err.status });
    }
  }
  throw lastError ?? new HttpError(502, "ai.unavailable");
}
```

Two details matter more than the loop. The deadline is shared across every attempt, because a 12-second timeout, three retries and a fallback call can quietly add up to a minute while a worried user watches a spinner. And 429s are excluded from failover on purpose, for the reason in section 2.

## 6. Data governance is the real fallback question

For a health product, "will the fallback answer?" is the second question. The first is "who now holds this text?"

Our privacy documentation lists Google (Gemini API) as the processor for text generation and Vapi and its speech providers for voice. That list is the contract with users, and any provider the code can route to has to be on it. OpenRouter is a router: requests pass through it to an upstream provider, and each hop is a processor with its own retention rules. Before enabling it in production I would need to settle:

- A data processing agreement with every provider that can see prompts, and an updated privacy policy naming them.
- Where each one stores and processes data, given that MumWell's users and its GDPR obligations are not confined to one region. (Our MongoDB cluster is in the EU; our Postgres database is in the US, which I have already flagged as a transfer question.)
- Whether the router can be pinned to specific upstream providers and told not to use prompts for training. OpenRouter documents provider-routing controls for exactly this, and I would configure them before sending a single real message.

The free tier raised the same issue earlier than I expected. Google's terms allow prompts on the free tier to be used to improve its products, which is incompatible with the privacy policy we publish for health data. Moving to a paid tier wasn't a cost optimisation. It was a compliance requirement that happened to arrive disguised as a rate limit.

Smaller choices follow from the same thinking. Chat sessions are deleted automatically 24 hours after the last message. Account deletion erases data from both databases and is covered by a test. AI routes are rate limited per user (20 a minute) so one account cannot burn the shared quota. And the legal pages are marked as drafts for a lawyer, because they are.

## 7. Voice: five dependencies and no fallback

I'd rather be plain about this one. A voice consultation depends on the browser microphone, Vapi, Deepgram, GPT-4o and a voice provider, and MumWell has no fallback for any of them.

What it does have is graceful failure around them. If the call can't connect, the client says so and returns to the start screen instead of hanging. A missing public key shows a configuration message rather than a broken call. Ending a call has a three-second safety timer in case the SDK never fires its end event, so the user is never stuck on "generating". The report is generated once, however the call ended, and an empty transcript produces a friendly note, not a blank report. And the crisis path I described above doesn't rely on any of the AI vendors.

A degraded text mode, where a failed call offers to continue the same conversation as chat, is the obvious next step and not built yet. Voice latency compounds across the pipeline in a way text doesn't: each stage adds delay, and a pause that is acceptable in a chat window feels like abandonment on a phone call. Until we have real latency data per stage, I'd rather ship a call that ends cleanly than a fallback I haven't measured.

## 8. What I'd tell someone starting today

1. **Put every model call behind one function.** The 100 lines of `llm.js` made quota handling, error translation and testing a single-file problem. Tests swap the provider through an override and never touch the network.
2. **Treat provider errors by kind.** A bad key needs a human, a 429 needs patience, a 503 may need another route, and invalid JSON needs a retry. One `catch` that does the same thing for all four is how you hide the lesson.
3. **Assume structured output is a request, not a guarantee.** Validate every field you use.
4. **In sensitive domains, never let the model be the only guard.** Deterministic checks first, model second, and trace the failure path, not only the happy one.
5. **Ask who holds the data before you ask who answers.**

I expected this project to teach me about prompts and models. It mostly taught me about quotas, keys, error handling and the order in which a safety check runs. Those are less exciting topics, and they are where the real incidents were.

---

*About the author*

Obiora is a Senior Software Engineer working on AI engineering, backend architecture and production-ready software, with experience in AI-enabled digital health products and fintech platforms. Follow more engineering insights at **Engineering with Obiora**.
