---
name: identify-payer
description: Work out who sent a payment from a bank line, deposit description, check, or payment email. Use for questions like "who paid me?", "what is this ACH deposit?", or an unfamiliar name on a business bank statement.
---

# Identify the payer

Goal: name the most likely payer, show the evidence, and say how to confirm it.

## Read the bank line

Bank descriptions are cut short and vary by bank. Look for:

| Clue | What it means |
|---|---|
| `ORIG CO NAME`, `CO NAME` | Name the sender registered for ACH. It may be a payment platform, not the customer. |
| `ORIG ID`, `CO ID` | The sender's ACH company ID. It is often an EIN with a digit in front. The same ID on earlier deposits is strong evidence. |
| `CO ENTRY DESCR` | A short label such as `PAYMENT`, `EDI PYMNTS` or `VENDORPAY`. |
| `SEC` | ACH format. `CCD` can carry one line of remittance and `CTX` can carry many. `PPD` is for consumer accounts. |
| `IND ID`, `IND NAME` | Often your vendor number or name in the payer's system. |
| `TRACE#`, `TRN` | A reference to quote when asking the bank or payer. |
| `ORIG`, `ORG`, `OBI`, `RFB` | Wire fields for the sender, a message, and a reference. |
| `MERCHANT`, `BANKCARD`, `SETTLEMENT` | Usually card sales paid out by your card processor, net of fees or as a batch. One deposit can cover many customers. |

## Check whether a platform paid on someone's behalf

Many companies pay suppliers through accounts payable platforms such as Paymode, BILL, Tipalti, AvidXchange, Corpay or Coupa. The bank line can show the platform while the real customer appears only in the remittance. When the sender looks like a platform:

1. Say that the platform sent the money and the customer is still unknown.
2. Look for the remittance: an email from the platform around the payment date, or its supplier portal.
3. Tell the user to reach the portal through a known address, not a link in an unexpected email.

## Compare with what the user has

In order of strength:

1. A remittance with the same amount and a close date
2. The same company ID or account on an earlier payment they've identified
3. A customer name that matches, allowing for legal names, trade names and abbreviations
4. An open invoice, or a combination of invoices, with the same amount

An amount match alone is weak. Many invoices share amounts.

## Answer

- **Payer:** name, or "Not identified"
- **Sent through:** the platform or processor, if there is one
- **Confidence:** confirmed, probable or possible
- **Evidence:** the exact text or file row for each clue
- **To confirm:** the single most useful next step, such as the portal to check or a question for the bank

Don't present a guess as a fact. Use public web searches only if the user agrees, and never search for account numbers or full bank descriptions.
