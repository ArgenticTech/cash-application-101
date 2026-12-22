---
name: prepare-erp-import
description: Turn matched payments into an import file for an accounting system or ERP such as NetSuite, Sage Intacct, Dynamics, Acumatica, SAP or QuickBooks. Use when someone wants a payment import CSV, or wants an import file checked before loading it.
---

# Prepare an accounting import

Goal: a file that follows the user's own template, contains only approved matches, and agrees with the bank total.

## Start from their template

Accounting systems are configured differently, so a generic layout often fails. Ask for one of these, best first:

1. A file that imported successfully before
2. The import template or saved mapping from their system
3. Their system's name and the fields it requires for a customer payment

If they've already told you they have none, or they asked for the file straight away, draft one, offer to redo it from their template, and label it **"Draft layout, not tested in your system."** Never call a file "ready" for a named system unless the user has given you a template or a working example that it follows.

Also confirm that their system can import payments **with invoice applications**. Some can import only the payment and need the invoices selected on screen. If you aren't sure, say so and suggest checking the system's help or their administrator.

## Usual fields

customer ID, payment date, posting period, payment method, reference number, deposit or bank account, currency, payment amount, invoice number or internal ID, amount applied, discount, deduction account, memo.

Use IDs from the user's export. Never make up a customer ID, invoice ID or account code.

## Build it

1. Include only payments the user has approved. Put the rest in a separate exceptions file.
2. Keep leading zeros and document numbers as text.
3. Follow the template's date format, decimal format, column order and header names.
4. Use one row per applied invoice, unless the template says otherwise.
5. Give each payment a reference that won't be repeated, so a second import can be spotted.
6. Use the date the bank received the money as the payment date, unless the user's policy differs.
7. Treat credit memos with care. Some systems accept a negative row, and others need the credit applied separately. Follow the template, or ask.

## Check it

- Required fields are filled
- Applied amounts don't exceed each document's open balance, ignoring the sign for credits
- The same payment doesn't appear twice
- Rows for each payment add up to the payment amount
- The file total plus the exceptions total equals the bank or remittance total

Report the count and total for the import file, the exceptions file and the source.

## Hand it over

Advise loading one or two payments in a test account or small batch first, then comparing the result with the bank total. The user loads the file. Don't post to a live system on your own.
