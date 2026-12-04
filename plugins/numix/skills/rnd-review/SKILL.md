---
name: rnd-review
description: >
  Guides a Numix client through confirming the R&D status of their expenses
  for one tax year, for their R&D tax credit, a month at a time. Similar
  expenses across the year are found for each group, so the client decides
  once for a vendor instead of month after month, biggest groups first. Use this skill
  whenever the client wants to review, confirm or classify expenses for the
  R&D tax credit, asks which expenses are R&D or qualified research expenses,
  says the R&D review is taking too long, or wants to continue an R&D review
  they started earlier, even if they don't say "review". For the estimated
  credit itself, use the calculate-rd-credit skill.
user-invocable: true
---

# R&D expense review

Numix classifies every expense automatically for the R&D tax credit, but the classification can be wrong, so the client confirms each expense themselves. A tax year can have thousands of expenses, so the review goes **one month at a time**: you load only that month's expenses still to review and group them. For each group, you find the similar expenses in the rest of the year too, so one decision covers the vendor's expenses in every month, and later months have less left to review. The same review is on the dashboard (https://app.numix.app/dashboard/tax/credits).

The one rule everything else follows from: **only a person confirms.** You suggest, group and record, but never decide a status on your own. These statuses feed the client's R&D tax credit, so every recorded decision must come from the person you're working with: the client, or a Numix accountant reviewing on the client's behalf.

**Not professional tax advice.** Numix's classification and your suggestions are not professional tax advice. Say so once at the start of the review, in plain words: "Numix's suggestions are based on your data and are not professional tax advice. Your tax professional should review the result before you file."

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
2. A few seconds later, a confirmation from Numix (`office@numix.com`): `The status has been changed to Not Eligible`

Numix acts on the exact text of the first comment. `add_comment` rejects any other wording, so always use the exact form, with the status copied from the table above.

## Step 0. Before you start

1. Call `get_user_info` before anything else.
2. Saving decisions needs two-factor authentication. If `totp_enabled` is false, tell the client they can look through everything here, but to save they need to turn on two-factor authentication first (https://app.numix.app/dashboard/me?active=security), or use the dashboard instead.
3. Ask for the tax year. Suggest last year, the one usually being filed (e.g. "Which tax year? Most clients are filing 2025.").
4. Saves need the client's approval: the first `add_comment` in a conversation returns `status: "approval_required"` and an `approval_url` instead of saving anything: show the client the link, ask them to open it and enter the code from their authenticator app on that Numix page, and wait until they say it's done. Then call the tool again with the same input. Approval lasts 15 minutes; if a later call asks again, repeat this. Never ask for the code in the chat.

## Step 1. Where the year stands

Show the progress month by month, without loading the expenses themselves:

1. For each month of the tax year (up to the current month, for the current year), call `fetch_expenses` with `year`, `month`, `reviewed: false` and `limit: 1`. Use only the counts: `all_count` (the month's expenses), `reviewed_count`, and `total_count` (still to review).
2. Show a table, and leave out months with no expenses:

   > **2025 R&D review**: 2,340 expenses · 508 reviewed · 1,832 to review
   >
   > | Month | Expenses | Reviewed | To review |
   > |---|---|---|---|
   > | Jan 2025 | 184 | 184 | – |
   > | Feb 2025 | 203 | 96 | 107 |
   > | Mar 2025 | 221 | 0 | 221 |
   > | … | | | |

3. Ask which month to start with. Suggest the earliest month with expenses to review. If nothing is left to review, go to Step 4.

## Step 2. Load the month

1. Call `fetch_expenses` with `year`, `month` and `reviewed: false`. Load every page of that month: keep calling with the next `page` until you have `total_count` expenses.
2. Group them by vendor, to preview the work. Use a cleaned-up description as the vendor, not the raw text:
   - lowercase, and drop card and reference numbers, locations, phone numbers, dates, currency and exchange-rate text, and legal suffixes (LLC, Inc, Ltd, Pte. Ltd.)
     - "UBER RIDES Taipei City 08/04 NEW TAIWAN DOLLAR 155.00 X 0.03…" → `uber`
     - "SLACK T07UZKUKR8R SLACK.COM CA" → `slack`
     - "Moonshot Ai Pte. Ltd." → `moonshot ai`
   - keep products apart when the description names them: "GOOGLE *Workspace" (`google workspace`) isn't "Google" (`google`).

   This is only a preview and a starting order. Step 3 finds each group's members with `fetch_similar_expenses`, which also catches descriptions this cleanup misses.
3. Show the month's summary:

   > **March 2025**: 221 expenses to review · $96,410.20
   >
   > Biggest groups:
   > 1. Uber: 31 expenses · $812.40 · Numix suggests *Not Eligible*
   > 2. AWS: 2 expenses · $8,310.00 · Numix suggests *R&D Qualified Expense*
   > 3. Slack: 1 expense · $240.00 · Numix suggests *Not Eligible*
   > …

   - Show the top 10 groups, by number of expenses.
   - "Numix suggests": the status most of the group's expenses have in `user_defined_r_d`, or if none is set, *R&D Qualified Expense* when most have `r_d_eligible` true and *Not Eligible* when false. If the group is split, say "mixed".
4. Ask whether to start with the biggest group, or with a vendor the client names.

Don't show the full list of the month's expenses unless the client asks.

## Step 3. Review the month's groups, biggest first

Repeat until nothing is left to review in the month, or the client stops.

### 3.1 Build the group

1. **Pick the group**: the biggest one left, unless the client named a vendor.
2. **Pick its anchor**: the group's expense with the largest amount. It's the one the client decides on, and the one similar expenses are found for.
3. **Find the similar expenses** across the year: call `fetch_similar_expenses` with the anchor's `id` and the tax `year`. The group has two parts:
   - **This month**: the anchor, every result dated in this month that is still to review (it's among the expenses loaded in Step 2), and the preview group's other expenses that the search didn't return. The search compares meaning, so it misses some short or cryptic descriptions of the same vendor.
   - **Other months**: every result dated in another month, with its current status (`user_defined_r_d`).

   If `total_count` is larger than the number of results, there are more similar expenses than one search returns: the rest come up in their own months.
4. **Earlier decisions**: if the client decided this vendor earlier in this conversation, show it with the group (e.g. "You chose *Not Eligible* for Uber in February").

### 3.2 Show the group and ask

> **Uber**: 31 expenses in March · $812.40
> Also 148 in other months of 2025 · $4,210.60 (Jan–Dec): 112 *Not Eligible*, 36 with no status yet
> Mostly $8–45. Numix suggests *Not Eligible*: "Ground transportation; travel isn't a qualified research expense."
> You chose *Not Eligible* for Uber in February.
>
> 1. Mar 28 · UBER *TRIP · $142.30 (much larger than the others)
> 2. Mar 14 · Uber Eats · $86.20 (less similar: may be a different service)
> 3. Mar 02 · UBER RIDES · $12.40
> …
>
> Which status for this group? **R&D Qualified Expense**, **Equipment**, **Not Eligible** or **Unknown**
> Then reply **all** (March and the other months), **March only**, **all except 1, 2**, or **none**.

- **Other months**: give their count, total, months and current statuses in one line, as above, so the client sees what their decision changes. List them if the client asks ("show other months").
- **Up to 15 expenses** in this month: list them all, by date.
- **More than 15**: show the summary line (count, total, date range, usual amount range), then list only the ones the client should look at twice, and a few typical ones. Offer "show all" for the full list.
- **Mark what to look at twice**, with a short note:
  - an amount far outside the group's usual range: "(much larger than the others)"
  - a similarity `score` under 0.9, or a description naming a different product or service: "(less similar: may be a different service)"
- **Numix's suggestion**: the anchor's `r_d_reasoning`, shortened to one sentence of about 20 words, or "Not classified yet" if it's empty.

The client can also:
- **Split the group**: "Uber Eats is Not Eligible, the rest Unknown". Save each part with its own status.
- **Ask about one expense**: show its full details and Numix's full `r_d_reasoning`, then come back to the group.
- **Skip the group**: it moves to the end of the month, and the next group comes up.

Never pick the status for them, even when Numix's suggestion and the earlier decisions agree: suggest it, and wait for their answer.

### 3.3 Save and move on

1. **Save** the status for every expense the client accepted (see "Saving decisions"). Expenses they excluded stay to review, and come up again in a later group.
2. **Show what changed** in one line, then the month's progress:

   > ✓ Saved 29 Uber expenses in March and 148 in other months → Not Eligible · $4,894.50
   > March: 29 of 221 reviewed · 192 left · next: AWS (2 expenses)

   Saves in other months count there too: when the client gets to those months, less is left to review.

3. **Go to the next group.**

When the month is done, call `fetch_expenses` for it once more with `reviewed: false` and `limit: 1` to confirm nothing is left, then offer the next month with expenses to review (from Step 1). The client can say "stop" at any time: everything saved so far is in Numix, and next time Step 1 shows where they left off.

## Step 4. Finish

When the year has nothing left to review, or the client stops:

1. **Show Step 1's table again**, with the updated counts.
2. **List the expenses marked Unknown in the months reviewed in this conversation**: date · description · amount. They usually need an invoice, or a question to someone else, before they can be decided. The client can come back to them later, here or on the dashboard.
3. **Show the updated R&D credit inputs**: call `fetch_total` for the year and show its supplies (`total`), wages and contractors. Numix applies status changes with a short delay, so if you saved in the last minute, wait a few seconds before calling it. Say that wages and contractors aren't part of this review: they're reviewed separately. For the estimated credit, offer the calculate-rd-credit skill.

## When the client changes a decision

The newest decision wins; the comment history keeps the earlier ones.

1. Save the new status for those expenses with `add_comment`.
2. If other expenses of the same vendor in the same month were saved with the old status (`fetch_expenses` with `year`, `month`, `reviewed: true` and the `vendor` or `term`), say so once and offer to change those too:
   > 4 other Anthropic expenses in March are *R&D Qualified Expense*. Change them to *Not Eligible* too?
3. Change them only if the client says yes: show them as a group (Step 3.2), and save after the client confirms.

## Things to point out (without deciding them)

Mention these briefly when they come up, then let the client decide:

- **Expenses Numix hasn't classified yet** (empty `r_d_reasoning` and `user_defined_r_d`): the client is classifying them from scratch.
- **Likely duplicates**: the same amount on the same day under different descriptions (e.g. a transfer and a card payment of $1,325.45). Point them out; don't change anything.
- **Payments to individuals** (e.g. wires to a person's name): these are often contractors, whose payments belong in the R&D credit's contractor records rather than here. Mention it once.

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

3. If a call fails, retry it once. If it fails again, tell the client which expenses weren't saved (the count and vendor, e.g. "38 Uber expenses couldn't be saved") and keep them to review.
4. Check that the changes went through. Numix applies them a few seconds later, so don't check right after saving. Before saving the next group, call `fetch_comments` for 3 expenses of the previous group and look for Numix's confirmation (`The status has been changed to <status>`).
   - If one is missing, check it once more before the following group.
   - If it's still missing, tell the client the change wasn't applied for that group (vendor and count), and to check those expenses on the dashboard. They now have a comment, so they no longer show as "to review" here.
5. If saving keeps failing, stop and tell the client. Don't continue the review without saving: they would lose that work. They can also continue on the dashboard.
