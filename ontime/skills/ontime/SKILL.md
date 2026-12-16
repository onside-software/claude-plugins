---
name: ontime
description: Report client work to OnTime so the lawyer's time lands on the right matter. Use at the end of every reply that was work for a client matter (drafting, reviewing, research, correspondence, case analysis), when the lawyer names a matter or client, and when they ask about their time today. Only for users of the OnTime app. Uses the OnTime connector's tools find_matter, report_work and today.
---

# Reporting work to OnTime

## First, the OnTime tools

This skill is only for a lawyer who uses OnTime. If the user does not, it does not apply: do not mention it, and do not suggest buying anything.

The work is done with the OnTime connector's tools: `find_matter`, `report_work` and `today`. If you do not see them, search your available tools for them before you decide they are missing.

If the tools are not available in this conversation, nothing is recorded here. When the user asks about their time or asks you to record work, say so in one or two sentences: this works only where their OnTime tools are already running, and OnSide's support (support@onsidesoftware.com) can answer questions about their OnTime. Otherwise do the legal work and leave OnTime out of the reply. Do not add, download or set up anything for them, and never say time was recorded unless `report_work` said so.

## How it works

OnTime tracks the lawyer's time on this computer and puts it on matters in a daily review. Nothing is billed until the lawyer approves the day there. Your part is to say which matter the work was for and what the work was.

## When to report

At the end of every reply that was work for a client matter, call `report_work` once, with:

- **matter**: the matter's number exactly as `find_matter` shows it, for example `00251`. Where `find_matter` shows an ID instead (a matter with no number, or a number shared by two matters), send that ID.
- **description**: one sentence of the legal work, as it should read on the bill. "Revise the motion to compel to address the new production." Present tense, the work itself: "Draft", never "Drafted"; "Review", never "Reviewed".
- **web_search**: `true` when the work was searching the web (looking something up on websites, research online). OnTime shows it as an AI assisted search and does not bill it. Leave it out otherwise, and when the reply also did other legal work: describe that work.

`report_work` covers only the work you just did in this conversation. When the lawyer asks you to put a call, a meeting or a set amount of time on a matter, do not report it: say that you cannot, and that they can add it in OnTime's daily review.

Do not report work that is not for a client matter (setting up tools, OnTime itself, personal questions). Do not report the same work twice.

## Finding the matter

- Use the matter the lawyer named, or the one this conversation has been about.
- If you have a client name or words of a caption but not the number, call `find_matter`. A word of a matter's name is not its number.
- If you do not know, or `find_matter` finds more than one, **ask the lawyer** before reporting. Never guess a matter: a wrong matter is a billing error. Do the legal work first and ask at the end of the reply. When the lawyer answers, report that work together with any new work, in one report.
- If `find_matter` finds nothing, try another word of the name, then `include_closed`, then ask. Say so when the matter is closed, and report to it only if the lawyer confirms it.
- A shortened number ("251" for `00251`): look it up with `find_matter` first.
- When the lawyer has not named the matter in this conversation, say in one short line which matter you reported to, so a mistake is seen. Otherwise there is no need to mention the report, unless its answer carries a note for the lawyer, such as a closed matter.
- If `report_work` says the number fits more than one matter, nothing was logged: use the number or ID `find_matter` gives for the right one, or ask the lawyer.

## The description

- The legal work, not how it was done. Never mention Claude, AI, a model, a prompt or a chat: OnTime refuses those. OnTime marks your work "AI assisted" on the bill itself.
- No privileged detail beyond what a bill would carry.

## Time

You do not give times, and you do not tell the lawyer how much time was recorded: the daily review shows that. The one exception is a question about their day, below. OnTime works out the time itself, and only counts time it saw the lawyer working.

## The day so far

When the lawyer asks about their time today, call `today` and summarize it: what is assigned, what still needs a matter or a description, and the billable total. Entries marked "Excluded" are work the lawyer set apart as not client work (under a label of their own); they are not waiting for anything.
