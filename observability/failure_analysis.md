# Failure analysis

A practical loop for diagnosing bad agent runs.

## Triage by class

| Symptom | Likely class |
|---|---|
| Agent gives up early | Loop guardrail trip / refusal |
| Wrong tool / wrong args | Tool selection / schema |
| Right tool, wrong outcome | Tool itself / model misread of output |
| Loops forever | Repeat detection broken / no progress signal |
| Fabricates citations / facts | Memory / RAG quality |
| High cost, low value | Loop length / oversized model on easy tasks |
| Inconsistent across runs | Sampling temperature / underspecified prompt |

## Investigation flow

1. **Pull the trace.** Start with span tree; look for unusual durations or missing children.
2. **Check guardrails.** Did one trip silently? Was a tool call refused?
3. **Read the model's reasoning.** Where did it diverge?
4. **Compare with a successful run** of the same task — diff inputs, span structure, decisions.
5. **Reproduce locally** with the captured inputs.
6. **Add a regression eval case** so it can't recur silently.

## Reproducing the run

Step 5 above — *reproduce locally with the captured inputs* — is where most investigations stall.
A span tree tells you what the model answered; it does not let you run the failure again. Re-running
the agent live gives you a *different* run, because the model need not make the same choices twice.

The technique that closes the gap is an HTTP fixture, the same one `VCR` and `Polly.JS` have used
for API tests, applied at the one boundary every agent has: the call to its model provider.

**Record.** Launch the agent as a child process with its provider origin pointed at a local proxy,
and store the request and response **bytes** — streamed frames and tool-call arguments included, not
a parsed summary. Nothing is imported into the agent, so the run you captured is the program as it
really ran rather than an instrumented variant of it.

**Replay.** Run the same command again with the proxy serving the recording. The agent executes its
own control flow and its own tool dispatch; only the provider's answers come from the trace. The
verdict is countable rather than impressionistic — how many exchanges were reused, how many matched
byte for byte, how many diverged, how many requests had no recorded counterpart:

```
info replaying exchanges=6 egress=blocked
info replay.done reused=6/6 exact=6 divergences=0 exit=0
```

What this buys an investigation:

- The failure reproduces **on someone else's machine, with no API key and no spend** — so a bug
  report can carry the run rather than a description of it.
- The same recording becomes a regression case for step 6 that costs nothing to run in CI.
- A request that drifts between runs is *reported* rather than silently matched, which is often the
  finding itself: a prompt carrying an absolute path, a session id, or a timestamp is a reproducibility
  bug in the agent, and the diff size points straight at it.

### Four things it does not do

- **It is not a determinism result.** The model is not being re-asked; its recorded answers are
  served back. Whether a *fresh* run fails the same way is a different question, and needs real runs.
- **It is not a sandbox.** Blocking provider egress does not stop the agent's own tool calls, which
  execute for real — a recorded step that ran `curl` runs it again. Isolate with a container if the
  run touched anything outside the working tree.
- **It does not capture every harness.** An agent that reads no base-URL variable and pins its own
  origin needs TLS interception, and some cannot be reached at all. An empty trace means the harness
  was not captured, not that nothing happened.
- **It does not make the trace safe to share.** A recording holds whatever the run held. Scrub before
  sending one anywhere, and treat scrubbing as best-effort — it can match key shapes and high-entropy
  strings, not know that a hostname is confidential.

Implementations: [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) does this for agent
harnesses and frameworks; [Docker Cagent](https://github.com/docker/cagent) uses the same
proxy-and-cassette model. The prior art is [VCR](https://github.com/vcr/vcr) and
[Polly.JS](https://github.com/Netflix/pollyjs).

## Common root causes

- **Tool description vague** → model misuses tool. Fix description and reprompt.
- **No success criteria in skill** → model declares any output a win. Add criteria.
- **Memory poisoning** → model "remembers" something injected. Curate, eval.
- **Bad output schema** → downstream parsing fails. Strict schema + retries.
- **Context bloat** → relevant info pushed out of window. Distil + retrieve.

## Postmortems

For incident-class failures (data loss, customer impact, cost incident):

- Timeline (from traces)
- Direct cause
- Contributing factors
- What we change (guardrail / eval / prompt / tool)
- Action items with owners + dates

Save in `memory/decisions/` so future-you and future-agents inherit the lesson.
