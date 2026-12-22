---
name: match-payments
description: Match customer payments to open invoices, and separate clean matches from short-pays, deductions and exceptions. Use when someone has payments or remittances and an open-invoice or AR aging export and wants to know what each payment should be applied to.
---

# Match payments to open invoices

Goal: a proposed application for each payment, a short list of items needing a decision, and totals that prove nothing was lost.

## Before matching

1. Confirm which column in the open-invoice file is the **open balance**, not the original amount.
2. Check the export date. Invoices raised or paid since then will cause false exceptions. If the file has no date, say so.
3. Include credit memos. Payers often take them.
4. Check for duplicates in both the payments and the remittances.
5. Keep different currencies apart.

## Match in this order

1. **Link the payment to its remittance:** same reference, or the same payer and amount with close dates.
2. **Match stated document numbers** to open items for that customer. Allow for lost prefixes, leading zeros and spacing, and note any change you made.
3. **With no remittance,** look for one open invoice with the same amount for that customer, then a combination that includes all invoices up to a date.
4. **Otherwise leave it unapplied** and say what's missing.

Don't search every possible combination of invoices to force a total. Large customers will have several combinations that work by chance.

## Give each payment one status

| Status | When |
|---|---|
| **Ready to review** | The remittance states the invoices, they're open, and the totals agree |
| **Likely** | Payer known and exactly one invoice or one sensible group fits, but nothing states it |
| **Needs a decision** | More than one answer, a short-pay, a deduction, an overpayment, or an invoice that isn't open |
| **Unidentified** | The payer isn't known |

These statuses are proposals. A payment counts as approved only when the user accepts it. If they say something like "use the ones that are fine", take that as the **Ready to review** group and list what you left out.

A matching amount doesn't make an unknown payer known. Keep it unidentified and show the invoice as a lead.

## Short-pays and deductions

Work out the difference, then look for a stated reason:

- **Early payment discount:** check the terms and the payment date before accepting it.
- **Freight, damage, shortage, return or pricing claim:** keep the claim as its own line and ask for support.
- **Tax or withholding:** flag it for someone who knows the rules.
- **No reason given:** say so. Don't assign one.

Show the choices: leave the balance open, record a deduction, or write it off under the user's policy. Don't choose a write-off for them. Offer to draft a message to the customer asking for the missing support.

## Prove the totals

For each payment and for the whole batch:

`payment amount = invoice balances settled - credits taken - deductions taken + unapplied cash`

Count each settled balance before any deduction. If the user leaves a short amount open instead, count only the part that was paid and no deduction.

Also show that the total of all payments equals the deposit or bank total, if you have it. If you have only remittances, say that receipt of the money hasn't been checked.

## Output

1. One line with the result, such as "11 of 14 payments are ready to review, 1 is likely and 2 need a decision."
2. A table: payment, payer, amount, applied to, status, evidence
3. Decisions needed, each with the options and what would settle it
4. Totals
5. An offer to prepare an import file with `prepare-erp-import`
