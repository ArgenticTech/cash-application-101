---
name: read-bank-files
description: Read bank and lockbox files and list the incoming payments. Use for BAI2, lockbox, MT940, CAMT.053, NACHA or ACH return files, bank CSV exports, and scanned lockbox PDFs, or when someone asks what a bank file contains or how to convert it.
---

# Read bank files

Goal: a clean list of incoming payments whose total agrees with the file's own control totals.

## Identify the format from the content, not the file extension

| First characters or tags | Format |
|---|---|
| `01,` then `02,` and `03,` lines | BAI2 statement |
| 94-character lines, first line starts `101` | NACHA (ACH) |
| Other fixed-width lines starting with single digits, with lockbox and batch numbers | BAI-style lockbox |
| `:20:`, `:25:`, `:60F:`, `:61:` | MT940 |
| XML containing `BkToCstmrStmt` | CAMT.053 |
| `ISA*` | EDI, often an 820 remittance |

If it doesn't fit, say so and ask which bank it came from and whether the bank supplied a file guide.

## BAI2

**Structure:** `01` file header, `02` group header, `03` account, `16` transaction, `88` continuation, then `49`, `98` and `99` trailers. Fields are separated by commas and a record normally ends with `/`. Text in a `16` record runs to the end of the line and can contain commas or slashes.

**Steps**

1. Join each `88` line to the record above it, whatever type that record is. Then split into fields.
2. Read the date from the `02` record and the currency from `03`, or `02` if `03` has none.
3. Read amounts with the currency's usual decimals. No decimal point is shown, so for US dollars the last two digits are cents.
4. Read each `16` in order: type code, amount, funds type, any funds type fields, bank reference, customer reference, text.

**Funds type fields** come before the bank reference: `S` adds three amounts, `V` adds a date and a time, `D` adds a count and then that many pairs of days and amounts. `0`, `1`, `2`, `Z` and blank add none. Skipping this step puts the references in the wrong place.

**Type codes:** 100 to 399 are credits and 400 to 699 are debits. Common incoming ones are `115` lockbox deposit, `142` ACH credit received, `165` preauthorized ACH credit and `195` incoming wire. Banks differ, so confirm any code that matters.

**Balances and summaries** sit in the `03` record. `010` is the opening ledger balance, `015` the closing ledger balance, `040` and `045` the opening and closing available balances, and `100` and `400` total credits and total debits. Don't list them as payments.

**Two separate checks**

- **Payments:** the incoming `16` amounts should equal the `100` total and its item count, if the bank gives them.
- **File is intact:** the `49` control total is the sum of the main amount fields in that account, including balances, summaries, credits and debits. Leave out the extra availability amounts that come with funds types `S` and `D`. It isn't a payment total. Its record count covers every line from the `03` through the `49`.

If the second check fails but the first passes, say both, and suggest downloading the file again.

## Lockbox files

A typical layout has headers, batches (`5`), check detail (`6`), invoice detail or overflow (`4`), batch totals (`7`) and lockbox totals (`8`).

**Field positions differ between banks.** Never guess them. Ask for the bank's layout guide or one known check to compare. Then list each check with its amount, check number, payer details and any invoice lines the bank keyed.

## NACHA, MT940 and CAMT.053

- **NACHA:** `6` records are entries and `7` records are addenda with remittance text. A company more often receives a statement or addenda report than the raw file, so check whether the file holds payments received or payments the user is sending.
- **MT940:** `:61:` is the transaction and `:86:` the description. `C` is a credit and `D` a debit. `RC` and `RD` are reversals.
- **CAMT.053:** `Ntry` is an entry and `CdtDbtInd` gives its direction. One entry can hold many `TxDtls`. Look for remittance in `RmtInf`.

## Scanned lockbox PDFs

These mix checks, stubs and invoices across pages, and reading images uses much more of the user's usage limit than text. Before a large file:

1. Read the first few pages and report what they hold.
2. Say how many pages remain, and suggest a small batch first.
3. Group pages by check. Mark any amount you can't read clearly.
4. Compare the total with the deposit amount.

## Always check totals

Compare your payments with the totals the file gives for payments, such as total credits, batch totals or the deposit amount. If they differ, don't present the list as complete. If the file gives none, say the total couldn't be checked.

## Some lines aren't one customer payment

- A lockbox deposit can hold many checks. Ask for the lockbox detail.
- A card processor settlement covers many card sales and may be net of fees.
- A returned item takes back an earlier payment.

List them, and label them this way.

## Output

`payment_date, amount, currency, method, payer_text, bank_reference, customer_reference, description, source_line`

Use the statement date as the payment date, and note a different value date in the description. Mask account numbers to the last four digits unless the user needs them in full.
