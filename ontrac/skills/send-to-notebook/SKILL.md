---
name: send-to-notebook
description: Copy a case from OnTrac's OnTrialtracker into its OnTrial trial notebook, one section at a time, with a list the lawyer approves before each section is filled. Use when the user asks Claude to fill or update an OnTrial notebook from OnTrac or from the tracker. To build a notebook straight from the case documents instead, use the OnTrial plugin. Only for users of both OnTrac and OnTrial. Uses the tools of both.
---

# From OnTrac to the OnTrial notebook

OnTrac is the source and the notebook is filled from it. Only read OnTrac here (`tracker_tabs`, `tracker_read`, `tracker_check`); change nothing in it. OnTrac's own **OnTrial** button (**Send to OnTrial**) does this job without Claude, and it also sends claims and proof charts, which this skill does not. If the lawyer wants those, point them to the button.

## First, the connectors

- OnTrac's tools missing: say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Stop.
- The OnTrial Connector's tools (`list_notebooks`, `read_section`, `fill`) missing: say that this works only where their OnTrial tools are already running, and that support@onsidesoftware.com can answer questions about their OnTrial notebook. Stop.

## 1. The case and the notebook

1. `find_matter`, then `tracker_tabs`. No case in OnTrialtracker yet: say so and stop.
2. `list_notebooks`. Show the case copies that match the matter as choices, with "None of these". Never fill a blank master. If there is no case copy, offer to make one with `start_case_copy`, with the matter's path as `case_folder`. For a copy the lawyer picks, call `set_up_case_folder`.
3. If the notebook cannot be filled (`can_write` false), say why in its words and stop. A Hearing Notebook takes only the case information.
4. Ask the lawyer to close the notebook in PDF Viewer, Acrobat and every other app. Wait for their answer.

## 2. One section at a time: list, decide, fill

Take the sections in this order: case information, chronology, witnesses, depositions, stipulations, exhibits, rulings. For each one:

1. Read the notebook's section with `read_section`, empty fields included, and OnTrac's tab with `tracker_read`.
2. **Show the list:** one numbered table of what would go in, each with its OnTrac ID. Leave out what the notebook already has, and say how many. Where the notebook holds something different, show both. Entries from Claude still marked `draft` in OnTrac are not sent: say how many are waiting for approval in To Check.
3. **Ask, as choices:** send them all / take some out / add something / skip this section. For stipulations, exhibits and rulings start with none selected, and let the lawyer pick: most productions are not one exhibit, and most rulings are not about trial evidence. Something the lawyer adds that is not in OnTrac goes in the notebook as their word; say that OnTrac does not have it.
4. Show the list again after a change. Fill only after the lawyer says yes: `fill` with `dry_run` first, then for real. If a text is too long for its box or there are more rows than the notebook holds, show which ones and let the lawyer choose.
5. Say what was filled, skipped and left empty. Then offer the next section.

What goes where (use the column names `read_section` gives):

| OnTrac | Notebook |
|---|---|
| Case Setup: matter, case number, court and county, judge, parties, opposing counsel | Case information. If the notebook does not say which side the client is on, ask: Plaintiff or Defendant |
| Chronology: date, event, source and pin cite, actor | Chronology. Importance and the Timeline box are the lawyer's |
| Witnesses: name, kind, side | Witness roster |
| Depositions: deponent, date | One deposition page each, in date order |
| RFAs answered "Adm" by the other side | Stipulations: the request, the date, "Admitted, Rule 36 response" |
| Productions: category, Bates range | Our exhibits or the other side's. The number, sponsor and foundation are the lawyer's |
| Rulings: summary, date | Motions. Who filed it and the result are the lawyer's |

## 3. Finish

After exhibits, run `link_exhibit_files` with `dry_run`, show which files it would match, and run it for real only on the lawyer's yes. Never pick a file for a row yourself.

Report what went into each section and where the backup is, and offer `status_report` for what the notebook still needs.

Never overwrite a filled field without asking, never add a row twice, and never guess a value OnTrac does not hold.
