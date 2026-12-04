# Hosting plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant turns it into a GitHub Pages website and a Supabase backend, following `runtime/hosting-rules.md`. Where this plan and our task specifications disagree, this plan wins.

## Our project

- GitHub repository: https://github.com/ChrisLim7/BUS4498_Team_Build
- Our agent’s folder: `our_team_agent` (our plans are in `our_team_agent/runtime/`)
- Supabase project: https://jyttykrgkvnfugkhjfts.supabase.co
- Owner of the repository and the Supabase project: Christian Lim (@ChrisLim7)
- Teammate: Theo Sainte-Agathe (@TheoSainteA), a collaborator on GitHub and a Developer in the Supabase organization
- We say “I’m working on it” and “pushed” in: our group text. One of us works at a time.

## What our agent does

PayBack helps Cal Poly club members get reimbursed right the first time. When a member submits a reimbursement request (or a corrected resubmission) through the club's PayBack request form, the agent reads the receipt, checks the request against the club's funding rules and past requests, and either asks the member for specific fixes, prepares a review packet for the treasurer, or hands an unclear case to the treasurer. The treasurer makes every approval decision. PayBack never approves or pays a request and never collects bank or payment details. Goal: the share of requests the treasurer returns at least once drops from about 35% to 10% or less.

## Our tasks

Use the tasks in our task specifications: `our_team_agent/agent/workflow-of-tasks.md` and `our_team_agent/agent/task-specs/`.

## Who can see or change what

Members (signed in with their Cal Poly email) can submit requests, upload receipts, read the club's funding rules, and see the status of their own requests only. The treasurer (signed in) sees every request, the review queue, review packets, exceptions, the outcome log, and the lessons, and is the only person who can approve, return, or reject a request, edit the funding rules and the fix-request template, or switch a lesson off. The club president (signed in) sees overdue cases and decides when the treasurer submitted the request. The agent reads requests, receipts, rules, and history, and writes review results, fix requests, packets, outcome rows, and lessons, but cannot change an approval status. Visitors who are not signed in see nothing.

## External tools and applications

| # | Tool or application | What the agent uses it for | What it does with it | Most sensitive data it touches | How it connects |
|---|---|---|---|---|---|
| 1 | Anthropic API (Claude) | Reads each receipt image or PDF and extracts vendor, date, line items, and totals (T2), and reviews the request against the funding rules (T3) | Reads from it | Confidential | An API key (in Supabase Secrets) |
| 2 | Email service (send API, such as Resend) | Sends the member one fix-request email per round (T4) and sends the treasurer one notification per review packet (T5) | Sends with it | Internal | An API key (in Supabase Secrets) |

## Files people upload

Members upload receipt files (PDF, JPG, or PNG) with each request. They are stored in a private Supabase Storage bucket that only the agent and the treasurer can read. Any card digits on a receipt are ignored and never stored, and the form has no fields for bank or payment details.
