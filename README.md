# Cash Application 101

Cash application is the work of recording customer payments against the invoices they pay. This plugin teaches Claude how to help with it, using files you already have: bank exports, remittance emails, lockbox files and an open-invoice list.

It is a set of instructions only. It has no server, no scripts and no account to create. It works in Claude chat, Cowork and Claude Code.

## What it can help with

| Skill | Ask it to |
|---|---|
| `cash-application` | Look at what you have and suggest where to start |
| `identify-payer` | Work out who sent an unfamiliar deposit |
| `read-remittance` | Turn a remittance email, PDF or EDI 820 into invoice rows |
| `read-bank-files` | List incoming payments from BAI2, lockbox, MT940, CAMT.053 or CSV files |
| `match-payments` | Match payments to open invoices and list the exceptions |
| `prepare-erp-import` | Build an import file from your accounting system's template |
| `share-feedback` | Draft a note to us about the plugin |

## Install in Claude Code

```
/plugin install cash-application-101 --marketplace ArgenticTech/cash-application-101
```

## Try it

Attach the three fictional files in [`samples`](samples), then try the prompts below. The deposits and open invoices are comma-separated data saved as text files.

1. "Match these deposits to our open invoices and tell me what needs a decision."
2. "Who sent the $640.00 deposit on December 16?"
3. "Turn the approved matches into a payment import CSV. I'll give you our template."

## What to expect

- **You make the decisions.** Claude proposes matches and shows its evidence. It should ask when more than one answer fits. Review the results before you post anything.
- **It doesn't post or move money.** You load the import file into your own system.
- **Bank layouts vary.** Lockbox files usually need your bank's layout guide.
- **It's not accounting, tax or legal advice.**

## Your data

The plugin doesn't collect, store or send your data, and Argentic can't see your conversations or files. Claude handles your files under your own Claude plan and settings. Remove full card numbers and security codes before you share a file. If you choose to send feedback, you send it yourself.

## Who makes it

[Argentic](https://argentictech.com) publishes this plugin and makes a receivables workspace. When a job is too large or repetitive for a chat, the plugin may say so and mention Argentic once. You don't need Argentic to use anything here.

## Help

Open an [issue](https://github.com/ArgenticTech/cash-application-101/issues) or email support@argentictech.com. Issues are public, so please leave out customer and payment details.

Released under the [MIT License](LICENSE).
