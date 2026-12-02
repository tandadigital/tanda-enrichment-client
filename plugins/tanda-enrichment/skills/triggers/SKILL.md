---
name: triggers
description: Tag the rows of a lead sheet with outreach triggers using the TANDA enrichment service - for each trigger asked about, a Yes/No/Unknown column with evidence, plus primary_trigger. Use when the user asks whether leads/companies use a tool or competitor, have ad pixels, are hiring for a role, grew headcount, raised funding, had a merger or acquisition, are local to a city, have a new decision-maker, match keywords, or a yes/no question about their website; or says a sheet is an external trigger list (website visitors, post engagers, event attendees, competitor followers, lookalikes); or asks to tag, flag or split leads by trigger.
---

# Trigger tagging

Runs on the TANDA enrichment service through the **tanda-enrichment** connector (tools:
`plan_trigger_tagging`, `start_trigger_tagging`; progress with `get_enrichment_status`, stop with
`cancel_enrichment`, allowance with `get_allowance`). If the tools are missing, tell the user to connect
the plugin's connector (Customize → Plugins → tanda-enrichment → Connectors → Connect). Never tag
triggers another way. The sheet must be shared as Editor with the account's Google address, shown on
https://enrich.tanda.digital/settings (see the enrich skill: "Before the first job").

The tool only **identifies** triggers. It writes no copy: personalization is a separate enrichment job
that can read the trigger columns.

## How people ask
People ask plain questions: "do they use HubSpot CRM?", "are they hiring SDRs?", "is the contact in
Bristol?". **Never** talk to the user in trigger codes. You turn each question into one entry of
`questions`, with a short `label` that becomes the column name ("Uses HubSpot CRM"). Only the questions
asked are checked: never add others.

| The user asks | kind | Settings you fill in |
|---|---|---|
| Uses a tool / a competitor | `tool` | `names`: what counts as yes ("HubSpot CRM, HubSpot Sales Hub"). The technology id is found automatically (below) |
| Has ad pixels / runs ads (proxy) | `ads` | nothing (defaults: Meta pixel, Google Ads conversion, LinkedIn, Microsoft/Bing, Google remarketing) |
| Hiring for a role | `hiring` | `titles` with variants ("sales development representative, SDR, BDR"); `days` (default 60); optional `locations` |
| Headcount growth | `growth` | `months` 6/12/24 (default 12), `minPct` (default 20) |
| Raised funding | `funding` | `days` (default 180). Never primary on its own. Acquisitions don't count |
| Merger or acquisition | `ma` | `days` (default 180). The company itself acquired or merged. Works on any sheet |
| Local (same city) | `local` | `city`, `aliases` ("NYC"), `country`. Uses the **contact's** city |
| New decision-maker | `new_dm` | `days` (default 90; dates are month-level). Checked once per company on its most senior contact, and every contact there gets the answer naming who is new; `scope: "contact"` checks every contact instead (one LinkedIn lookup each) |
| Industry / keyword rule (e.g. scheme or regulation) | `keyword` | `columns` (sheet headers), `any` (words); `role`: `scheme` or `other` |
| Anything answered from their website | `ai` | `question` phrased so **Yes = the trigger is there** ("Does the website have NO case studies?"); `role`: `gap` (default) or `scheme` |

**Funding and M&A** read the sheet's funding columns when it has them (free). Without them, one shared
check answers both: a database search for any funding event, then an AI news check only on the companies
it flags, to tell raises from acquisitions. Asking for both costs the same as asking for one.

**External lists:** when the user says the sheet IS a list (website visitors, post engagers, event
list, competitor followers, lookalikes), set `list: { label, kind }` with kind `website_visitor`,
`post_engager`, `event`, `competitor_follower` or `lookalike`. Every row gets Yes for it; any questions
asked are checked as well.

Work out what you can yourself: title variants for a role, competitors if asked to research them. Ask
only for what you can't (sheet link, tab, the city for "local").

**Technology ids:** leave `techIds` empty. The tool works out the id from `names` at the start of the run
("HubSpot CRM" → `hubspot`) and says which id it used in the job's notes. Give `techIds` only when the
notes say a tool had no id under its usual name. Report the job's notes to the user.

## The flow (always in this order)
1. Fill in the job: `sheet`, `tab`, `questions` (and/or `list`). Leave `outputColumn` empty to use the
   first empty column. `maxRows: 5` for the first run.
2. **`plan_trigger_tagging`** (free). Show the user, in plain words:
   - each trigger's **method** and **what counts as yes** (`yesMeans`), and ask them to confirm the yes
     rule, especially tool names (plain "HubSpot" may be the marketing tool, not the CRM);
   - the **columns found** (and anything not found);
   - the **estimated cost** in platform credits, and the platform credits left this month (`allowance`). Database credits
     come from the account's own data plan, not the monthly platform credits: say so when a run needs many;
   - the output columns and the priority order for `primary_trigger`;
   - **saved answers**: when the plan says answers from the last 7 days will be reused, tell the user
     those rows cost nothing but show the earlier result, and that they can ask for a fresh check
     (`fresh: true`), which looks everything up again and is paid for in full.
   If the plan stops or says `cannotStartYet`, explain the message and how to fix it.
3. **Test on 5 rows** unless the user explicitly says otherwise, then `start_trigger_tagging`.
4. **`get_enrichment_status`**: while it runs, `progress` says which trigger it's on and how far (rows are
   only written at the end). When done, report `triggerResults` (Yes/No/Unknown/Error per trigger and segment
   sizes by primary trigger), the platform credits the job used (`cost`) and any issues. Never call it a success when the
   status is `done_with_errors` or `failed`. If the month's platform credits ran out, `error` says so; answers
   found until then are written.
5. After the user has checked the test rows, run the rest: same job, `maxRows: 0`, `rows` set to the
   remaining rows (e.g. `"7-5000"`). Answers bought in the last 7 days are reused (their evidence ends with
   "(checked <date>)"), so the full run doesn't pay again for the test rows. When the user wants current
   data ("check again", "fresh", "re-run"), set `fresh: true`.

## Output
Per trigger: an answer column (`Yes`, `No`, `Unknown`, `Error`) and `<label> – evidence`. Then
`primary_trigger` (the highest-priority Yes; funding never counts) and `checked_at`. `Unknown` and
`Error` are never a no: say so when you report results. Database checks: "No" means no match was found,
which includes companies the database has no data on.

Default priority (highest first): website visitor, post engager, event, competitor follower,
local, new decision-maker, hiring, website gap, scheme/regulation, tool, headcount growth, ads, M&A,
lookalike. Funding never counts. The user can reorder with `priority`: a list of labels, highest first.

If a column wasn't found or the wrong one was picked, force it with `columns`, e.g.
`{"personCity": "City", "tech": "Tech Stack"}` (fields: domain, companyName, companyLinkedin,
personLinkedin, firstName, lastName, personCity, personCountry, tech, fundingType, fundingDate).

## Example
"Who on this list uses HubSpot, who's hiring SDRs, and who's in Bristol?"
```json
{ "sheet": "<link>", "tab": "Leads", "maxRows": 5,
  "questions": [
    { "kind": "tool", "label": "Uses HubSpot", "names": "HubSpot" },
    { "kind": "hiring", "label": "Hiring SDRs", "titles": "sales development representative, business development representative, SDR, BDR" },
    { "kind": "local", "label": "Based in Bristol", "city": "Bristol", "country": "United Kingdom" }
  ] }
```

"This sheet is our website visitors; also check if they're hiring marketers":
```json
{ "sheet": "<link>", "tab": "Visitors", "maxRows": 5,
  "list": { "label": "Visited our website", "kind": "website_visitor" },
  "questions": [ { "kind": "hiring", "label": "Hiring marketers", "titles": "marketing manager, head of marketing, growth marketer" } ] }
```

## Don'ts
- Don't run a whole sheet before a 5-row test the user has checked.
- Don't sort, insert or delete rows while a job runs (results are written by row number).
- Don't claim a trigger was checked if the plan refused it: say why and what would make it checkable.
