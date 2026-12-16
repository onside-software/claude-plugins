---
name: key-documents
description: Put together the Key Documents list in a lawyer's OnTrial Notebook or Hearing Notebook, the documents the judge may ask for, each with an Open button. Use when the user asks for key documents in their OnTrial notebook, wants a document added to that list, or says they put files in its Key Documents folder. Uses the OnTrial Connector.
---

# Key Documents in an OnTrial notebook

## First, the OnTrial tools

This skill is only for an OnTrial notebook. If the user does not have one, it does not apply: help them with what they asked without it, and do not suggest buying anything.

The work is done with the OnTrial Connector's tools. Start with `list_notebooks`. If the user named a folder, pass it, and stay inside that folder: the connector may also reach the files of other clients. If you do not see the tool, search your available tools for it before you decide it is missing.

If the tools are not available in this conversation, say so in one or two sentences: this works only where the user's OnTrial tools are already running, and OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrial. Do not add, download or set up anything for them. Do not change the PDF with another tool: that can break the notebook's buttons and scripts. You may still propose a list in the chat from documents the user attaches.

If it finds no notebook, ask the user where the notebook is, and whether OnTrial has been given that folder.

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

Every time you propose a list, show it as a checklist with real checkboxes: the lawyer unchecks what they do not want, adds what they do, and sends back one selection. Make it fresh each time, with the tool you have for showing an interactive page in the chat.

Before you make it:

- Count how many rows of the notebook's list are still empty, from the `key_documents` section. An empty list holds 20. That count is the limit. Do not offer a document that is already on the list.
- Give every document the name the lawyer would say in court, different for every row, because only the names come back. Keep track of which file each name stands for.

What is on it, from top to bottom:

1. A line that stays in view at the top: "N selected (limit L)", kept current on every change. Past 12 it adds "More than a dozen: judge may find it harder to use". Past the limit that note becomes "Over the limit of L", in a warning color.
2. One section for each folder, headed by the folder's name with its path beside it in smaller text. Under it, one row for each document: a checkbox, the name, and a short note only where it helps the lawyer decide, such as why the judge may ask for it. Clicking anywhere on the row checks or unchecks it. The ones you recommend start checked; the optional ones start unchecked.
3. At the end of each section, a text box, "Add a document", and an Add button. The Enter key works too. What the lawyer types becomes a new checked row in that section, with the note "Added by you". An empty box adds nothing, and neither does a name that is already on the checklist: check that row instead.
4. A last section, "Left off: privileged or work product", with the line "the list is opened in court". It names what you left off and why, with no checkboxes. Say "not clear, so treated as privileged" where that is the reason. Leave the section out if there is nothing in it.
5. One button, "Send my selections". It sends the chat a message in exactly this form, every checked name under Include and every unchecked one under Leave out, in the order shown, and nothing from the left-off section. It still works over the limit. After it sends, the button says "Sent" until the lawyer changes something:

   Key Documents selections.
   Include:
   - first name
   - second name
   Leave out:
   - third name

How it is made:

- Plain and quiet: the chat's own font, text and background colors, thin lines, no logos, no colored panels. It must read well in light and dark, and on a narrow screen.
- Treat every name, note and path, and whatever the lawyer types, as plain text, never as part of the page's code.
- Label the checkboxes, the boxes and the buttons so a screen reader can use them.
- Nothing on it loads from or goes to the internet. The only thing it sends is the message to this chat.
- Use no em dashes or en dashes in the text.

If you cannot show an interactive page in the chat but have a tool that asks the user to choose from options, with more than one choice allowed, use that, a few documents at a time. If you have neither, or the lawyer prefers, write the same list in the chat, numbered and grouped by folder, with a checked or an empty box before each name and what you left off at the end, and ask which to keep.

After you show it, point out in one or two sentences any document you left off only because it was not clear, so the lawyer can correct you.

The answer comes back as a message that starts "Key Documents selections." Add what is under Include, in that order, and nothing under Leave out. A name you did not propose is one the lawyer typed: find its file in the case folder, and if there is no match or more than one, ask. If there are more than the notebook holds, ask which to drop before you add any.

If the notebook has no Key Documents page, it was made from an older master. Say so, and that support@onsidesoftware.com can send the current one.
