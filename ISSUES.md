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
| 11 | A value that arrived quoted was sent with the quotes on. | `_clean_command` strips quoting from the value; N03 went from `"3.1416"` to `3.1416`. | N03 |
| 12 | Publishing needed a credential that could not be kept out of the model's context. | Repo-scoped SSH deploy key generated on the box; only the public half ever left it; nothing in the logs. Revoke instructions are in the artifacts repo README. | PB01, PB02, PB03, PB04 |
| 13 | Two copies of the agent could run at once. | Single-instance `flock` lock; the second copy exits. | O-series |
| 14 | The box accepted inbound traffic on every port. | ufw active, default deny incoming, only 22/tcp from the operator range. | - |
| 15 | Truncated or malformed JSON from a provider failed the whole task. | Lenient JSON extraction plus one re-sample. | L01, L03 |
| 16 | The run history had no record of which provider answered. | Run meta carries `provider_primary`, and TESTS.md prints it. | - |

## Open

| # | Issue | Evidence | Cases |
|---|---|---|---|
| 17 | When the model classifies a task-shaped message as "not a task", the agent does nothing, so no derivation is attempted even when the agent could answer. | G02 and G03 in the 16:40 full run: `sent: null` at 6.1s and 98.4s. Both pass when re-run alone (39.1s, 40.5s), so it is the classification path, not the derivation. | G02, G03 |
| 18 | Word-count and single-word formats are left to the model; L02 answered in six words when five were required. | `{"words": 6, "sent": "Data science uncovers meaningful insights daily"}` | L02 |
| 19 | A chart/PNG task ends in an error event instead of a produced file or an honest text answer. | `{"files": [], "texts": [], "errors": [{"event": "error", "key": "...:5100", "text": "Make a bar chart of the values 3, 7, 2 as a PNG named chart.png ..."}]}` | I01 |
| 20 | The Groq fallback is org rate-limited, so the two failover cases cannot be proved on demand. | `LLM answered by fallback3 (gpt-4.1-mini) after fallback2 did not`; both cases are classified inconclusive, not failed. | GF01, GF02 |

## Deliberately not fixing

| # | Issue | Reason |
|---|---|---|
| 21 | The agent retries a rate-limited provider with backoff before falling through, which costs time on a short task window. | The retry is what makes a rate limit survivable at all, and the chain now leads with AI Pipe, the provider that answers, so the cost is rarely paid. Removing it would turn a temporary 429 into a lost task. |
| 22 | An answer that cannot be derived is sent as the model's answer rather than withheld. | A withheld answer and a wrong answer both score zero, but the wrong one gets the bot's feedback, which the retry loop can use. Silence gets nothing. Hashes are always derivable, so the hash protection is unaffected. |
