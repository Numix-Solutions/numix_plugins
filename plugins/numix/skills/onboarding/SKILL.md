---
name: onboarding
description: >
  Guides a new client through their Numix onboarding, step by step: confirming
  company details, choosing their banks, payroll and accounting software,
  sharing documents and the state of their books, then reviewing and submitting
  everything to Numix. Picks up where the client left off, including progress
  made on the Numix dashboard. Use this skill whenever a client wants to start,
  continue or finish onboarding, set up their Numix account, asks "what do you
  need from me to get started", or has an open "Finish onboarding" task.
user-invocable: true
---

# Onboarding

This skill walks a client through the four onboarding steps of the Numix dashboard (https://app.numix.app/dashboard/onboarding), in the same order:

1. **Company details**: legal name, entity type, EIN, address and contact person
2. **Financial connections**: banks and cards, payroll, accounting software
3. **Documents & history**: company documents, prior tax returns and the state of the books
4. **Review & send**: check everything and submit it to Numix

Follow every step in order. Never skip a step, and never call a tool that saves or submits before the client has given or confirmed the information.

## Important considerations

- **Progress is saved as a draft.** `update_onboarding` and `attach_onboarding_file` save the client's progress; nothing is sent to Numix until Step 4 (`submit_onboarding`). The client can stop at any time and continue later, here or on the dashboard: both use the same draft.
- **One place at a time.** The dashboard auto-saves too. If the client has the onboarding open on the dashboard while you work here, the next save on either side can overwrite the other. Ask them to close the dashboard's onboarding page while you continue here.
- **Only save what the client told you.** Never invent, guess or "fill in" a value, and never save a field the client didn't give or confirm. Empty fields are normal in a draft. Use only what the tools return. Calculations (totals, differences, percentages) are fine, but only from numbers the tools returned: never bring in a number from anywhere else (no rates, estimates or defaults of your own), and never assume or guess a value. You may summarize what the tools return in your own way (e.g. totals, the most frequent vendor). Give advice only when the client asks for it, and then say it's not professional financial or tax advice. If no tool gives what the client asks about, tell them you can't get that information here.
- **The EIN is entered on the dashboard, never in the chat.** For security, the client types their EIN on the dashboard's company step (https://app.numix.app/dashboard/onboarding?step=company): never ask for it here, and if the client starts typing it, ask them to enter it on the dashboard instead. `get_current_onboarding` shows only its last 4 digits (e.g. `**-***6789`), which is how you see it's saved. The tools don't accept an EIN.
- **Submitting needs two-factor authentication and the account owner.** Saving progress doesn't, but `submit_onboarding` needs the client's approval with a code from their authenticator app on a Numix page (never in the chat), and only the account owner can submit. Team members can fill everything in and then ask the owner to submit.
- **Files over 2 MB can't be uploaded from here.** The client attaches them on the dashboard's documents step (https://app.numix.app/dashboard/onboarding?step=documents); they then show up here too.
- **Uploads from the chat only where the app can run commands.** Files are uploaded with a command (`curl`) to the upload link. If you can't run commands here, or the upload fails without an HTTP status (e.g. the host can't be reached), don't retry and don't ask the client to change their app's settings: they attach the file on the dashboard instead (see each step).
- **Interactive forms with a table fallback.** Where a step asks for several fields, display an interactive form if your client supports it; otherwise show a structured table in the chat and ask for the values.
- If a tool keeps failing, don't loop: tell the client what went wrong and point them to support at office@numix.co.

## Step 0. Welcome and pick up where the client left off

1. Start by calling `get_user_info`, `get_company_info` and `get_current_onboarding`. You don't need to announce each call.
2. Welcome the client by name and company. Explain in a few sentences what onboarding covers (the four steps above), that progress is saved as they go, and that nothing is sent to Numix until they review and submit it at the end.
3. Check where they are, using the `get_current_onboarding` result:
   - **`found: false`**: they haven't started. Go to Step 1.
   - **`remaining_steps` is empty**: the onboarding was already submitted. Tell the client, then check the connections it should have set up, as in 4.3 (steps 1 to 3): call `list_integrations` and compare it with what the `connections` section expects.
     - **Some are missing** (e.g. setting them up failed or was interrupted last time): list them and offer to set them up now. If the client agrees, continue with 4.3, step 4.
     - **All are there**, or the client selected nothing: show where each connection stands (as in 4.4), offer a short summary of what was sent, and end the process unless they explicitly want to change and resubmit something.
   - **Otherwise**: show a short checklist of the four steps, marking the ones in `completed` as done, and continue with the first step in `remaining_steps`. If the client wants to revisit a completed step, do that first.
4. Check `totp_enabled` in the `get_user_info` response. If it's not enabled, tell the client now (so it isn't a surprise at the end) that they can fill everything in, but need to turn on two-factor authentication before submitting: https://app.numix.app/dashboard/me?active=security.
5. Remind them to close the onboarding page on the dashboard while you work here.

Do not proceed until the client is ready to continue.

## Step 1. Company details

Collect the company's legal details, the main contact and the business address. Numix already has some of this from the client's agreement, so most of it is a review.

### 1.1 Prepare the starting values

- **Company**: if `get_current_onboarding` returned a `company` section, start from it: that's what the client saved before. Otherwise start from `get_company_info`, as the dashboard does:
  - `legal_company_name` and `entity_type` as on file
  - `country`: "United States"
  - `address` on file is one line: split it into `street`, `suite`, `city`, `state` and `zip` where you can, and let the client confirm
- **Main contact**: if the onboarding has a `contact` section, start from it. Otherwise use the name and email from `get_user_info`.

The EIN only ever shows its last 4 digits (e.g. `**-***6789`), whichever source it came from. Never ask for the rest: the client enters it on the dashboard (1.4).

### 1.2 Offer the EIN letter

Ask whether the client has their IRS EIN confirmation letter (CP 575 or 147C): Numix can read the company details from it. If they share it:

1. Call `generate_extraction_upload_link` with the file name, and upload the file as the tool describes (the file must be 2 MB or less).
2. Call `get_extraction_result` with the `execution_id`. While the status is `PENDING` or `RUNNING`, wait a few seconds and call it again, for about a minute at most.
3. When it `SUCCEEDED` with an `output`, use `business_name`, `entity_type` and `address` in place of the starting values for those fields. Keep the starting value for any field the letter didn't give. The EIN comes back masked (`ein_raw`, last 4 digits only): the client enters it on the dashboard (see 1.4).

If the upload isn't possible (the file is over 2 MB, you can't run the upload command, or it fails without an HTTP status), or the extraction failed or found nothing, read the letter yourself if the client shared it in the chat, except the EIN; otherwise continue with the starting values.

Map the entity type as written on the letter:

| On the letter | `entity_type` |
| --- | --- |
| C Corp, C Corporation, Corporation | `c_corp` |
| S Corp, S Corporation | `s_corp` |
| LLC (single-member or multi-member) | `llc` |
| Partnership | `partnership` |
| Sole Proprietor, Sole Proprietorship | `sole_proprietorship` |

Tell the client which fields came from the letter. Also tell them they can attach the same letter as their EIN confirmation document in Step 3, so they don't have to look for it twice.

If they don't have it, continue with the starting values.

### 1.3 Review the details with the client

Display an interactive form, or a table in the chat, with three sections. Mark the values that came from the agreement or the letter, and the required fields (*):

**Company information**

| Field | Saved as | Rules |
| --- | --- | --- |
| Legal company name* | `company.legal_company_name` | As registered |
| Business structure* | `company.entity_type` | One of: C-Corp (`c_corp`), S-Corp (`s_corp`), LLC (`llc`), Partnership (`partnership`), Sole Proprietorship (`sole_proprietorship`) |
| EIN (tax ID)* | Entered on the dashboard | Never asked here. Show the last 4 digits if it's saved; otherwise say they'll enter it on the dashboard in 1.4. If the client doesn't have it yet, set `company.ein_later` to true instead |

**Main contact**

| Field | Saved as | Rules |
| --- | --- | --- |
| Name* | `contact.name` | The person Numix contacts about the company |
| Email* | `contact.email` | A valid email address |

Tell the client that changing the main contact only changes who Numix contacts about the company, not their account: they still sign in with their current email.

**Business address**

| Field | Saved as | Rules |
| --- | --- | --- |
| Country | `company.country` | "United States" unless the client says otherwise |
| Street address* | `company.street` | |
| Apartment, suite, etc. | `company.suite` | Optional |
| City* | `company.city` | |
| State* | `company.state` | In the United States, the 2-letter code (e.g. `CA`, `TX`); elsewhere, the state or province as written |
| ZIP code* | `company.zip` | Postal code outside the United States |

Let the client correct anything, then read the final values back and get their confirmation.

### 1.4 Save

1. Call `update_onboarding` with the confirmed `company` and `contact` values. Include the values taken from the agreement or the letter once the client has confirmed them: they aren't in the draft yet. If the client chose to add the EIN later, send `ein_later: true`.
2. **The EIN, on the dashboard.** If `get_current_onboarding` shows no EIN and `ein_later` isn't true, tell the client: "For security, please enter your EIN on the dashboard, not here: https://app.numix.app/dashboard/onboarding?step=company. Everything else you've given me is already saved there. Tell me when it's done, and close that page afterwards." Wait for them, then call `get_current_onboarding` again and check that the EIN shows its last 4 digits. To change a saved EIN, it's the same page.
3. Check that every required field (*) is filled, and the EIN is either saved (its last 4 digits show) or `ein_later` is true:
   - **All filled**: call `update_onboarding` with `complete_steps: ["company"]`, tell the client the step is done, and go to Step 2.
   - **Something is missing**: list what's missing. The progress is saved, so the client can find the missing details and continue later. Don't mark the step done and don't go to Step 2 until it's complete: the onboarding can't be submitted without the company step.

## Step 2. Financial connections

Find out where the company's money moves: the banks and cards it uses, who runs payroll and where the books are kept. Nothing is connected in this step: the client only tells Numix what they use. How to connect each one comes after the onboarding is submitted.

Start from the `connections` section of `get_current_onboarding` if there is one, and show the client what's already saved.

### 2.1 Banks and cards

Ask which banks and cards the company uses. They can pick any number of these:

| Bank or card | Key | How transactions can be synced |
| --- | --- | --- |
| Chase (Business) | `chase` | Plaid or manual upload |
| Chase Commercial / J.P. Morgan | `chase_commercial` | Manual upload |
| Wells Fargo | `wells_fargo` | Plaid or manual upload |
| U.S. Bank | `us_bank` | Plaid or manual upload |
| Mercury | `mercury` | Plaid or manual upload |
| Bank of America | `bank_of_america` | Plaid or manual upload |
| Silicon Valley Bank (SVB) | `svb` | Manual upload |
| American Express | `amex` | Manual upload |
| Brex | `brex` | Manual upload |
| Ramp | `ramp` | Manual upload |
| Capital One | `capital_one` | Manual upload |
| East West Bank | `east_west` | Manual upload |
| Rho | `rho` | Manual upload |
| Thread Bank (Every) | `thread` | Manual upload |
| Grasshopper | `grasshopper` | Manual upload |

For any bank or card not in the list, add `other` to the keys, and put their names in `other_banks`, separated by commas (e.g. "First Republic, Citi"). Their transactions are synced by manual upload.

After the client picks, show a short table of their banks and cards with how each one's transactions can be synced (the last column above).

### 2.2 Payroll

Ask whether the company runs payroll (`payroll.runs`):

- **Through a payroll provider** (`provider`): ask which one (`payroll.provider`): Gusto (`gusto`), Rippling (`rippling`), Deel (`deel`), ADP (`adp`), Paychex (`paychex`), Justworks (`justworks`), or another provider (`other`, with its name in `payroll.other_provider`).
- **No payroll** (`none`): no provider. Send `provider` and `other_provider` as empty strings.

### 2.3 Accounting software

Ask where the books are today (`accounting.books`):

- **In accounting software** (`software`): ask which one (`accounting.provider`): QuickBooks (`quickbooks`), Xero (`xero`), NetSuite (`netsuite`), Sage Intacct (`sage_intacct`), or other software (`other`, with its name in `accounting.other_provider`).
  - For QuickBooks, tell the client they'll connect it themselves from Connections on the dashboard (https://app.numix.app/dashboard/settings/connections) once onboarding is done. Nothing else to do here.
- **Starting fresh** (`fresh`): no software. Send `provider` and `other_provider` as empty strings.

### 2.4 Save

1. Read the client's choices back to them as a summary (banks and cards with how they sync, payroll, accounting) and get their confirmation.
2. Call `update_onboarding` once, with the `connections` the client confirmed and `complete_steps: ["accounts"]`.
   - `banks` replaces the whole saved list: always send the complete list, including banks that were saved before and the client kept.
   - Use the keys from the tables above, never the display names. For a bank, provider or software not in the lists, use `other` and its name.
3. Tell the client the step is done, and go to Step 3.

Nothing in this step is required: if the client doesn't know something yet, they can skip it and the step is still marked done, as on the dashboard. Mention that they can come back and change it any time before submitting.

## Step 3. Documents & history

Collect the company's documents, its tax history and where its books stand. Numix uses them to verify the company details and to pick up the bookkeeping.

Start from the `documents` section of `get_current_onboarding` if there is one, and show the client what's already saved, including the files attached so far (by name).

### Attaching a file

Use this procedure for every file in this step:

1. Call `generate_onboarding_upload_link` with the file name, and upload the file as the tool describes. The file must be 2 MB or less.
2. When the upload returned HTTP 204, call `attach_onboarding_file` with the `key`, the document kind and the file size in bytes.
3. Tell the client the file is attached.

If the client attaches several files, upload them all in one command that prints one status line per file, then attach each uploaded file. Attach at most 10 files of each kind, as on the dashboard.

If a file is over 2 MB, you can't run the upload command, the upload fails without an HTTP status, or it fails twice, don't retry: ask the client to attach it on the dashboard's documents step (https://app.numix.app/dashboard/onboarding?step=documents). It then shows up here too.

To remove an attached file (e.g. the client attached the wrong one), confirm which file by its name and kind, then call `remove_onboarding_file` with its `id` (from `get_current_onboarding` or `attach_onboarding_file`).

### 3.1 Company documents

These help Numix verify the company information. Ask the client to attach:

| Document | Kind | What it is |
| --- | --- | --- |
| Formation documents | `formation` | Articles of incorporation, organization or equivalent |
| EIN confirmation | `ein_confirmation` | The IRS letter confirming the company's tax ID (CP 575 or 147C) |

If the client shared their EIN letter in Step 1, offer to attach that same file as the EIN confirmation, rather than asking for it again.

### 3.2 Tax history

Ask whether the company has filed a tax return before (`documents.tax_filed`):

- **Yes, we have prior tax returns** (`yes`): ask them to attach their most recent returns (kind `tax_returns`). Numix confirms later which years are needed, so the latest ones are enough to start.
- **No, we haven't filed yet** (`no`): nothing to attach.

### 3.3 Bookkeeping history

Ask about the current state of the books (`documents.books_state`):

- **Up to date** (`up_to_date`) or **Behind, needs catching up** (`behind`): ask
  - which month the books were last completed through (`documents.books_through`, e.g. "December 2025")
  - for their existing bookkeeping records (kind `bookkeeping`), for example their latest balance sheet and profit & loss
- **We haven't kept books yet** (`none`): nothing else to ask. Send `books_through` as an empty string.

### 3.4 Save

1. Attach the files as the client shares them (see "Attaching a file" above); each one is saved straight away.
2. Read the answers back to the client: tax history, the state of the books and the month they were completed through, and the files attached for each kind. Get their confirmation.
3. Call `update_onboarding` once, with the confirmed `documents` answers (`tax_filed`, `books_state`, `books_through`) and `complete_steps: ["documents"]`.
4. Tell the client the step is done, and go to Step 4.

Nothing in this step is required, as on the dashboard: if the client doesn't have a document at hand, they can skip it and attach it later, here or on the dashboard, any time before submitting. Tell them which documents are still missing, so they know what to look for.

## Step 4. Review & send

Show the client everything they're about to send, submit it to Numix, and set up the connections they selected.

### 4.1 Review the summary

Call `get_current_onboarding` again: the client may have changed something on the dashboard since. Show a short summary, one line per step, as the dashboard does:

| Step | Summary |
| --- | --- |
| Company details | Legal company name · business structure (e.g. "Acme Inc · C-Corp") |
| Financial connections | Number of banks and cards (each name in `other_banks` counts as one; `other` itself doesn't) · payroll provider, or "No payroll" · accounting software, or "Starting fresh books" (e.g. "4 banks · Gusto · QuickBooks") |
| Documents & history | Number of attached files · "Prior returns" or "No prior returns" · "Books up to date", "Books behind" or "No books yet" (e.g. "3 files · Prior returns · Books behind") |

Write "Not started yet" for a step with nothing saved. Then:

- Offer to show the full details of any step, and to change anything before sending. To change something, go back to that step, then return here.
- Mention anything still missing that would help Numix, e.g. documents they haven't attached yet. It doesn't block sending: they can share it later.
- **The company step must be done** (in `completed`) before sending, as on the dashboard. If it isn't, tell the client to finish their company details first, and go back to Step 1.

### 4.2 Send to Numix

1. Ask the client for explicit confirmation that everything is correct and they want to send it to Numix. Do not proceed without it.
2. Check two-factor authentication:
   - If `totp_enabled` (from `get_user_info`) is false, the client can't send it from here yet: they need to turn on two-factor authentication first (https://app.numix.app/dashboard/me?active=security). Their progress is saved: they can come back after, or send it from the dashboard's review step (https://app.numix.app/dashboard/onboarding?step=review). End the process.
3. Call `submit_onboarding`. If it returns `status: "approval_required"` and an `approval_url` instead of saving anything, show the client the link, ask them to open it and enter the code from their authenticator app on that Numix page, and wait until they say it's done. Then call the tool again with the same input. Approval lasts 15 minutes; if a later call asks again, repeat this. Never ask for the code in the chat.
   - **Only the account owner can send it.** If the tool says so, tell the client: their team member who owns the account needs to review and send it. Everything they filled in is saved, so the owner only has to send it. End the process.
   - On any other error, tell the client it couldn't be sent, and try once more. If it fails again, point them to the dashboard's review step or support (office@numix.co).

### 4.3 Set up the connections

Once the onboarding is sent, create an integration for each bank, card, payroll provider and accounting software the client selected in Step 2, as the dashboard does. They then appear under Connections on the dashboard, ready for the client to connect. This step can be resumed: if it's interrupted or fails, the next session picks it up from Step 0.

1. **Build the expected list** from the `connections` section of `get_current_onboarding`, with these rules. If the client selected nothing in Step 2, there's nothing to set up: go to 4.4.

| Selected | `type` | `key` | `name` | `description` |
| --- | --- | --- | --- | --- |
| Bank synced through Plaid: `chase`, `wells_fargo`, `us_bank`, `mercury`, `bank_of_america` | `plaid` | the bank's key | the bank's name from the Step 2 table | "Connect your <name> accounts through Plaid." |
| Any other bank in the list | `manual_bank` | the bank's key | the bank's name | "Invite office@numix.co to <name> as a view-only user, or upload your statements." |
| Each name in `other_banks` | `manual_bank` | the name in lowercase, with every run of other characters replaced by `_`, and no `_` at either end (e.g. "First Republic" → `first_republic`) | the name as typed | Same as above |
| Any payroll provider, Gusto and Deel included (only if `payroll.runs` is `provider`) | `manual_payroll` | the provider's key, or for `other` the provider's name as a key (as above) | the provider's name, or `other_provider` | "Invite office@numix.co to <name> with read-only access to your payroll reports." |
| QuickBooks (only if `accounting.books` is `software`) | `qbo` | `quickbooks` | QuickBooks | "Connect QuickBooks from Settings › Connections." |
| Any other accounting software | `manual_accounting` | the software's key, or for `other` the software's name as a key (as above) | the software's name, or `other_provider` | "Invite office@numix.co to <name> with read-only access to your books." |

   Leave out the `other` key itself, and any `other` provider or software without a name. Each type and key appears once.

2. **Check what already exists**: call `list_integrations`. An expected integration exists if one has the same `type` and `key`.
3. **The ones to create** are the expected ones that don't exist yet. If there are none, go to step 6.
4. **Confirm with the client**: show every integration to create (name · how it connects, from its description), and any that already exist, marked as such. Ask whether to create them. Create only after a yes; if the client wants to leave some out, leave those out.
5. **Create them**: call `create_integrations` with `source: "onboarding"` and the confirmed list, at most 25 per call. It may first return an `approval_url`, as in 4.2: handle it the same way. If a call fails, try once more.
6. **Verify**: call `list_integrations` again, and check every expected integration the client didn't leave out is there (same `type` and `key`). Never report the setup as done from the create call alone.
   - **All there**: go to 4.4.
   - **Some missing**: tell the client which ones (by name), that the onboarding itself was sent, and that they can add the missing ones from Connections on the dashboard (https://app.numix.app/dashboard/settings/connections), or ask you again later: the next session finds them missing and offers to finish (Step 0).

The onboarding is already sent at this point, whatever happens here: never submit it again to retry this step.

### 4.4 What's next

Only after step 6 of 4.3 (or if there was nothing to set up), tell the client:

- Numix has received their information. The team will review everything and reach out if they need anything else.
- **Their connections**, from the last `list_integrations`, each by name with its state:
  - **Connected** (`connected` is true) or **Access confirmed** (`access_confirmed` is true): done, nothing to do.
  - **To do**: neither is true. Give the client where to do it, and never write the steps for another company's product yourself:
    - **Manual ones** (`manual_bank`, `manual_payroll`, `manual_accounting`): the integration's `link`. It opens Numix's "Give access" dialog for that bank or provider, with Numix's own steps, the email to invite and a **Confirm access** button. The client presses it once they've sent the invite.
    - **Direct ones** (Plaid, QuickBooks): Connections on the dashboard (https://app.numix.app/dashboard/settings/connections).
  - If any are missing (4.3, step 6), list them separately as not set up yet.

  If the client comes back saying they've done some, call `list_integrations` again and show the new states. Only `connected` or `access_confirmed` from the tool counts as done: if one still shows neither, tell them it isn't confirmed yet and give its link again.
- Numix also created tasks for connecting each one. Offer to show them with `fetch_tasks`.

This ends the onboarding.
