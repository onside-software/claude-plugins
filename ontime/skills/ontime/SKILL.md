---
name: ontime
description: Report client work to OnTime so the lawyer's time lands on the right matter. Use at the end of every reply that was work for a client matter (drafting, reviewing, research, correspondence, case analysis), when the lawyer names a matter or client, and when they ask about their time today. Uses the OnTime connector's tools find_matter, report_work and today.
---

# Reporting work to OnTime

OnTime records the lawyer's time on this computer and puts it on matters in a daily review. Nothing is billed until the lawyer approves the day there. Your part is to say which matter the work was for and what the work was.

## When to report

At the end of every reply that was work for a client matter, call `report_work` once, with:

- **matter**: the matter's number exactly as `find_matter` shows it, for example `00251`. Where `find_matter` shows an ID instead (a matter with no number, or a number shared by two matters), send that ID.
- **description**: one sentence of the legal work, as it should read on the bill. "Revised the motion to compel to address the new production." Past tense, the work itself.

Do not report work that is not for a client matter (setting up tools, OnTime itself, personal questions). Do not report the same work twice in one reply.

## Finding the matter

- Use the matter the lawyer named, or the one this conversation has been about.
- If you have a client name or words of a caption but not the number, call `find_matter`. A word of a matter's name is not its number.
- If you do not know, or `find_matter` finds more than one, **ask the lawyer** before reporting. Never guess a matter: a wrong matter is a billing error.
- If `report_work` says the number fits more than one matter, nothing was logged: use the number or ID `find_matter` gives for the right one, or ask the lawyer.

## The description

- The legal work, not how it was done. Never mention Claude, AI, a model, a prompt or a chat: OnTime refuses those, because the sentence goes on the client's bill.
- No privileged detail beyond what a bill would carry.

## Time

You do not give times. OnTime times the work from the lawyer's prompt (the plugin notes when each prompt is sent) or from your last report, and only counts time it saw the lawyer working.

## The day so far

When the lawyer asks about their time today, call `today` and summarize it: what is assigned, what still needs a matter or a description, and the billable total.
