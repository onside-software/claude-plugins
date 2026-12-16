---
name: matter-drafts
description: Save drafts for a client matter in that matter's own Sandbox folder through OnTrac, with an OnTrac label. Use when an OnTrac user asks Claude to draft, revise or save a document for a client matter, needs a matter's caption, court, case number, judge or parties from OnTrac, wants stray drafts moved out of Downloads, or wants a matter's folders organized with Filetracker. Only for OnTrac users. Uses the OnTrac connector's tools.
---

# Drafts go in the matter's Sandbox

OnTrac keeps each matter's working drafts in one folder, the Sandbox. A draft left as a download ends up away from the matter, so save it through OnTrac instead.

If the OnTrac connector's tools are missing or will not start, say that the draft is not in the Sandbox and why, give the user the file the usual way, and say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Do not pick another folder in the matter.

Call `ontrac_settings` at the start, and again before a PDF or a Filetracker job. Follow the settings as they are now.

## Save a draft

1. **The matter.** `find_matter`. `plain_match` true: use it; otherwise show the matters as choices. If OnTrac does not list the matter, say so; the user saves the draft by hand.
2. **The facts.** `matter_facts` gives the court, case number, judge and parties. Use them instead of guessing. If one is missing, say which. OnTrac may not have opposing counsel's name and address or the user's signature block: leave a marked blank and say so. The Case Summary is a summary, not a source: take a fact for a draft from its entry or its document.
3. **Save.** `save_draft` gives the path. Write the file there yourself, then `confirm_draft`. If you cannot write to the matter's folder, ask the user to give you access to it. To start from the matter's own caption or a firm template, use `start_draft` instead and fill in the file it makes. A file already there is never replaced; say so when the new one got a number.
4. **Label.** For a Word or Excel draft, ask which label: **Draft** (suggested), **Final**, **Executed** or **No label**. Suggest Final only if the user called it final, filed or sent. Then `label_draft` with their pick. A label changes the file and its name: keep the new path and the new `sha256` that `label_draft` returns for revisions (if it returns none, call `confirm_draft` on the new path).
5. **Report the path** that `confirm_draft` or `label_draft` returned. Do not say a draft was saved without it.

**A PDF of it:** `save_pdf_of` says where it goes and its name. If it gives choices, show them. Write the PDF there and report the path.

**Revisions.** Before writing over a draft you saved, call `before_revising` with the `sha256` you were given. Write only when it says `may_write`. Change the words inside the labeled file: OnTrac keeps its label and ID in it, and a fresh file written over it would lose them. Then `confirm_draft` again, and do not ask for the label a second time. If the user has edited the file or has it open, make the changes in Word or save a new draft, and say which.

Never save a matter's draft in a filing folder (Pleadings, Discovery and the like) or make a second Sandbox. Filing is the user's, with Filetracker.

## Stray drafts in Downloads

Only when asked. `stray_drafts` lists the Word and Excel files. Show them as a numbered list, each with the matter it seems to belong to. The user approves the list, takes some out or changes a matter. Then `move_to_sandbox`, one call per matter. Report what moved and where.

## Organize a matter's folders

Only when asked.

1. `tidy_matters` lists the matters with something to tidy. The user picks one.
2. `organize_plan` moves nothing. Show its warnings first, then the plan as a list: each move with where it goes and why; each file it could not place, with the folders to choose from; each kind of clean-up, not selected; and any other change it offers.
3. The user approves the list, takes moves out, places files or adds a clean-up. Then `organize_apply` with exactly that. Report how many files moved and how long Undo stays open.
4. `organize_undo` when the user asks, while Undo is open.
