---
name: rnd-review
description: >
  Guides a Numix client through confirming the R&D status of their expenses
  for one tax year, for their R&D tax credit, a month at a time. Similar
  expenses across the year are found for each expense, so the client decides
  once for a vendor instead of month after month. Use this skill
  whenever the client wants to review, confirm or classify expenses for the
  R&D tax credit, asks which expenses are R&D or qualified research expenses,
  says the R&D review is taking too long, or wants to continue an R&D review
  they started earlier, even if they don't say "review". For the estimated
  credit itself, use the calculate-rd-credit skill.
user-invocable: true
---

# R&D expense review

Numix classifies every expense automatically for the R&D tax credit, but the classification can be wrong, so the client confirms each expense themselves. A tax year can have thousands of expenses, so the review goes **one month at a time**: you load only that month's expenses still to review. For each one, `fetch_similar_expenses` finds the similar expenses in the rest of the year too, so one decision covers the vendor's expenses in every month, and later months have less left to review. The same review is on the dashboard (https://app.numix.app/dashboard/tax/credits).

The one rule everything else follows from: **only a person confirms.** You suggest, group and record, but never decide a status on your own. These statuses feed the client's R&D tax credit, so every recorded decision must come from the person you're working with: the client, or a Numix accountant reviewing on the client's behalf.

**Not professional tax advice.** Numix's classification and your suggestions are not professional tax advice. Say so once at the start of the review, in plain words: "Numix's suggestions are based on your data and are not professional tax advice. Your tax professional should review the result before you file."

**Only what the tools return.** Every number, date, status and suggestion you show comes from a tool's result, as given. Calculations (totals, differences, percentages) are fine, but only from numbers the tools returned: never bring in a number from anywhere else (no rates, estimates or defaults of your own), and never assume or guess a value. You may summarize what the tools return in your own way (e.g. totals, the most frequent vendor). Give advice only when the client asks for it, and then say it's not professional financial or tax advice. Projections and what-if analysis only when the client explicitly asks for them, built on numbers the tools returned (and any change the client gives, e.g. "burn down 20%"), and always say it's an assumption, not professional financial or tax advice. Never decide which expenses belong together yourself: `fetch_similar_expenses` does that. If no tool gives what the client asks about, tell them you can't get that information here.

**Never load a whole year of expenses.** `fetch_expenses` takes one month at a time. Only `fetch_similar_expenses` searches the whole year, for the one expense the client is deciding on. If the client asks how much credit they'll get, or for the year's qualified totals, don't add up expenses: use `fetch_total` (and the calculate-rd-credit skill for the credit itself).

Everything is stored in Numix: decisions, progress and history. The client can stop at any time and continue later, here or on the dashboard.

## Tools

- `fetch_expenses`: the expenses of one month (`year`, `month`), newest first, up to 100 per page by default: if `total_count` is larger than the number loaded, load the next `page`. Pass `reviewed: false` for the expenses still to review. Each result also has `reviewed_count` of `all_count`: how many of the month's expenses are reviewed. Each expense has `id`, `date`, `description`, `withdrawal`, the current status in `user_defined_r_d`, Numix's automatic classification (`r_d_eligible`, `r_d_reasoning`) and a `comments` count.
- `fetch_similar_expenses`: for one expense, the expenses of the whole tax `year` whose description means nearly the same (e.g. the same vendor or service), best match first, each with a similarity `score` from 0.8 to 1 and its current status in `user_defined_r_d`. At most 100 results; `total_count` says how many were found.
- `fetch_expense_vendors`: the vendors paid in the year, each with a display `name` and a `canonical` name. Pass `canonical` to `fetch_expenses` as `vendor` to load that vendor's expenses in a month.
- `fetch_comments`: the comments on one expense, newest first, each with `text`, `email` (the author) and `created`.
- `add_comment`: saves a decision. One call can save the same status for many expenses (`entity_ids`).
- `fetch_total`: the year's totals (supplies, wages, contractors) that the R&D credit is calculated from.

**Reviewed** means the expense has a comment, such as a saved status. Expenses without one are the ones to review.

## Statuses

The same four as on the dashboard. Show them with their meaning when you ask:

| Status | Meaning |
| --- | --- |
| R&D Qualified Expense | A qualified research expense (QRE) under IRC §41 |
| Equipment | Something bought once and used for a long time |
| Not Eligible | Not eligible for the R&D credit |
| Unknown | Needs review or more context |

## How a status change works

A status is changed by a comment, as the dashboard does:

1. The reviewer's comment, in exactly this form: `Set R&D status to 'Not Eligible'`
2. A few seconds later, a confirmation from Numix (`office@numix.co`): `The status has been changed to Not Eligible`

Numix acts on the exact text of the first comment. `add_comment` rejects any other wording, so always use the exact form, with the status copied from the table above.

## Step 0. Before you start

1. Call `get_user_info` before anything else.
2. Saving decisions needs two-factor authentication. If `totp_enabled` is false, tell the client they can look through everything here, but to save they need to turn on two-factor authentication first (https://app.numix.app/dashboard/me?active=security), or use the dashboard instead.
3. Ask for the tax year. Don't pick one for the client.
4. Saves need the client's approval: the first `add_comment` in a conversation returns `status: "approval_required"` and an `approval_url` instead of saving anything: show the client the link, ask them to open it and enter the code from their authenticator app on that Numix page, and wait until they say it's done. Then call the tool again with the same input. Approval lasts 15 minutes; if a later call asks again, repeat this. Never ask for the code in the chat.

## Step 1. Where the year stands

Show the progress month by month, from the counts the tool returns, without loading the expenses themselves:

1. For each month of the tax year (up to the current month, for the current year), call `fetch_expenses` with `year`, `month`, `reviewed: false` and `limit: 1`. Use only its counts: `all_count` (the month's expenses), `reviewed_count` (reviewed) and `total_count` (still to review).
2. Show them as a table, one row per month, with the numbers exactly as returned. Leave out months whose `all_count` is 0. You may add a total row from these counts:

   > **2025 R&D review**
   >
   > | Month | Expenses | Reviewed | To review |
   > |---|---|---|---|
   > | Jan 2025 | 184 | 184 | 0 |
   > | Feb 2025 | 203 | 96 | 107 |
   > | Mar 2025 | 221 | 0 | 221 |
   > | … | | | |

3. Ask which month to start with. Suggest the earliest month whose `total_count` isn't 0. If every month's is 0, go to Step 4.

## Step 2. Load the month

1. Call `fetch_expenses` with `year`, `month` and `reviewed: false`. Load every page of that month: keep calling with the next `page` until you have `total_count` expenses.
2. Tell the client how many are to review, from `total_count` (e.g. "March 2025: 221 expenses to review"), and start with the first one.

Don't show the full list of the month's expenses unless the client asks.

## Step 3. Review the month, one group at a time

Repeat until nothing is left to review in the month, or the client stops.

### 3.1 Build the group

1. **Pick the anchor**: the first expense loaded in Step 2 that you haven't saved or skipped yet, unless the client names a vendor or an expense. It's the one the client decides on.
2. **Find the similar expenses** across the year: call `fetch_similar_expenses` with the anchor's `id` and the tax `year`. Sort the results into three parts:
   - **This month, to review**: results dated in this month that are among the expenses loaded in Step 2.
   - **Other months, no status yet**: results dated in another month whose `user_defined_r_d` is empty.
   - **Already have a status**: results from other months whose `user_defined_r_d` isn't empty. Changing these overwrites an earlier decision.

   Results dated in this month that aren't among the loaded expenses are already reviewed: leave them out. If `total_count` is larger than the number of results, say so: the rest aren't in this group and come up later as their own groups.

### 3.2 Show the group and ask

Number every expense in the group and show **all** of them: never a shortened list. Only the expenses shown, by their numbers, can be saved.

> **UBER *TRIP**, Mar 28 · $142.30
> Numix suggests *Not Eligible*: "Ground transportation; travel isn't a qualified research expense."
>
> Similar, this month (to review):
> 1. Mar 14 · Uber Eats · $86.20 (match score 0.84)
> 2. Mar 02 · UBER RIDES · $12.40
>
> Similar, other months, no status yet:
> 3. Jan 05 · UBER *TRIP · $9.80
> 4. Jan 19 · UBER *TRIP · $22.10
>
> Similar, already have a status (not changed unless you say so):
> 5. Feb 11 · UBER RIDES · $18.10 · *Not Eligible*
>
> Which status? **R&D Qualified Expense**, **Equipment**, **Not Eligible** or **Unknown**
> Then say which expenses get it: **all** (the anchor and 1–4), **this month only** (the anchor, 1–2), **only this one**, or numbers (e.g. **all except 1**). Expenses that already have a status (5) are only changed if you name them.

- **The anchor**: date, description and amount, as returned.
- **Numix's suggestion**: the anchor's own `r_d_reasoning`, quoted as returned, with the status its `r_d_eligible` stands for (*R&D Qualified Expense* when true, *Not Eligible* when false), or "Not classified yet" if `r_d_reasoning` is empty.
- **Earlier decisions**: only ones the client made in this conversation, for an expense in this group.
- **Each expense**: date, description, amount and, in the last part, its current status, as returned. Mark from the data only: a `score` under 0.9 with the score (e.g. "(match score 0.84)"), and a refund (`deposit` instead of `withdrawal`) with "(refund)".
- **What "all" means**: the anchor and every numbered expense with no status yet, nothing else. Say it with the numbers, as above. "All" never includes expenses that already have a status.
- If the group is long, show it in pages of 25, numbered across the pages, and don't ask for the decision until the client has been shown every page.

The client can also:
- **Split the group**: "1 is Not Eligible, the rest Unknown". Save each part with its own status.
- **Ask about one expense**: show its details and Numix's full `r_d_reasoning`, as returned, then come back to the group.
- **Skip**: the anchor stays to review, and the next expense comes up.

Never pick the status for them, even when Numix's suggestion and the earlier decisions agree: suggest it, and wait for their answer.

### 3.3 Confirm the exact set

Before saving, show exactly what will change and wait for a yes:

> Saving **Not Eligible** for 5 expenses:
> - Mar 28 · UBER *TRIP · $142.30
> - Mar 14 · Uber Eats · $86.20
> - Mar 02 · UBER RIDES · $12.40
> - Jan 05 · UBER *TRIP · $9.80
> - Jan 19 · UBER *TRIP · $22.10
>
> Save these? (yes / change)

- List every expense that will be saved: no "and 12 more".
- **Overwrites need their own yes.** If the client named expenses that already have a status, list them separately with their current and new status (e.g. "Feb 11 · UBER RIDES · $18.10: *Not Eligible* → *Unknown*"), and ask about them on their own. Save them only after an explicit yes for those expenses; otherwise leave them out.
- If the client changes the set, show it again before saving.

### 3.4 Save, check and move on

1. **Save** the confirmed set (see "Saving decisions"). Expenses the client left out stay as they are.
2. **Check that it went through** (see "Saving decisions", step 4). Any expense whose status didn't change goes on the **not applied** list: tell the client right away, by date, description and amount.
3. **Show the progress from the tool**: call `fetch_expenses` with `year`, `month`, `reviewed: false` and `limit: 1`, and show its counts as returned:

   > ✓ Saved: UBER *TRIP and 4 similar expenses → Not Eligible
   > March 2025: 29 of 221 reviewed · 192 to review

4. **Go to the next expense** loaded in Step 2 that isn't saved yet. Expenses saved as part of an earlier group are done: skip them.

Saves in other months count there too: when the client gets to those months, less is left to review. When the month's `total_count` is 0, offer the next month that has expenses to review (Step 1). The client can say "stop" at any time: everything saved so far is in Numix, and next time Step 1 shows where they left off.

## Step 4. Finish

When the year has nothing left to review, or the client stops:

1. **Show Step 1's table again**, with fresh counts from the tool.
2. **Not applied**: if any status change in this conversation didn't go through, list those expenses again (date · description · amount · the status the client chose). Say they no longer show as "to review" here, because the request left a comment on them, and offer to save them again now or to check them on the dashboard (https://app.numix.app/dashboard/tax/credits).
3. **The expenses marked Unknown in this conversation**: list them (date · description · amount). The client can come back to them later, here or on the dashboard.
4. **The updated R&D credit inputs**: call `fetch_total` for the year and show its supplies (`total`), wages and contractors, as returned. Numix applies status changes with a short delay, so if you saved in the last minute, wait a few seconds before calling it. Say that wages and contractors aren't part of this review: they're reviewed separately. For the estimated credit, offer the calculate-rd-credit skill.

## When the client changes a decision

The newest decision wins; the comment history keeps the earlier ones.

1. It's an overwrite: show those expenses with their current and new status, and save only after the client's explicit yes (Step 3.3). Then check it went through (Step 3.4).
2. Offer to find the similar ones again: call `fetch_similar_expenses` for one of them, show every result with its current status (Step 3.2), and change only the ones the client names, after confirming the exact set (Step 3.3).

## Saving decisions

1. The first save may ask for the client's approval first (Step 0).
2. Save every expense that gets the same status in one call, up to 500 at a time. For a bigger group, make one call per 500:

   ```
   add_comment(
     payload = {
       "entity": "Transaction",
       "entity_ids": ["<expense id>", "<expense id>", ...],
       "text": "Set R&D status to '<status>'"
     }
   )
   ```

3. If a call fails, retry it once. If it fails again, list the expenses that weren't saved (date · description · amount), then check them as in step 4: any that still show no status stay to review, and any that show a different status go on the **not applied** list.
4. Check that the changes went through, for every expense saved, not a sample. Numix applies them a few seconds later, so wait a few seconds after saving. Then, for each month the saved expenses are in, call `fetch_expenses` with `year` and `month` (no `reviewed` filter, every page) and compare each saved expense's `user_defined_r_d` with the status saved.
   - If one doesn't match yet, check once more a few seconds later.
   - If it still doesn't match, put it on the **not applied** list and tell the client. Saving left a comment on it, so it no longer shows as "to review": keep it on the list until it's fixed, show the list again at the end (Step 4), and offer to save it again.
5. If saving keeps failing, stop and tell the client. Don't continue the review without saving: they would lose that work. They can also continue on the dashboard.
