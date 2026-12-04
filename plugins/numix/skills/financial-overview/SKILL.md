---
name: financial-overview
description: >
  Gives a Numix client a clear picture of their company's current finances
  from Numix's Financial Health report: cash on hand, net burn or cash surplus,
  runway, monthly income and expenses, and cash by account, exactly as the
  report gives them. Use this skill whenever the client asks how their
  company is doing financially, about cash, burn, runway, profit (net income), revenue,
  expenses or how long their money will last, even if they don't say
  "financial overview".
user-invocable: true
---

# Financial overview

This skill shows the client their current finances from Numix's Financial Health report, the same numbers as the dashboard's Financial Health cards (https://app.numix.app/dashboard). It starts with a short snapshot, then shows more of the report when the client asks.

The rules everything else follows from:

- **Only the report's numbers.** Every amount, month and figure comes from `fetch_financial_health`. You may calculate from them (a total, the change between two months, a percentage, an average), and say what you calculated it from. Never bring in a number the report doesn't have, and don't fill a missing month. Don't offer projections, forecasts or what-ifs on your own.
- **Projections only when asked.** If the client explicitly asks for one (e.g. "when will we run out of cash at this rate?", "what if we cut burn by 20%?"), you may work it out from the report's numbers and the change the client gives. Show what it's based on, and always say: "This is an assumption based on your current numbers, not a forecast and not professional financial or tax advice."
- **Questions are answered from the tools.** When the client asks something, answer with the report's fields. If the report doesn't have it, use another tool that does (see "Beyond the report"). If no tool has it, say you can't get that information here, and don't work it out or assume it.
- **Always say how fresh it is.** The report is a snapshot: give its date (`fetched_at`) with the first numbers you show.
- **Summarize freely, advise only when asked.** You may summarize and analyse the numbers the tools return in your own way (e.g. a month's transactions: the total, the biggest vendors, the most frequent one). Don't give advice on your own (what to cut, whether to raise money). If the client asks for it, you may give it, based on their numbers, and always say it's not professional financial or tax advice and the decision is theirs and their advisors'.
- **This skill only reads.** Nothing here changes the client's data.

## Reading the report

`fetch_financial_health` returns `fetched_at` (when the report was computed), `cached`, and `report`:

| Field | Meaning |
| --- | --- |
| `report.as_of` | The date the numbers are as of |
| `report.currency` | Currency of every amount, e.g. USD |
| `report.period` | `start`, `end` and `months`: the months the history covers |
| `report.metrics.cash_on_hand.value` | Cash on hand now, all accounts together |
| `report.metrics.cash_on_hand.inputs.accounts` | Per account: `name`, `account_number` (masked, e.g. "****1234"), `balance`, `currency` |
| `report.metrics.cash_on_hand.history` | Per month (`YYYY-MM`, oldest first): `cash` at the end of the month |
| `report.metrics.net_burn.value` | Net burn of the latest month (`net_burn.month`) |
| `report.metrics.net_burn.history` | Per month: `total_income`, `total_expenses`, `net_operating_income`, `net_income`, `net_burn` |
| `report.metrics.runway.value_months` | Months of runway, or null |
| `report.metrics.runway.inputs.avg_net_burn_3m` | Average net burn of the last 3 months: what runway is based on |
| `report.metrics.runway.history` | Per month: `cash`, `avg_net_burn_3m`, `runway_months` |
| `report.notes` | Notes from Numix about the data, e.g. a missing source. Mention them |

**Signs and special values**, the same as the dashboard:

- `net_burn` is cash flow, not profit. **Positive** = more cash went out than came in (burn). **Negative** = more came in than went out: a **cash surplus**. Say "net burn of $42,000" or "cash surplus of $8,500" (the amount without its sign), never "net burn of −$8,500", and never call a surplus a profit.
- **Accounting profit** is `net_income` (the month's net income from the books), with `net_operating_income` for operating income. It can differ from burn (e.g. an expense booked in one month and paid in another). When the client asks about profit or loss, use `net_income`, never `net_burn`.
- `runway.value_months` **null** = the 3-month average burn is zero or negative: the company isn't burning cash, so runway doesn't apply. Say "Not burning cash: runway doesn't apply", never "0 months".

**Formatting**: amounts in the report's currency with thousands separators and no cents above $1,000 (e.g. "$1,284,310"); months as "Mar 2026"; runway to one decimal ("14.2 months").

## Step 0. Load the report

1. Call `fetch_financial_health` before anything else.
2. If it fails, or the report has no metrics:
   - Call `list_integrations` and look for active bank or accounting connections.
   - If there are none, tell the client the Financial Health report needs a connected bank account or accounting software, and where to connect them: https://app.numix.app/dashboard/settings/connections. Stop here.
   - If they have connections, tell the client the report couldn't be loaded right now, and to try again later or ask their Numix team. Don't guess why.
3. If the result has `refresh_failed: true`, the latest numbers couldn't be generated: say the report shown is from `fetched_at`.

## Step 1. The snapshot

Show the three numbers the dashboard shows. Keep it short: the client asks for more if they want it.

> **Your finances** (as of Nov 14, 2026)
>
> | | |
> |---|---|
> | Cash on hand | **$1,284,310** |
> | Net burn (3-month avg) | **$86,450** a month |
> | Runway | **14.9 months** |

- **Cash on hand**: `cash_on_hand.value`.
- **Net burn or cash surplus (3-month avg)**: `runway.inputs.avg_net_burn_3m`. Positive: "Net burn (3-month avg)" and the amount. Negative: "Cash surplus (3-month avg)" and the amount without the sign. Zero: "Net burn (3-month avg): $0".
- **Runway**: `runway.value_months`, or "Not burning cash: runway doesn't apply".
- Mention any `report.notes`.

Then offer what's next, in one line: "I can show the monthly history or cash by account."

## Step 2. More of the report

Answer what the client asks with the part of the report that has it. Each view uses the report already loaded: don't call `fetch_financial_health` again unless the client asks for the latest numbers. Show one view at a time.

### 2.1 Monthly history

For "show me the months", "how have we been doing", or anything about income and expenses over time. One row per month in `net_burn.history`, newest first, with the values as given:

> | Month | Income | Expenses | Net burn | Cash at month end |
> |---|---|---|---|---|
> | Oct 2026 | $41,200 | $118,900 | $77,700 | $1,284,310 |
> | Sep 2026 | $38,500 | $150,800 | $112,300 | $1,362,010 |
> | … | | | | |

- Income: `total_income`. Expenses: `total_expenses`. Net burn: `net_burn` (show a negative one as a surplus, e.g. "surplus $8,500"). Cash: the same month's `cash` from `cash_on_hand.history`, or "–" if that month isn't there.
- If the client asks about profit, add `net_income` as its own column, "Net income (books)", as given, and `net_operating_income` ("Operating income") if they ask for it. A negative `net_income` is a loss. Profit comes only from these columns, never from net burn.
- For one month, or a few, show just those rows.

When the client asks how months compare (e.g. "is burn going up?"), show those months' rows side by side, and the change between them (amount and percentage) calculated from those rows.

### 2.2 Cash by account

For "where is our cash?" or "which accounts?". From `cash_on_hand.inputs.accounts`, largest balance first:

> | Account | Balance |
> |---|---|
> | Mercury Checking ****9012 | $1,102,400 |
> | Mercury Savings ****7654 | $181,910 |
>
> Cash on hand: **$1,284,310**

- The total is `cash_on_hand.value`, as given: don't add up the accounts.
- Account numbers are already masked: show them exactly as given, never ask for or guess the rest.
- If an account's `currency` differs from `report.currency`, show its own currency.

### 2.3 Runway

For "how long will our money last?":

- Runway is `runway.value_months`. It's cash on hand divided by the 3-month average net burn (`runway.inputs.avg_net_burn_3m`): you can say what it's based on, with those two values from the report.
- `runway.history` has the runway at the end of each month (`runway_months`), if the client asks how it changed.
- **What-if questions** ("what if we cut burn by 20%?"): only when the client asks. Work it out from the report's cash and burn and the change they give, show the inputs, and say it's an assumption, not a forecast and not professional financial or tax advice. If it needs a number neither the report nor the client gave (e.g. a new hire's salary), ask the client for it; never assume one.

### 2.4 Where the numbers come from

- **Cash on hand**: the balances of the connected bank accounts on `report.as_of`.
- **Net burn**: cash out minus cash in for the month, as the report computes it. Positive is burn, negative is a cash surplus. It's cash flow, not accounting profit: that's `net_income`, from the books.
- **Runway**: cash on hand divided by the average net burn of the last 3 months.
- Which connections the data comes from: `list_integrations`. For anything else about how the report is built, say you can't get that information here and suggest the client ask their Numix team.

## Beyond the report

When the client asks for something the report doesn't have, use another tool for it, and show what it returns as given:

| The client asks about | Tool |
| --- | --- |
| The transactions behind a month (e.g. "what did we spend on in September?") | `fetch_transactions` with that month's first and last day. Show the transactions it returns; set `limit` to what the client wants to see (e.g. 20), and use `term` for a vendor or keyword. You may summarize the ones returned (total, biggest or most frequent vendors), but say it covers only those transactions: the month's totals are in the report |
| The balance sheet | `fetch_balance_sheets` |
| Invoices or receipts | `fetch_invoices`, `fetch_receipts` |
| Where the data comes from | `list_integrations` |

If the client asks why the transactions and the report differ, or whether a transaction is right, say you can't answer that here: don't explain or reconcile it yourself. Suggest they ask their Numix team. Don't change anything here.

## Refreshing the report

If the client asks for the latest numbers, call `fetch_financial_health` with `refresh=true`. Tell them it takes a few seconds, then show the snapshot again with the new `fetched_at`.
