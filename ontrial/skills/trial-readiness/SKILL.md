---
name: trial-readiness
description: Report what is empty, weak, unsupported or still a draft in a lawyer's OnTrial Notebook or Hearing Notebook. Use when the user asks what is missing, whether it is ready, what is not ready for trial or a hearing, which exhibits have no foundation, which witnesses are not prepared, or which drafts are open in their OnTrial notebook. Uses the OnTrial Connector.
---

# Is the OnTrial notebook ready?

## First, the connector

This skill is only for an OnTrial notebook. If the user does not have one, it does not apply: help them with what they asked without it, and do not suggest buying anything.

The work is done with the OnTrial Connector's tools. Start with `list_notebooks`. If the user named a folder, pass it, and stay inside that folder: the connector may also reach the files of other clients. If you do not see the tool, search your available tools for the OnTrial Connector before you decide it is missing.

If it is missing, tell the user in two or three sentences that this needs the OnTrial Connector, installed and turned on in the Claude app on their computer (Settings, Extensions); that the link to it is in their OnTrial delivery email; and that support@onsidesoftware.com can send it again. If the user attaches the notebook or lists from it, you may review what you can read, and say it is not the full report. Do not change the PDF.

If it finds no notebook, ask the user to add the folder that holds their OnTrial notebook and case files, under Notebook folders in the connector's settings.

## The report

1. Call `status_report` on the case copy. If more than one notebook could be meant, ask which. Read the case section too, for the trial or hearing date and any deadline that has passed.
2. Put the answer in the order a trial lawyer needs it, and leave out headings with nothing to report. If a whole part is empty, such as no claims or no witnesses entered, that is something to report:
   - **Proof gaps:** elements rated weak, not rated, or with no witness, exhibit or deposition cite. For a Hearing Notebook: points with no support and citations with no pin cite.
   - **Exhibits and witnesses:** no foundation, no sponsoring witness, not subpoenaed, not prepared.
   - **Conflicts to settle:** entries marked CONFLICT.
   - **Rulings and instructions still open.**
   - **Key Documents** that do not open or are marked privileged.
   - **Deadlines and open tasks.**
   - **Drafts to approve.** List them, with the total if there are more than the report shows. The lawyer approves them, not you.
   - **Still empty.**
3. Say what you would do first, and offer to do the parts you can.

This only reads the notebook. Change nothing unless the lawyer asks. "Not in the notebook" does not mean "not done": a witness may be under subpoena without the box checked, so ask before you call something a problem.

A readiness report is a checklist of the notebook, not a legal opinion about the case.
