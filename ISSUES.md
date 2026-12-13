# TDS P2 agent - issues found 2026-12-13

One row per issue found while testing the agent today. Status is one of **fixed and proved**, **open**, or **deliberately not fixing** with the reason. Evidence is what the run or the box actually printed; case ids are the suite cases that cover the issue and can be re-run with
`cd /tmp/h && CODE_DIR=/opt/tds-p2-agent /opt/tds-p2-agent/venv/bin/python suite.py <ID>`.

## Fixed and proved

| # | Issue | Evidence | Cases |
|---|---|---|---|
| 1 | The submit counter counted inline-button presses as submissions, so a real task at 02:56 was treated as already submitted and never answered. | Replayed proof after the fix produced `/answer awake-995b75d7df 3a365d8a32e8bab4c1a4b742cf552c3f31c8a0d9`; presses now have their own counter and never spend the daily submit budget. | B01, B02, B03, B04, B05 |
| 2 | The button-press cap could stop a real choice question from being answered. | At the cap the agent still presses and logs `over_budget_press` (audit line: `{"event": "over_budget_press", "label": "Option A", "presses": 3}`). | B03 |
| 3 | A restart lost the task that was in flight. | `recover_inflight` resumes from `state/state.json`; the service was restarted 6 times today with no task lost. | R01, O-series |
| 4 | `!status` showed a commit that was not the code running. | Fingerprints of the deployed files are compared with the recorded run; a mismatch prints "against older code than what is deployed". | TS02, TS03 |
| 5 | A subset run could stand in for the full suite in `!testsummary`. | Run history now records scope; `!testsummary` reports only the last FULL run and lists subsets separately. | TS02, TS03, TS04, TS05 |
| 6 | The traceability gate only ran on the verified path, so an answer the checker rejected was sent unchecked. | Pre-fix G01 transcript: `VERIFIED False UNTRACEABLE None KIND None`, and a fabricated hash went out. The gate now runs on both paths. | G01, G07, TR04 |
| 7 | Model-authored stdout counted as evidence, so a model that printed its own invented hash satisfied the gate. | `evidence.py` re-derives the value; program output is never evidence. G07: model said `e3f3a7e4...`, agent sent its own `0d689eb9...`. | G06, G07 |
| 8 | A faithful derivation of the wrong content passed (the hash of an empty file the model created). | The task's stated content is now the only acceptable source; empty-file tasks hash zero bytes. G04 passes with `e69de29b...`. | G04 |
| 9 | The agent withheld instead of answering whenever it could not reproduce the model's value. | The derivation is now tried first and wins; when it is unavailable the model's answer goes out labelled `answer_underived`. | G02, G03, C02, TR04, N03 |
| 10 | No derivation existed for tables, factorials, ratios or percentages, so CSV and numeric tasks were refused. | `evidence.py` now parses the table in the message and computes sum, mean, count, group totals, missing values, fenced blocks, factorials, ratios and percentages itself. | C01, C02, C04, C05, C06, N05, N06 |
| 11 | A value that arrived quoted was sent with the quotes on. Fixed twice: `_clean_command` strips quoting from a submit command, and `_strip_quotes` strips a wrapping quote pair from the answer text itself (the model sometimes puts the value in the answer field). | N03 went from `"3.1416"` to `3.1416`; final run `{"sent": "3.1416", "expected": "3.1416"}` 22.9s on re-run. | N03 |
| 12 | Publishing needed a credential that could not be kept out of the model's context. | Repo-scoped SSH deploy key generated on the box; only the public half ever left it; nothing in the logs. Revoke instructions are in the artifacts repo README. | PB01, PB02, PB03, PB04 |
| 13 | Two copies of the agent could run at once. | Single-instance `flock` lock; the second copy exits. | O-series |
| 14 | The box accepted inbound traffic on every port. | ufw active, default deny incoming, only 22/tcp from the operator range. | - |
| 15 | Truncated or malformed JSON from a provider failed the whole task. | Lenient JSON extraction plus one re-sample. | L01, L03 |
| 16 | The run history had no record of which provider answered. | Run meta carries `provider_primary`, and TESTS.md prints it. | - |
| 17 | A task-shaped message the model calls "not a task" got no answer even when the agent could derive the value itself. Fixed: for a course-bot message with a derivable exact value the derivation now runs before the not-a-task short circuit, and the answer goes out on the derived path (audit stage `derived_without_task`). | Normal run, not a re-run: G02 `{"expected": "78cb4b04...", "sent": "78cb4b04..."}` 36.2s; G03 `{"expected": "cdf0ce09...", "sent": "cdf0ce09..."}` 35.0s. | G02, G03 |
| 18 | A word-count format stated by the task was left to the model; L02 answered in six words when five were required. Fixed: `guards.word_count_required` reads the stated count and the agent enforces it on its own answer (audit stages `word_count_trimmed` / `word_count_retry` / `word_count_checked`). | `{"words": 5, "sent": "Data science reveals patterns everywhere."}` 9.2s | L02 |
| 19 | A chart/PNG task ended in an error event instead of a produced file or an honest answer. Fixed: the per-call LLM deadline was shared across the whole provider chain, so the primary model using its 60s left no time for the fallbacks; the deadline is now per provider and still bounded by the task budget. | `{"files": ["/opt/tds-p2-agent/state/outbox/20261213-173215-chart.png"], "texts": ["/answer chart done"], "errors": []}` 120.0s | I01 |

## Open

| # | Issue | Evidence | Cases |
|---|---|---|---|
| 20 | The Groq fallback is org rate-limited, so the two failover cases cannot be proved on demand. Not a code defect; both cases are classified inconclusive, not failed. | `LLM answered by fallback3 (gpt-4.1-mini) after fallback2 did not` | GF01, GF02 |
| 23 | A model call can now take up to one per-provider slice per provider in the chain (3 x 60s) instead of 60s in total. | Accepted deliberately: the total is still bounded by the task budget (`deadline_seconds`), and without it a slow primary starved the fallbacks (issue 19). | I01, GF01, GF02 |
| 24 | The AI Pipe primary started returning `429 You exceeded your current quota` during the final run, so most tasks were served by the Groq fallback and a few ran long enough to end with no answer (L04 in the final run). Not a code defect; it is the account's provider quota. | Final run: `L04 FAIL (111.0s) single uppercase word`, `{"sent": null}`; the same case passes alone in 164.8s with `{"sent": "SOMETIMES"}`. Log shows the 429 and `LLM answered by fallback3 (openai/gpt-oss-120b) after primary did not`. | L04, GF01, GF02 |

## Deliberately not fixing

| # | Issue | Reason |
|---|---|---|
| 21 | The agent retries a rate-limited provider with backoff before falling through, which costs time on a short task window. | The retry is what makes a rate limit survivable at all, and the chain now leads with AI Pipe, the provider that answers, so the cost is rarely paid. Removing it would turn a temporary 429 into a lost task. |
| 22 | An answer that cannot be derived is sent as the model's answer rather than withheld. | A withheld answer and a wrong answer both score zero, but the wrong one gets the bot's feedback, which the retry loop can use. Silence gets nothing. Hashes are always derivable, so the hash protection is unaffected. |

## Temporary change: provider order for tonight (2026-12-13, 20:06 IST)
The chain is groq -> aipipe -> gemini until the quotas recover. Before tonight it was aipipe -> gemini -> groq.

Why: AI Pipe answered "429 You exceeded your current quota" on nearly every call today, and the Gemini key is out until 13:30 tomorrow. With that order a task tonight spent a minute or more in retries before reaching the provider that actually answers, and on a short task window that is the difference between an answer and no answer. The exact-value protection does not depend on which provider answers: the agent derives hashes and numbers itself, so a fallback answer cannot smuggle in a fabricated value.

How it was done: the .env file only. The three provider blocks were rotated in place (LLM_*, LLM2_*, LLM3_*), with the keys moved with them. No code change, no new provider, no change to retry or deadline settings. The startup banner now prints the chain, so the order is visible in the log on every start.

How to restore: put aipipe back as primary, gemini second, groq third, then restart. The pre-change file is at /opt/tds-p2-agent/.backup-20261213-143206/env. Restore it, restart, and confirm the banner shows aipipe -> gemini -> groq.

Status: temporary, to be reverted when the AI Pipe and Gemini quotas recover (Gemini after 13:30 on 14 December).

Suite note for the same change: GF01 and GF02 assert that groq answers when it is a fallback, which is not true while groq is the primary; they now report a skip with the reason instead of failing on a moved chain (GF02 also compared a provider dict to a string and could never pass, fixed). NA01 needed three stubbed model replies because the solver asks more than once for one task; the agent side was correct.
