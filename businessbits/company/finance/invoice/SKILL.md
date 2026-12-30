---
name: invoice
description: Drafts, checks and issues invoices and credit notes for a small UK consultancy or agency, from what the client agreed. Works out what is due, writes the words under each line, names work included at no charge, and records each invoice so what was sent and paid can be answered later. Use when the user asks to invoice a client, bill a deposit, a balance, a milestone or a month, change or credit an invoice, chase one that is unpaid, or asks what is left to bill or who has paid.
license: MIT
compatibility: Any assistant that can read these files. Recording needs persistent files or a connected store set up by business-setup. Making a PDF needs the invoicing tool named in the profile.
metadata:
  author: Pedro Borrero, borre.ro
  support: none
  version: "0.1"
  status: draft
---

# Invoice

An invoice bills what was agreed, in words the client recognises, once. Most trouble comes from terms agreed in an email that never reached the record, so check those before the sums.

Steps are labelled: **Fetch** reads a fact exactly, **Judge** needs weighing, **Check** tests the result, **Approve** is the user's decision, **Record** writes it down.

## 1. Read the profile and the agreement (Fetch)

Read `business/profile.md` or the profile record: payment terms, VAT status, how invoices are numbered, the invoicing tool and where the records live. Read [RECORDS.md](references/RECORDS.md), then for this client:

- the accepted proposal, with its price, payment stages and what each price includes
- every numbered change agreed since
- invoices already issued, credited and paid

If there is no record of what was agreed, ask for it. Never bill from memory.

## 2. Look for terms that never reached the record (Check)

Search the email thread and call notes since the proposal was sent, for a price, a rate, extra work, or something offered free. Compare each with the proposal.

| What you find | What to do |
|---|---|
| A price or extra agreed in writing, not on the record | Propose a numbered change, with who agreed it, when and where. Bill it only once the user approves |
| Two sources that disagree, such as a rate in an email for work the proposal includes | Show both, with dates. The user decides. Never pick the higher or the lower one yourself |
| An extra mentioned but never agreed | Leave it off the invoice and tell the user |

## 3. Work out what is due (Fetch, then Check)

For each agreed line: the price, what has been invoiced, and what is left. A deposit is due when its condition is met (usually acceptance), a balance when the work meets its own (usually going live or being accepted). Check that the condition has happened and say how you know.

- Don't bill the same stage twice, or a month before it starts.
- A balance is the agreed price less what was already invoiced, so a changed price lands in the balance.
- An accepted proposal doesn't prove an invoice was sent. A PDF in a folder doesn't either.

## 4. Write the lines (Judge)

One line for each thing agreed, under the name the proposal uses.

- **Work already delivered:** what was delivered, when and for whom, in one or two sentences.
- **A deposit:** what they are getting, in the proposal's own words.
- **Work included at no charge:** its own line at 0.00, saying what it was and why there is no charge. If an earlier message quoted a price for it, say that price doesn't apply.
- Leave out internal numbers, tool names they don't know, and anything they would have to ask about.

## 5. Check what a UK invoice needs (Check)

| Every invoice | Also |
|---|---|
| A unique number | Sole trader: your own name as well as any business name, and an address where legal documents can be delivered |
| Your business name, address and contact details | Limited company: the full registered name. If one director is named, name them all |
| The client's name and address | VAT registered: the extra details a VAT invoice needs |
| What is being charged for, and when it was supplied | Not VAT registered: charge no VAT, and don't call it a VAT invoice |
| The invoice date, each amount and the total | |

This is a check, not tax advice. The current rules are at [gov.uk](https://www.gov.uk/invoicing-and-taking-payment-from-customers).

## 6. Draft it (Judge, then Approve)

Make the draft with the tool the profile names. Without one, lay the invoice out for the user to put into their own template.

**Payment details:** the tool or the template adds them. Don't ask for them, read them out, copy them into a record or repeat them in the conversation.

Open the draft and look at it: the right name and address, one page where possible, amounts that match the agreement, and nothing cramped or missing. Then show it, and say what it bills, when it is due and anything you weren't sure of. Change it as often as the user likes. A draft uses no number and records nothing.

## 7. Issue and record (Approve, then Record)

Issue only when the user approves that exact draft. Date and number it on the day it goes out, since the due date follows from it.

- Record it as `issued`, with every line, including those at no charge.
- The user sends it. Mark it `sent` only with a date and evidence, such as the sent email.
- Mark it `paid` only when the user or the bank record says so.

An issued invoice is never edited. If it is wrong, issue a credit note against it, then a new invoice with a new number.

## 8. Chase what is overdue (Judge, then Approve)

First check that it was sent, to the right person, and whether anyone replied. Then draft a short, friendly reminder in the user's voice with the number, the amount and the due date. The user sends it. If the client disputes it, stop chasing and tell the user what they said.

## 9. Check before finishing (Check)

- Every amount traces to the proposal or an approved change.
- The lines add up to the total, and nothing was billed twice.
- Any disagreement between sources was shown to the user.
- The record matches the document the client gets.
- No payment details appear in the conversation or the records.

## Output

- A draft invoice or credit note, and after approval the issued document.
- An invoice record from [RECORDS.md](references/RECORDS.md), and any approved change on the proposal record.
- On request, a table of what is agreed, invoiced, paid and left for each client.

## What it replaces

Finding the proposal, working out which part is due, remembering what was promised since, writing the lines and keeping a list of who has paid. Time saved: not yet measured.

## When it goes wrong

| Problem | What to do |
|---|---|
| No agreed price on record | Stop and ask. Propose recording the agreement first |
| The tool refuses or can't be reached | Say what it said. Don't make a lookalike document by another route |
| It was issued with a mistake | Credit note, then a new invoice |
| Nothing records payments | Say payment can't be confirmed, and ask |

## Never

- issue, send or credit an invoice without the user's yes to that exact document
- bill anything that wasn't agreed in writing
- edit or delete an issued invoice
- say an invoice was sent or paid without evidence
- show or store payment details

## About this skill

Made by Pedro Borrero at borre.ro. Part of BusinessBits, in the BoringBits repository, for one or two person UK businesses. Draft. Free to use under MIT, with credit. Provided as is, with no support.
