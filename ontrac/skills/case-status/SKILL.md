---
name: case-status
description: Report where a case kept in OnTrac stands, from its OnTrialtracker and, when there is one, its OnTrial notebook. Use when the user asks where an OnTrac case stands, what is late or coming up, what discovery is outstanding, what to check, or which of Claude's entries still need approval. Reads only and changes nothing. Only for OnTrac users. Uses the OnTrac connector's tools.
---

# Where a case stands

This only reads. If the OnTrac connector's tools are missing or will not start, say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Stop.

1. **The matter.** `find_matter` with the client or party name. `plain_match` true: use it; otherwise show the matters as choices.
2. **`tracker_tabs`.** It gives the day the case is worked out for and how many rows each tab has. If the matter has no case in OnTrialtracker yet, say so and stop.
3. **`tracker_check`.** The To Check list, in OnTrac's own words, and `drafts`: the entries from Claude not yet approved. Add no checks of your own to that list. It also gives `row_notes`: what the rows' own Check columns say, each note with its rows.
4. **The tabs that answer the question,** with `tracker_read` (follow `next`):
   - **Coming up:** Deadlines from today on whose Status is Upcoming or empty, soonest first, for the next 30 days unless the user asked otherwise.
   - **Discovery still owed:** rows of RFPs, Interrogatories and RFAs whose Still Outstanding is Yes, by the party that owes them.
   - **Rulings:** every order whose Compliance Deadline has passed and whose Complied is empty or No.
   - **Case Setup,** for the heading.
5. **The notebook.** If the OnTrial Connector's tools are there, `list_notebooks`; when a case copy matches the matter, add its `status_report`. If there is no notebook or no OnTrial Connector, leave this out.

Answer in this order, and keep it short:

1. The case in one line: matter, court, case number, the day it was worked out for.
2. **To check:** the count, then the items by tab. With more than 15, the count by tab and the first 15. Then **Notes on rows,** from `row_notes`, in OnTrac's words, with the IDs. Never say there is nothing to check when there are notes.
3. **Orders to check:** each passed compliance date with nothing entered in Complied, what was ordered and of whom. Say "the date has passed and OnTrac shows no compliance entered", not that the party failed to comply.
4. **Coming up,** with dates. When the Deadlines tab is empty, say that none are entered, not that there are none.
5. **Discovery still owed,** if asked or in a general report.
6. **Waiting for approval,** only when there are any: how many of Claude's entries, by tab, and how many of them have a conflict. The notes are beside the entries in OnTrac's To Check; give them only when asked.
7. **The notebook,** if there is one.

Say where each item comes from (the tab and ID, or the notebook section). Apart from the orders to check, call something late or missing only when OnTrac's or the notebook's own words say so. Close with at most two next steps as choices.
