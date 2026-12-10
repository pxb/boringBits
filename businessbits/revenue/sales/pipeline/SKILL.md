---
name: pipeline
description: Runs the weekly sales pipeline review for a small consultancy or agency. Checks every open enquiry and opportunity has a next step and a date, drafts chasers for silent deals, closes stale ones with a reason, records outcomes and compares likely work against delivery capacity. Use when the user asks for a pipeline review, what to chase, where deals stand, whether they can take on more work, or to record a win or a loss.
license: MIT
compatibility: Any assistant that can read these files and the user's sales records, kept in persistent files or a connected store set up by business-setup.
metadata:
  author: Pedro Borrero, borre.ro
  support: none
  version: "0.1"
  status: draft
---

# Pipeline

Keep one honest list of what might turn into work, what happens next on each item, and whether the business could deliver it if it all said yes. Record every outcome, including losses, because that's what the business learns from.

Steps are labelled: **Fetch** reads a fact exactly, **Judge** needs weighing, **Check** tests the result, **Approve** is the user's decision, **Record** writes it down.

## 1. Read the profile and records (Fetch)

Read `business/profile.md` or the profile record: chase rules, capacity, voice and record mapping. Read [RECORDS.md](references/RECORDS.md), then every open enquiry, opportunity and proposal, with their latest activities. Use the one store named in the profile. Other sources (such as the inbox) supply evidence, not a second pipeline. A read-only review changes nothing.

Discovery (including scoping), proposal, won and lost describe the sales steps. Use the store's stages and human-readable categories through the profile's mapping. Don't infer meaning from opaque codes. Prospects and leads are not deals until discovery is booked. Delivery, acceptance of completed work and support happen after a win and are tracked outside this review.

For an organisation update, search by organisation, contact and email before proposing any new record. A reply in a live thread is evidence for that address. Flag only a confirmed invalid address. If no validity field is mapped, flag it once in the existing contact background or linked note; don't add a field.

List all opportunities linked to the organisation, including closed and historical ones, using the store's supported listing or relationships. Don't guess IDs or treat search results as a complete list. If you can't establish the full set, say so before proposing changes that depend on it.

## 2. Check the basics (Check)

Look for these seven faults:

- No next step or date.
- A next date in the past.
- Silence past the next point in the chase sequence.
- A mapped proposal stage with no proposal record.
- A lost item with no reason.
- A next step or dated plan written into an opportunity's description instead of an open dated action. Propose moving it to an action and trimming the description.
- An open opportunity with no category, where the store maps one.

When reconciling an organisation's deals, match new facts to the existing opportunity for each line item. Keep unrelated items and separate recurring services separate. Leave unmatched historical deals alone. Check amounts and totals against the evidence: separate one-off value from recurring amount, cadence, start and notice; distinguish invoices issued and due, deposit, remaining balance and payment status. Track the next action and date separately. An accepted proposal or won deal does not prove an invoice was issued or paid.

## 3. Decide what to do with each one (Judge)

The chase sequence after discovery, unless the profile says otherwise:

1. Send the information agreed in discovery.
2. No reply after 2 working days: a chaser.
3. A call, the next working day after the chaser gets no reply. The timing is a default, not a deadline.
4. No reply 3 working days later: a second chaser.
5. A call, the same way.
6. A final email that closes the loop politely and leaves the door open.

Let the deal go after 3 chasers with no response, 4 at most. Chaser emails count, and so do calls where a voicemail was left. A call with no voicemail doesn't count. The final email closes the sequence and isn't a chaser. The profile can add other channels the user uses. Every chaser carries something useful (a relevant fact, an answer, a next step), never just "checking in".

| Situation | Action |
|---|---|
| Silent past the current step of the sequence, under the profile's limit | Draft the next chaser in the user's voice, or put the call on the user's list |
| Silent at the limit | Draft the final email, then propose closing it as `lost` with reason `no-response`, and suppress for 90 days |
| Waiting on the business | Put it at the top of the user's list for this week |
| No clear owner on the buyer's side | Make ownership a term the proposal settles; it doesn't stop the deal |
| Next step agreed in a call but not recorded | Confirm the action and date with the user; propose recording them |
| Optional work put off, not refused | Keep it open in the mapped delayed or deferred stage if available. Use the agreed revisit date for a separate dated action; propose correcting a stale expected close date separately |

Use lost only for genuinely refused work or a closure the user approves under the chase policy. Every open item needs one next action and one date. If an agreed revisit date or a required expected close date is missing, ask for a real, approved date the store accepts before writing the affected change. Don't write literal placeholders or make up dates.

## 4. Check capacity (Fetch, then Judge)

Add up delivery days:

- **Committed:** won work not yet delivered, by month. A proposal that hasn't been accepted is not a booking.
- **Likely:** proposals sent, weighted by the user's own view of each (ask; don't invent probabilities).
- **Available:** the profile's client days a week, by month.

If committed plus likely exceeds available in any month, say which month and by how much, and suggest a later start or a phase for the next proposal. If there's a large gap, say that too: it's a reason to prospect.

## 5. Report (Judge)

A short, data-forward review:

1. A table of open items: organisation, stage, value, next step, next date, flag.
2. Chasers drafted, waiting for approval.
3. Items proposed for closing, with reasons.
4. Capacity by month: committed, likely, available.
5. Outcomes since the last review: won and lost, with reasons.

Measure what tells the business something: where work came from, the problem in the buyer's words, why deals were won or lost, delivery days against estimates. Not follower counts or message volume.

For a record update, show the proposed before and after for each change, what would be created, and what stays unchanged, including unmatched deals. Name any blockers or store limits before asking for approval.

## 6. Approve and record (Approve, then Record)

Approval to update records does not authorise sending or closing. The user approves each chaser and each closure separately. A draft is not a sent message.

Put each fact in one place and link to it rather than copying it between deal descriptions, notes and activities. Check the live store or connector's capabilities and schema against the profile before declaring a field or feature absent. If there is no mapped place for invoices, recurring terms, organisation notes or next steps, use an existing mapped note or activity linked to the relevant record. If organisation notes aren't supported, use a linked contact or deal. State the limitation; if there is no suitable mapped location, flag the blocker. Never invent fields or tools, or quietly drop the fact.

After approval:

- Record a sent email once as a completed activity (or completed task if that's the mapped equivalent), on the actual sent date, with `approved_by` as required by the records contract. Keep any follow-up as a separate open dated action. Check for an existing activity or action before creating one.
- Update mapped stages, next steps and dates. Next steps live only in open dated actions; an opportunity's description holds background (who, how they came in, what was sent), never a dated next step that will go stale.
- Add a line to `outcomes.md` or its mapped equivalent for each win or loss, with the reason.
- Update `suppression.md` or its mapped equivalent for closed items (90 days) and new clients (permanent).
- When a deal is won and the client is happy, note to ask for a referral and case-study permission at the right moment.

## 7. Check before finishing

- Read back each changed record and verify the fields that apply: links, stage, amount, category, dates and whether actions are completed or open. Report only confirmed changes; name anything you couldn't verify.
- Every open item has one next action and date, or a stated blocker.
- Every closed item has a reason in the mapped outcomes record.
- Capacity was compared and any overload named.
- Nothing was sent or closed without the user's yes.

## Output

- The weekly review for the user: open items, chasers drafted, items proposed for closing, capacity by month, and outcomes since the last review.
- After approval, the mapped records updated: activities, stages, next steps and dates, outcomes and suppression.

## What it replaces

Going through every open deal, working out what to chase or close, drafting the chasers and checking whether the work would fit the diary. Time saved: not yet measured.

## When it goes wrong

| Problem | What to do |
|---|---|
| Deals are kept in more than one place | Use the profile's store. Propose bringing in missing facts rather than keeping another list |
| Stages or categories aren't mapped | Ask the user to confirm the mapping before using them |
| No view on how likely a proposal is | Ask the user. Never invent a probability |

## Never

- send a chaser or close a deal without the user's yes
- invent a probability, value, date or reason
- delete a record
- keep a parallel pipeline outside the mapped store

## About this skill

Made by Pedro Borrero at borre.ro. Part of BusinessBits, in the BoringBits repository, for one or two person UK businesses. Draft. Free to use under MIT, with credit. Provided as is, with no support.
