# OnTrial for Claude

OnTrial is a digital trial notebook: one fillable PDF that you keep on your own computer or iPad. This plugin shows Claude how to work in your OnTrial Notebook and Hearing Notebook with you. Claude reads your case file, fills in your case copy one section at a time with the source of each entry, and stops after each section so you can review it.

No AI is needed to use OnTrial. This plugin is for lawyers who also work in Claude.

## What you need

- A licensed OnTrial Notebook or Hearing Notebook, from OnSide Software, Inc.: https://www.onsidesoftware.com/ontrial/
- The OnTrial Connector, installed in the Claude app on your Mac or Windows computer. It is free for licensees, and the link is in your OnTrial delivery email. If you cannot find the email, write to support@onsidesoftware.com. Claude works on the notebook on your computer, not on the iPad.

The plugin is instructions for Claude, plus one page: the checklist Claude shows you for your Key Documents. It installs no program, the page sends nothing to OnSide Software or anyone else, and the plugin does nothing without the connector. Filling in a notebook needs the Professional edition or the Hearing Notebook; with the Standard edition, Claude can read your notebook, find entries, export lists and report what is missing.

## What it adds to Claude

- **Build the notebook:** fill in a case copy from the case file, section by section.
- **Key Documents:** show you a checklist of the documents the judge may ask for, let you check, uncheck and add to it, and put the ones you send back on the notebook's list with their own copies in one folder.
- **Trial readiness:** report what is empty, weak or still a draft.

## Try these

- "Build out my Acme v. Doe trial notebook from the case file."
- "Put together the Key Documents for my Acme v. Doe notebook."
- "What is still not ready for trial in Acme v. Doe?"
- "Get my Hearing Notebook ready for the motion to dismiss in Acme v. Doe."

## You stay in charge

Claude marks the text it writes from its own judgment DRAFT until you approve it, and tells you about the choices it made in boxes that cannot hold the mark. It takes legal authority only from your documents or a legal research connector you have turned on, never from memory. It puts a document on the Key Documents list only if you named it or approved it, and asks again if the document is marked privileged. Check every entry before you rely on it: OnTrial is a reference and organizing tool, not legal advice.

## Install

- In Claude Code, or the Code tab of the Claude app, type: `/plugin install ontrial --marketplace onside-software/claude-plugins` (Claude Code 2.1.275 or later).
- Once OnTrial is listed in Claude's directory, in Claude's app or at claude.ai: **Customize**, **Plugins**, **Discover**, then **OnTrial** and **Add**.

## If something does not work

- **Claude says it cannot find the OnTrial Connector:** open the Claude app's Settings, Extensions, and see that the OnTrial Connector is installed and turned on. Then start a new chat.
- **Claude cannot find your notebook:** in the connector's settings, under **Notebook folders**, choose the folder that holds your notebook and your case files.
- **An entry does not show:** close the notebook in Acrobat or PDF Viewer without saving, and open it again.

## Privacy

This plugin collects nothing and sends nothing to OnSide Software. What Claude reads from your notebook and case file becomes part of your conversation with Claude, which Anthropic handles under your own agreement with Anthropic. Decide whether using an AI assistant with client information fits your duties of confidentiality. OnSide Software's Privacy Notice: https://www.onsidesoftware.com/privacy/

## Support

support@onsidesoftware.com or (602) 641-9494. Terms of Service: https://www.onsidesoftware.com/terms/
