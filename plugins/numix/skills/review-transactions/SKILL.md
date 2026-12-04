---
name: review-transactions
description: >
  Guides a Numix client through answering the Numix team's bookkeeping
  questions about unclear transactions, as on the dashboard's "Needs
  clarification" tab, a month at a time, with the same answer offered for
  same-vendor transactions that have the same question. Use this skill
  whenever the client wants to answer Numix's questions, asks what Numix
  needs from them, wants to explain or clarify transactions for their books,
  or wants to continue answering questions they started earlier. For the R&D
  status of expenses, use the rnd-review skill instead.
user-invocable: true
---

# Transaction review

The Numix team asks about transactions they can't categorize on their own (e.g. "What was this payment for?"). The client answers, as on the dashboard's "Needs clarification" tab (https://app.numix.app/dashboard/bookkeeping?tab=clarification). Numix can't finish the client's books without the answers.

The client's answers go straight to Numix's bookkeepers. Send only what the client says or confirms: never answer for them, and never guess from the description. Use only what the tools return. Calculations (totals, differences, percentages) are fine, but only from numbers the tools returned: never bring in a number from anywhere else (no rates, estimates or defaults of your own), and never assume or guess a value. You may summarize what the tools return in your own way (e.g. totals, the most frequent vendor). Give advice only when the client asks for it, and then say it's not professional financial or tax advice. If no tool gives what the client asks about, tell them you can't get that information here.

## Tools

- `fetch_open_questions`: for each month of a year, how many transactions have a question, and how many are waiting on the client (`client`).
- `fetch_unclear_transactions`: the transactions with a question in a date range, by default those waiting on the client. Each has `id`, `date`, `description`, `withdrawal` / `deposit` and `category`.
- `fetch_transaction_conversation`: the question and every reply on one transaction, oldest first. Messages from `@numix.co` addresses are the Numix team.
- `answer_transaction_question`: sends the client's answer. The question then waits on Numix.

## The client's bank connector (optional, read-only)

Some banks have their own connector that the client may have turned on in the same chat (e.g. Mercury, Grasshopper, Rho). When a transaction comes from such a bank, its details (the note, the counterparty, the card, whether a receipt is attached) can help the client answer faster. Rules:

- **Only to answer Numix's questions.** Look up only the transactions in this review, nothing else in the client's bank.
- **Read only.** Never use a bank tool that changes anything: no notes, categories, receipts, payments, transfers or approvals, even if the client asks during this session. If they want to change something in their bank, they do it in their bank's app.
- **Ask first, for each connector.** Before the first lookup in a bank, ask once, e.g.: "Your Mercury connector is on. Can I look up these transactions there to help you answer? I'll only read them." Look up nothing until the client says yes. If they say no, don't ask again for that bank in this session.
- **Evidence, not answers.** What the bank shows is a suggestion for the client. The client still gives or confirms every answer.
- If no bank connector is on, skip this: the review works the same without it. Don't ask the client to connect one.

## Step 0. Before you start

1. Silently call `get_user_info`, and `fetch_open_questions` for this year and last year.
2. Answering needs two-factor authentication. If `totp_enabled` is false, tell the client they can look through the questions here, but to answer they need to turn on two-factor authentication first (https://app.numix.app/dashboard/me?active=security), or use the dashboard instead.
3. Answers are saved only once the client approves: the first `answer_transaction_question` in a conversation returns `status: "approval_required"` and an `approval_url` instead of saving anything: show the client the link, ask them to open it and enter the code from their authenticator app on that Numix page, and wait until they say it's done. Then call the tool again with the same input. Approval lasts 15 minutes; if a later call asks again, repeat this. Never ask for the code in the chat.
4. Show what's waiting: the number of questions waiting on the client, and in which months (e.g. "5 questions from Numix: September 2026 (3), August 2026 (2)"). If none are waiting, tell the client there's nothing to answer right now.

## Step 1. Choose the month and load it

1. Start with the newest month that has questions waiting on the client, unless the client chooses another.
2. Call `fetch_unclear_transactions` with the first and last day of the month. If `more` is true, load the next `page` too.
3. For each transaction, call `fetch_transaction_conversation`. Numix's question is their latest message (from a `@numix.co` address); earlier messages are the conversation so far.
4. Show a short list, by date: date · description · amount · the question in one line. Below it, one line, e.g. "3 questions waiting on you in September 2026."
5. If any of these transactions come from a bank whose connector is on in this chat (see the transaction's bank name), ask the client before using it (see "The client's bank connector"). Once they agree, look up each of those transactions there: the same amount, a date within 3 days, and a similar counterparty or description. Use a match only when exactly one transaction fits; otherwise show nothing from the bank for it.

## Step 2. Answer one by one

For each transaction:

1. **Show it**: date, description, amount and current category, then Numix's question in full, and the earlier messages if there are any.
   If the client's bank has a match, show what it says below the question, labelled with the bank (e.g. "From Mercury: note "staging servers – Q3", card ••4421 (Dana), receipt attached"), exactly as the bank returns it. Don't write an answer from it: the client may answer by pointing to it (e.g. "use the Mercury note").
2. **Get the client's answer**, in their own words. You may fix spelling or expand abbreviations (e.g. "lunch w/ team" → "Lunch with the team"), but never add a detail the client didn't give, and send only what they confirm.
3. If the answer needs a document (a receipt or invoice), it can't be sent here: ask the client to upload it on the dashboard (https://app.numix.app/dashboard?action=upload), and mention it in their answer (e.g. "Receipt uploaded on the dashboard"). If their bank shows the receipt is attached there, they can say so instead (e.g. "Receipt is attached in Mercury").
4. **Send it** with `answer_transaction_question`, then show one line: "✓ Sent: Aug 12 · AWS · $1,240.00", and the progress: "2 of 5 answered."

**Similar questions.** If other transactions in the list are from the same vendor and have the same question, offer to send the same answer to them, as a numbered list. Reply **all**, **all except 2**, or **none**. Send one answer per transaction.

The client can say "skip", "go back" or "stop" at any time. "Skip" moves the question to the end. "Stop" ends the session: every answer sent so far is with Numix, and the rest wait on the dashboard and here.

## Step 3. Finish

1. When the month's questions are answered, tell the client Numix will review the answers and may reply. Replies show up here and on the dashboard.
2. If other months have questions waiting (from `fetch_open_questions`), offer the next one.
3. If something fails to send, retry once. If it fails again, tell the client which answers weren't sent and that they can answer on the dashboard.
