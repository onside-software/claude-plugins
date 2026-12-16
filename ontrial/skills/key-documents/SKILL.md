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

1. If the lawyer named the documents, use those. Otherwise look through the case file with `list_case_files` and `read_case_file`, and propose a dozen or fewer: the name the lawyer would say in court, where the file is, and why the judge may ask for it. The list takes PDFs: for a Word file, ask for a PDF of it. Ask whether they will use an iPad in court, because a file name does not open there; a web link or a page in the notebook does. Then wait. Add nothing until the lawyer approves or changes the list.
2. Never propose privileged papers or work product. If you left something off for that reason, say so.
3. Ask the lawyer to close the notebook in Acrobat or PDF Viewer, unless they have told you it is closed, then add the approved documents with `add_key_documents`. It puts a copy of each PDF in one Key Documents folder beside the notebook. The originals stay where they are.
4. If the lawyer names a document that is marked privileged, the connector holds it, even if you already warned them. The others still go on. Tell the lawyer what the held one is marked and ask whether to add it anyway. Add it only after they say yes to that question.
5. Tell the lawyer what was added, where the folder is, and any warning, such as a scan that cannot be searched.
6. Invite the lawyer to put any other PDFs they want in the folder. When they say they have, call `add_key_documents` with no documents to see what is new, and confirm the names before you add them.

If the notebook has no Key Documents page, it was made from an older master. Say so, and that support@onsidesoftware.com can send the current one.
