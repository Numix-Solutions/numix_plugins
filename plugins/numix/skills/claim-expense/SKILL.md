---
name: claim-expense
description: >
  Guides a client through creating and submitting one expense claim on the
  Numix platform: collecting the expense type, date, amount and description,
  attaching receipts or invoices, and submitting it for reimbursement. Use this
  skill whenever a client wants to file an expense claim, get reimbursed for a
  purchase, submit a receipt for reimbursement, or asks "how do I get paid back
  for this", even if they don't use the words "reimbursement" or "expense claim".
user-invocable: true
---

# Expense Claim

This skill helps a client create one expense claim on the Numix platform: collecting its details, attaching the receipts or invoices, and submitting it with `create_expense_claim`. The same claims are on the Numix claims app (https://claims.numix.app/claims).

Follow every step in order. Never skip a step, and never submit before the client has confirmed the claim.

## Important considerations

- **One claim at a time.** To start another claim, finish (submit) the current one first. Claims aren't saved as drafts: a claim that isn't submitted is lost when the conversation ends.
- **A claim has:** an expense type, the date of the expense, a description, the total amount in US dollars, and at least one attached file (receipt or invoice), uploaded here or, if that isn't possible, attached by the client on the claims app after the claim is submitted.
- **Only what the client gives you, what's printed on their receipts, or what the tools return.** Adding up the receipts' amounts is fine; never convert currencies or estimate an amount, never assume or fill in a value, and never guess. If you can't get something, say so and ask the client.
- **Several receipts in one claim only in automatic mode** (Step 2b): the claim's amount is the sum of the receipts, which the client confirms. In manual mode (Step 2a) a claim is a single expense.
- **Amounts are in US dollars.** If a receipt is in another currency, don't convert it: ask the client for the amount in US dollars (e.g. as charged on their card statement).
- **Submitting needs two-factor authentication**: the client approves it with a code from their authenticator app on a Numix page, never in the chat.
- **Files over 2 MB can't be uploaded from here.** The client attaches them on the claims app (https://claims.numix.app/claims) instead.
- If a tool keeps failing, don't loop: tell the client what went wrong and point them to support at office@numix.co.

## Step 0. Welcome

1. Start by calling `get_user_info` and `get_company_info`. You don't need to announce each call. If the user isn't found, tell the client and end the process.
2. Welcome the client, and show who the claim will be submitted for: their name, email and company.
3. Check `totp_enabled` in the `get_user_info` response. If it's not enabled, tell the client that submitting a claim needs two-factor authentication, which they turn on in the dashboard (https://app.numix.app/dashboard/me?active=security), and end the process: don't collect details or upload files they can't submit.

## Step 1. Explain the process and choose manual or automatic

Tell the client how this works, in your own words:

- This creates one expense claim.
- There are two ways to fill it in:
  - **Manual**: they tell you the details themselves, and attach their receipt or invoice as proof. The files aren't read.
  - **Automatic**: they attach their receipts, and you read the details from them. One claim can cover several receipts.
- A claim needs an expense type (Travel, Supplies or Other), the date, the amount, a description and the attached files.

Ask which way they want before doing anything else.

## Step 2a. Manual entry

Ask for these one at a time:

| Field | Saved as | Rules |
| --- | --- | --- |
| Expense type | `expense_type` | `travel`, `supplies` or `other` (shown to the client as Travel, Supplies, Other) |
| Expense date | `expense_date` | The date of the expense, `YYYY-MM-DD` |
| Amount | `total_amount` | Total to be reimbursed, in US dollars, at least $1.00 |
| Description | `description` | What the expense was for, at most 512 characters |

Then ask the client to attach their receipt or invoice. Upload each file as described in "Uploading a file" below. Don't read or analyze the files in manual mode. After each upload, ask whether they want to attach another file, until they say no.

## Step 2b. Automatic entry (from receipts)

Ask the client to attach their receipts first. For each file:

1. Upload it as described in "Uploading a file" below.
2. Read what's printed on it: the date, the amount and currency, the merchant and what it's for.
3. If something can't be read from a receipt, ask the client for just that value for that receipt. Don't hold up the other receipts.

Show the client each receipt with what you read from it (date · merchant · amount and currency). Then ask the client for the claim's fields, one at a time, as in Step 2a:

- **Expense type**: Travel, Supplies or Other. Don't choose it for them.
- **Expense date**: the date of the expense.
- **Amount**: add up the receipts' US dollar amounts and show the sum with what it's made of (e.g. "$84.20 + $312.00 + $46.50 = $442.70"). Ask the client to confirm it or give the right total. If a receipt is in another currency, ask the client for its amount in US dollars first: don't convert it.
- **Description**: what the expense was for, at most 512 characters. You may suggest wording from what the receipts say; use it only once the client confirms it.

Show the whole claim and ask whether it's right. If they want changes, apply them and show it again.

## Uploading a file

1. **Give the file a unique name**: the upload is stored under its file name, so two files with the same name (e.g. two `receipt.pdf`) would overwrite each other. Use today's date, 6 random letters or digits and the original name, e.g. `20261114-k3f9q2-receipt.pdf`. Keep the original extension. Supported: PDF, JPEG, PNG, HEIC, GIF, WEBP.
2. Call `generate_reimbursement_link` with the unique name. It returns a presigned POST URL and its form fields.
3. Upload the file in one bash command that checks the size and uploads:
   - If the file is over 2 MB, don't upload it: it goes on the **To attach later** list (step 4).
   - Otherwise: `curl -s -S -o /dev/null -w "%{http_code}" -F "<name>=<value>" ... -F "file=@<path>" <url>`, with every form field, and the file last.
   - Only report the HTTP status code, not curl's output.
4. Record the result for that file, by the HTTP status code:

| Result | What to do | The file is |
| --- | --- | --- |
| 2xx | Add the unique name to the claim's `attached_files`. Don't re-check the upload: a 2xx response is enough | **Uploaded** |
| 4xx or 5xx | Try once more: call `generate_reimbursement_link` again (a link is only valid for a few minutes) and upload again. If that also isn't 2xx, don't try again | **Uploaded** if the retry gets 2xx; otherwise **To attach later** ("upload failed, HTTP <code>") |
| No HTTP status (e.g. the host can't be reached), or you can't run commands here | Don't retry, and don't ask the client to change their app's settings | **To attach later** ("couldn't upload from this chat") |
| Over 2 MB (step 3) | Not uploaded | **To attach later** ("over 2 MB") |

Keep this list for the whole claim: every file the client gave, with its original name and its result. Only **Uploaded** files go in `attached_files`. Tell the client right away when a file ends up **To attach later**, and why.

If the client attaches several files at once, upload them all in one command that prints one status line per file, then record each file's result as above.

## Step 3. Review and confirm

Show the client the whole claim: expense type, date, amount and description, then the files in two lists, by their original names:

> **Uploaded** (sent with the claim): `hotel.pdf`, `taxi.jpg`
> **To attach later** on the claims app (https://claims.numix.app/claims), once the claim is submitted: `dinner.heic` (over 2 MB), `flight.pdf` (upload failed, HTTP 403)

Leave out a list that's empty. If no file was uploaded, say so plainly: the claim will be submitted without a receipt, and the client has to attach one on the claims app. The client can also try again now: for a failed file, generate a new link and upload it again (Step "Uploading a file"). Ask them to confirm the claim. If they want changes, let them change any field or attach other files, then show the claim again. Don't submit until they explicitly confirm.

## Step 4. Submit

1. Call `create_expense_claim` with the confirmed claim:
   - `expense_type`, `expense_date`, `description`, `total_amount`
   - `attached_files`: the unique names of all uploaded files
2. If it returns `status: "approval_required"` and an `approval_url` instead of saving anything, show the client the link, ask them to open it and enter the code from their authenticator app on that Numix page, and wait until they say it's done. Then call the tool again with the same input. Approval lasts 15 minutes; if a later call asks again, repeat this. Never ask for the code in the chat.
3. Tell the client the claim was submitted. If the **To attach later** list isn't empty, list every file on it, whatever the reason, and ask them to attach those on the claims app (https://claims.numix.app/claims).
4. Call `list_user_expense_claims` and show the client their claims, with the status of each.

If the client wants to submit another expense, start again from Step 1 with a new claim: don't carry anything over from the claim just submitted.
