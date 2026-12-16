---
name: recheck-entries
description: Check the entries in an OnTrac case that are still marked DRAFT again, against the documents as they are now. Use when documents in the matter were added, replaced, amended or moved after Claude filled the case in OnTrac, or when the user asks to check Claude's OnTrac entries again ("the complaint was amended, are the entries still right?"). Changes a value only when the user picks a correction, and approves nothing. Only for OnTrac users. Uses the OnTrac connector's tools.
---

# Check the open entries again

If the OnTrac connector's tools are missing or will not start, say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Stop.

1. **The matter.** `find_matter`; if more than one fits, show them as choices. Entries the lawyer ticked on a list are approved and are not drafts: when no draft is open, go straight to step 5.
2. **Which entries.** `tracker_check` lists the drafts still open. Offer every open draft, or one tab. Then `tracker_reaudit` with `all: true` or the `tab`. If OnTrac's window has the matter open for changes, ask the lawyer to quit OnTrac and try again.
3. **Read them again.** For the rows under `to_read_again`, start the `entry-verifier` agent with only the matter, the tab and those IDs. If the answer has `changed_meanwhile`, run `tracker_reaudit` once more for those rows. A row that rests on the lawyer's own word (`from_lawyer`) has no document to read: leave it out of this step.
4. **Report.** When drafts are open, show `tracker_report`'s `checklist` exactly as OnTrac compiled it: every draft with a box, and beside it only what is left to verify. Add no list of the conflicts. Show the full `report`, exactly as compiled, only when the lawyer asks.
5. **What is approved.** Approved entries are not in OnTrac's check. With `tracker_report` (`all: true`), find approved rows whose source is the document that changed, and read Case Setup's Case Summary, against the documents as they are now. The report says of an approved entry that its words were found when it was entered, not that they are there today, so read the document.
6. **One list.** If entries, or only their conflict notes, no longer match, show them as one numbered list with boxes, the way section 4 of the `fill-case` skill shows one: the entry as it should read now, its new source, and a note with how it reads today. Have the `entry-verifier` agent read the corrected wording first, and test it with `check_only: true`. Enter what the lawyer ticks with `tracker_set` and `approved: true`. A corrected row that still says "a source no longer found" rests on another quote that nothing has replaced: find those words in the documents as they are now and quote them, or tell the lawyer what is missing. An entry that should go is deleted in OnTrac's window: name it. If nothing changed, say so in one line.
7. If the new paper is itself an event the case does not have (an amended pleading, a supplemental response), offer to add it to the Chronology.

Never change a row to make it pass, and never approve what the lawyer did not tick.
