---
name: key-documents
description: Put together the Key Documents list in a lawyer's OnTrial Notebook or Hearing Notebook, the documents the judge may ask for, each with an Open button. Use when the user asks for key documents in their OnTrial notebook, wants a document added to that list, or says they put files in its Key Documents folder. Uses the OnTrial Connector.
---

# Key Documents in an OnTrial notebook

## First, the connector

This skill is only for an OnTrial notebook. If the user does not have one, it does not apply: help them with what they asked without it, and do not suggest buying anything.

The work is done with the OnTrial Connector's tools. Start with `list_notebooks`. If the user named a folder, pass it, and stay inside that folder: the connector may also reach the files of other clients. If you do not see the tool, search your available tools for the OnTrial Connector before you decide it is missing.

If it is missing, tell the user in two or three sentences that this needs the OnTrial Connector, installed and turned on in the Claude app on their computer (Settings, Extensions); that the link to it is in their OnTrial delivery email; and that support@onsidesoftware.com can send it again. Do not change the PDF with another tool: that can break the notebook's buttons and scripts. You may still propose a list in the chat from documents the user attaches.

If it finds no notebook, ask the user to add the folder that holds their OnTrial notebook and case files, under Notebook folders in the connector's settings.

## Propose, then add

The lawyer decides what goes on the list, because it is opened in court.

Call `notebook_info` first. If the copy cannot be filled (the Standard edition), say so now, and offer to propose the list for the lawyer to type in.

1. If the lawyer named the documents, use those and go to step 4. Otherwise look through the case file with `list_case_files` and `read_case_file` (pleadings, filed court copies, exhibits, communications, client documents, research) for the documents the judge may ask for. Recommend a dozen or fewer; others can be offered as optional. The list takes PDFs: for a Word file, ask for a PDF of it.
2. Never offer privileged papers or work product for selection: client memos, attorney notes, research memos, internal analyses, drafts. If the name and the file do not make clear whether a document is privileged, treat it as privileged. Show these only as left off.
3. Show the proposal in the checklist (next section), and ask in the chat whether they will use an iPad in court, because a file name does not open there; a web link or a page in the notebook does. Then wait. Add nothing until the lawyer sends their selections or approves the list in words.
4. Ask the lawyer to close the notebook in Acrobat or PDF Viewer, unless they have told you it is closed, then add the approved documents with `add_key_documents`. It puts a copy of each PDF in one Key Documents folder beside the notebook. The originals stay where they are.
5. If the lawyer names a document that is marked privileged, the connector holds it, even if you already warned them. The others still go on. Tell the lawyer what the held one is marked and ask whether to add it anyway. Add it only after they say yes to that question.
6. Tell the lawyer what was added, where the folder is, and any warning, such as a scan that cannot be searched.
7. Invite the lawyer to put any other PDFs they want in the folder. When they say they have, call `add_key_documents` with no documents to see what is new, and confirm the names before you add them.

## The checklist

`picker.html`, in this skill's folder, is the checklist: the lawyer unchecks what they do not want, adds what they do, and sends back one selection. Use it every time you propose a list. Read the file and change only the JSON in its `kd-data` block; leave the styles and the script as they are.

- `matter`: the case name.
- `limit`: how many rows of the notebook's list are still empty. Read the `key_documents` section to count them; an empty list holds 20. Do not offer a document that is already on the list.
- `sections`: one for each folder, with the folder's name and its path.
- `docs`: `name` is what the lawyer would say in court, different for every row, because only the names come back. Keep track of which file each name stands for. `on` is true for the ones you recommend and false for the optional ones. Give a `note` only when it helps the lawyer decide, such as why the judge may ask for it.
- `leftOff`: what you left off as privileged or work product, with a short reason. Say "not clear, so treated as privileged" where that is why.
- Write `\u003c` for any `<` in the JSON. Use no em dashes or en dashes in the text you write.

How to show it:

- If you have a tool that shows HTML in the chat (such as `show_widget`), give it the whole file with your JSON in it.
- If not, and you can save files on the lawyer's computer, save it as `Key Documents checklist.html`, with `<!DOCTYPE html><meta charset="utf-8">` in front, where the lawyer keeps the notebook, and open it for them or tell them where it is. Its button then gives them text to copy into the chat. Delete the file when the list is done.
- If neither works, or the lawyer prefers, write the same list in the chat, grouped by folder, with what you left off at the end, and ask which to keep.

After you show it, point out in one or two sentences any document you left off only because it was not clear, so the lawyer can correct you.

The answer comes back as a message that starts "Key Documents selections." Add what is under Include, in that order, and nothing under Leave out. A name you did not propose is one the lawyer typed: find its file in the case folder, and if there is no match or more than one, ask. If there are more than the notebook holds, ask which to drop before you add any.

If the notebook has no Key Documents page, it was made from an older master. Say so, and that support@onsidesoftware.com can send the current one.
