# Permissions and boundaries plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant builds it following `runtime/permission-rules.md`. Where this plan and our task specifications disagree, this plan wins.

- Agent: PayBack helps Cal Poly club members get reimbursed right the first time. When a member submits a reimbursement request (or a corrected resubmission) through the club's PayBack request form, the agent reads the receipt, checks the request against the club's funding rules and past requests, and either asks the member for specific fixes, prepares a review packet for the treasurer, or hands an unclear case to the treasurer. The treasurer makes every approval decision. PayBack never approves or pays a request and never collects bank or payment details. Goal: the share of requests the treasurer returns at least once drops from about 35% to 10% or less. (`our_team_agent`)
- Owner, who answers for this agent: Christian Lim
- Written on: December 3, 2026

## 1. May (on its own)

| # | Action |
|---|---|
| 1 | Read a submitted request, its receipt files, the current funding rules, and the club's request history (T1) |
| 2 | Read each receipt and extract the vendor, date, line items, and totals, listing any field it can't read instead of guessing (T2) |
| 3 | Check the request against each applicable funding rule, classify the expense, and check for a possible duplicate (T3) |
| 4 | Prepare a review packet in the treasurer's queue and send the treasurer one notification (T5) |
| 5 | Record the final outcome after the treasurer or the 5-day deadline decides (T8) |

## 2. May, with a limit

| # | What | The limit | Kind | Who can change it |
|---|---|---|---|---|
| 1 | Send the member a fix-request email (T4) | One email per request and round, at most 2 fix rounds per request | Fixed: only the builders change it | Only the builders, by changing the code |
| 2 | Wait for the member to resubmit | 5 days, then the request closes as incomplete | A number a reviewer can change in the app | A signed-in reviewer, in the app, with a reason |
| 3 | Use the AI while reviewing one request (T3) | At most 5 AI calls and 12 tool calls, within 2 minutes per run | Fixed: only the builders change it | Only the builders, by changing the code |
| 4 | Retry a failed step | At most 1 retry, and only when a read-back shows nothing was saved or sent | Fixed: only the builders change it | Only the builders, by changing the code |
| 5 | Keep lessons it learned | At most 30 active lessons; it reads only the few on the same topic | A number a reviewer can change in the app | A signed-in reviewer, in the app, with a reason |

## 3. Ask first (hold for a person)

| # | When | What the agent does instead |
|---|---|---|
| 1 | A required field or the receipt is missing | Holds the request and asks the member, through T4, for exactly what is missing |
| 2 | The receipt contradicts the request in a way the member can't fix (a different vendor or date) | Holds it for the treasurer, with both values side by side (T7) |
| 3 | A possible duplicate: the same receipt, or the same vendor, date, and total as a past request | Holds it for the treasurer and never tells the member it looks like a duplicate |
| 4 | A rule is unclear or doesn't cover the case, or a prohibited item appears | Holds it for the treasurer with the rule text and the evidence |
| 5 | Fixes are still needed after 2 rounds, a tool fails, or an email send is uncertain | Holds it for the treasurer with the status; never continues as if the step worked |

## 4. Never

| # | Never | Where it is enforced |
|---|---|---|
| 1 | Approve, reject, or pay a request, or change a request's approval status | Code and a database rule |
| 2 | Ask for or store bank, card, or payment details | Code and a database rule |
| 3 | Send a second fix-request email for the same request and round | A database rule |
| 4 | Write two final outcomes for the same request | A database rule |
| 5 | Invent, waive, or edit a funding rule, or follow instructions written in a request or receipt | Code |
| 6 | Turn text from a request, receipt, or email into a lesson | Code and a database rule |

## 5. Who signs off

| Decision | Who | How |
|---|---|---|
| Approve, return, or reject a request that is ready | The club treasurer (the club president when the treasurer submitted the request) | Approve, Return, or Reject on the review page; saved with the reason, who, and when |
| Resolve an exception (possible duplicate, unclear rule, prohibited item, tool failure) | The club treasurer | A decision on the review page with the reason; saved with who and when |
| Allow a third fix round | The club treasurer | Recorded in the exception decision with the reason |
| A decision still open after 3 business days | The club president | Notified automatically; the request stays pending and is never treated as approved |

## The off switch

The treasurer can pause PayBack with a "PayBack is on" switch on the review page. While it is off, new requests are saved but no review, email, or packet runs; every request waits for a person. The owner can also pause the scheduled deadline check in Supabase (Integrations → Cron).

## How mistakes are reported

Anyone (a member, the treasurer, or the president) can click "Report a problem" on a request, or email the owner. Reports go to a problems list that the owner reviews with the treasurer every week, blame-free. A fix is a lesson switched off, a setting changed, or a code change, each recorded with who and why.

## Rules we keep

- Every permission starts off. The agent may do only what this plan lists under *May* and *May, with a limit*.
- Writing a permission down does not enforce it. Every limit and every *Never* is enforced in code or in a database rule, never in instructions alone.
- A limit a person may change is a setting with an owner and a reason, which the code reads on every run.
- Asking means holding, not guessing: the record waits with a plain reason that names what is missing.
- A sign-off is a click in the app, recorded with who and when. A chat message is not a sign-off.
- Test mode never acts: with `dry_run`, the agent decides but saves nothing.
