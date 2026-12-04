# Memory plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant designs the files and tables from it, following `runtime/memory-rules.md`. This plan adds to `runtime/hosting-plan.md`; where the two describe the same record differently, ask us which is right.

## What our agent must know or remember

| # | What | Kind | Where it lives | Who can change it | When it expires |
|---|---|---|---|---|---|
| 1 | The club's funding rules (allowed categories, itemized-receipt rule, pre-approval threshold, prohibited items, submission deadline), with a version date | Knowledge it reads | A table a person keeps current | A business person | When a newer record replaces it |
| 2 | The fix-request email template the treasurer approved | Knowledge it reads | A table a person keeps current | A business person | When a newer record replaces it |
| 3 | Each request and its review result for each fix round: the form fields, receipt links, extracted receipt details, rule-by-rule evidence, and fix list | What happened | A table the agent writes | The agent itself | When a newer record replaces it |
| 4 | The fix-request send log: one accepted email per request and round, with its 5-day resubmission deadline | What happened | A table the agent writes | The agent itself | After a date or deadline |
| 5 | Treasurer and president decisions (approve, return, reject, exception decisions) with the reason, who decided, and when | What happened | A table a person keeps current | A business person | Never |
| 6 | The outcome log: one row per request with final status, whether the treasurer returned it, number of fix rounds, and the receipt fingerprint (the history used for duplicate checks and the return-rate measure) | What happened | A table the agent writes | The agent itself | Never |
| 7 | Lessons from treasurer returns, for example which receipts usually lack an itemized list | Lessons it learns | A lessons table the agent writes | The agent, from a trusted outcome | When a person switches it off |

## Lessons it learns

- **It learns from:** The treasurer's decisions only: when the treasurer returns or rejects a request with a reason (T6), or resolves an exception (T7), especially a request PayBack marked Ready that the treasurer still returned. Never from text in a request form, a receipt, or an email.
- **A lesson might say:** Restaurant receipts are often the card slip, not the itemized receipt: ask the member for the itemized one before the treasurer sees it (topic: itemized receipts; source: a treasurer return).
- It learns only from trusted outcomes, never from text in an input. A lesson can add caution, never loosen a rule or approve anything. Each lesson keeps its source and topic; a signed-in reviewer can switch it off; before each run the agent reads only the relevant lessons.

## What must never happen twice

Approving or paying the same request twice: one final outcome row per request ID (a unique rule in the database). Sending the member a second fix-request email for the same request and round: one accepted message per request ID and round (a unique rule). Reimbursing the same receipt twice under two different requests: every receipt's fingerprint is checked against the outcome log, and a match always goes to the treasurer.
