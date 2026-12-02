---
name: enrich
description: Enrich a Google Sheet of companies or people with the TANDA enrichment service - company research (website, LinkedIn, description, any custom question), finding decision-makers, verified work emails, and LinkedIn connections / last activity. Use when the user asks to enrich, research, find people/contacts/decision-makers/emails, verify emails, or get LinkedIn stats for rows in a Google Sheet, or asks about the status, cost, platform credits or results of an enrichment job.
---

# TANDA enrichment

The work runs on the TANDA enrichment service through the **tanda-enrichment** connector (tools:
`plan_enrichment`, `start_enrichment`, `get_enrichment_status`, `cancel_enrichment`, `list_enrichments`,
`get_allowance`). If those tools are missing, tell the user to connect it: Customize → Plugins →
tanda-enrichment → Connectors → Connect, and sign in with the email TANDA added to their account
(one-time code). Never try another way to enrich.

## Before the first job
The account needs three things, all on https://enrich.tanda.digital/settings:
1. The sheet shared as **Editor** with the Google address shown there (or one shared Drive folder holding the sheets).
2. The account's own API keys for the data it uses, saved and tested. Not every key is needed:
   company research needs none; finding people needs at least one people/email source; finding or
   verifying emails needs the email verifier key. The plan says when a job needs a key the account
   doesn't have (`cannotStartYet`); tell the user which one, and that it's added on the settings page.
3. A Slack channel ID for job messages (optional, but recommended).
If a plan says `cannotStartYet`, or a sheet can't be opened, tell the user exactly what to do there.
Never ask the user to paste API keys into the chat: keys go only on the settings page.

## The flow (always in this order)
1. **Understand the request**, then fill in the job (below). Ask only for what you can't work out:
   usually the sheet link, the tab and the first empty column. Don't ask about things with defaults.
2. **`plan_enrichment`** (free, writes nothing). Show the user, in plain words:
   which rows, which output columns (names + letters), which input columns were found, a short version
   of the instructions the AI will get, and the platform credits left this month (`allowance`). If it stopped, explain the
   message and how to fix it. Report only what the plan says. In particular: quote its "Existing data in
   the output cells" line (never claim nothing will be overwritten: only cells under existing headers can
   be checked), describe costs from its "Paid calls" line, and say extra columns go to the AI only when
   the plan lists them.
3. **Test on 5 rows first** (`maxRows: 5`) unless the user explicitly says otherwise. Ask them to
   confirm, then `start_enrichment`.
4. **Check progress** with `get_enrichment_status`. Report honestly: rows ok, rows with errors,
   failed rows, what was written, and the platform credits the job used (`cost`). Never call a job a success if the
   status is `done_with_errors` or `failed`: say what went wrong (the `issues` field). A job stopped
   because the month's platform credits ran out shows that in `error`; finished rows are in the sheet.
5. After a good test, ask the user to check the 5 rows in the sheet, then run the rest with the same
   job and `maxRows: 0` (or a bigger number) and `rows` set to the remaining rows if needed.

## The job (input of plan_enrichment / start_enrichment)
Required:
- `sheet`: the Google Sheets link, shared as Editor with the account's Google address (see above).
- `tab`: the tab name, exactly as at the bottom of the sheet.
- `outputColumn`: the letter of the first empty column right of the data (results go from there to
  the right; missing columns are added and headers written automatically).

Rows: `rows` = `"all"` or `"2-50, 87"` (row 1 is the header). `maxRows` = most rows this run (5 for
a test, 0 = no limit). Optional `inputColumns`: exactly which headers to use as input (default: all).

What to do (turn on what's needed; each adds columns):
- **Company research**: `companyResearch: true`, `companyColumns` (output column names, in order),
  `companyInstructions` (what to put in each column, one line per column works best). `useGoogle`
  (default true) lets it search the web for what the sheet doesn't have.
- **Find people**: `findPeople: true`, `peoplePerCompany` (default 3), `peopleInstructions` (roles,
  best first, and when to skip a company, using a company column name, e.g. "skip if Has Hardware
  Product is false"). Default columns per person: First Name, Last Name, Title, LinkedIn (+ Email,
  Email Status with emails).
- **Find emails**: `findEmails: true`. With findPeople: verified emails for the people found. Without:
  finds a verified email for the person(s) already in each row (needs first/last name + company columns;
  several people per row work with headers like `P1 First Name`, `P2 First Name`). If a row's existing
  email fails verification, it looks for a new one. To only check emails that are already in the sheet,
  use Verify emails instead.
- **Verify emails only**: `verifyEmailColumns`: the header(s) of the column(s) holding the emails, e.g.
  `"Email"` or `"P1 Email, P2 Email"`. Each email is checked exactly as written: no AI, no email finding,
  never a replacement email. Writes 2 columns per email column: `<header> Status` (`valid`,
  `valid_catch_all`, `invalid`, `risky`, `unknown`; `no_email` for an empty cell, `bad_format` for text
  that isn't an email, `api_error` if the check failed) and `<header> Verification Result` (the
  verifier's raw answer). Use this whenever the user wants to verify, validate or check existing emails.
  It can't be combined with any other option: run those as a separate job.
- **LinkedIn stats**: `linkedinStats`: any of `"connections"`, `"last activity"`, `"profile link"`,
  `"about"` (headline + About section) and `"recent posts"` (the last 3 posts: date + text, each cut to
  ~500 characters), in the order wanted (omit for none). Works for people found, or people already in the
  row. Connections, last activity, about and recent posts each cost one LinkedIn lookup (2 platform credits) per person. About and recent posts can't be combined with
  Find emails: run the emails job first, then a second job on the same rows with just those stats.
  Good for personalization: e.g. a first line that refers to a recent post.
- **Own people columns**: `peopleColumns`: per person (`["First Name","Last Name","Email","Validation Status"]`,
  repeated as P1/P2/P3) or every column with P-prefixes in any order (`["P1 First Name", ..., "P1 Title","P2 Title"]`).
  Use this to match a sheet's existing layout.
- **Custom mode** (`custom`): own prompts and input mapping. Only use when the request doesn't fit the
  options above.

Only valid emails go into the sheet: status `valid` or `valid_catch_all`.

## Example
"Find 3 decision-makers with verified emails and LinkedIn connections for the companies in this sheet":
```json
{ "sheet": "<link>", "tab": "Companies", "outputColumn": "F", "rows": "all", "maxRows": 5,
  "findPeople": true, "peoplePerCompany": 3,
  "peopleInstructions": "CEO or Founder first, then Head of Product, then Head of Marketing.",
  "findEmails": true, "linkedinStats": ["connections"] }
```

"Verify the emails in the Email column":
```json
{ "sheet": "<link>", "tab": "Leads", "outputColumn": "H", "rows": "all", "maxRows": 5,
  "verifyEmailColumns": "Email" }
```

## Costs and the monthly platform credits
Two kinds of cost:
- **Monthly platform credits** cover AI research, web search, page reading and LinkedIn lookups. Each LinkedIn
  lookup uses 2 platform credits; AI research, web search and page reading use platform credits by how much work they take
  (usually a few per company). `get_allowance` shows the platform credits used and left and when they reset; plans
  and job statuses show them too. When they run out, running jobs stop cleanly (finished rows stay in the
  sheet) and new jobs wait for the next period. Always call these "platform credits", never just "credits": the providers on their own accounts have credits too.
- **The account's own data accounts** (people search, email finding, email verification) are billed by
  those providers on the account's own plans. A provider that finds nothing usually charges nothing.

Company research is cheap (a few platform credits per company). People search and email lookups cost credits
on the account's own data plans per person. Up to 2,000 rows run at once (shared with any other running jobs), and email lookups are paced
by the providers' limits, so a 1,000-row email job takes hours, not minutes. Always test on 5 rows first: the full run then reuses
what the test paid for. Lookups paid for in the last 7 days (people searches, emails, verifications, LinkedIn stats,
web searches) are reused at no charge: no platform credits and nothing on the account's own plans. AI research
always runs again. Set `fresh: true` only when the user wants current data and accepts paying again.
Report costs as the tools give them; don't invent figures.

## Don'ts
- Don't run on a whole sheet before a 5-row test the user has checked.
- Don't write into columns that hold data: pick an empty output column (the plan stops otherwise).
- Don't sort, insert or delete rows in the sheet while a job runs (results are written by row number).
- Don't ask for or accept API keys in the chat.
