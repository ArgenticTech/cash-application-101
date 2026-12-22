---
name: read-remittance
description: Turn a remittance advice into clean invoice-level rows. Use when someone has a payment email, remittance PDF, check stub, AP portal export, spreadsheet, EDI 820 or ACH addenda and wants to see which invoices were paid, short-paid or deducted.
---

# Read a remittance

Goal: one header per payment and one row per invoice or adjustment, with totals that agree.

## What to capture

**Payment header:** payer, payee, payment date, payment method, payment reference (check, ACH trace, wire or card reference), currency, total paid.

**Rows:** document number, document date, gross amount, discount, deduction, net paid, reason or comment, source location.

Leave a field blank if the document doesn't give it. Don't fill it from assumption.

## Steps

1. **Read everything.** Emails can hold the detail in the body, an attachment or both. Check every page and sheet. If text was extracted from a scan, say so.
2. **Decide what each number means.** Columns called "Amount" may be gross or net. Test which reading adds up to the total paid. If there is one amount per invoice and it adds up to the total, record it as net paid and leave gross blank.
3. **Keep document numbers exactly as written,** including leading zeros, prefixes and suffixes. Suggest a cleaned version in a separate column if needed.
4. **Keep credits as their own rows.** Put a deduction in the invoice's deduction column when the payer ties it to that invoice, and in its own row when they don't. Always keep the reason.
5. **Check the total:** the sum of net paid must equal the payment total. If it doesn't, show the difference and the likely cause, such as a missing page or an unread row.
6. **Flag what's unclear:** unreadable digits, a statement instead of a remittance, several payments in one document, or a purchase order number where an invoice number should be.

## EDI 820 and ACH addenda

- `BPR`: payment amount (`BPR02`) and method
- `TRN`: trace or reference number
- `N1*PR` and `N1*PE`: payer and payee
- `RMR`: one paid document. `RMR02` is the document number, `RMR04` the amount paid, `RMR05` the original amount, `RMR06` the discount taken.
- `ADX`: an adjustment, with an amount and reason code
- `REF` and `DTM`: extra references and dates

Read the separators from the file, since they vary. In CTX payments the 820 is split across addenda records, so join them before parsing.

## Virtual cards

Some remittances carry a virtual card number to charge. The money hasn't arrived yet: the supplier has to process the card. Say that clearly. Never copy the full card number, security code or expiry date into the output.

## Output

Show a short summary, the header and a table of the rows. Offer the same rows as a CSV with these columns:

`payer, payee, payment_reference, payment_date, currency, document_number, document_date, document_type, gross_amount, discount, deduction, net_paid, reason, source`

Use `invoice`, `credit memo`, `deduction` or `other` for the document type. Show discounts and deductions as positive numbers, so net paid is gross less both. Show credit memos as negative.

State that this shows what the payer says they paid. It doesn't confirm that the bank received it.
