# OnTrac for Claude

OnTrac is a Litigation Case Manager (LCM) app that organizes and maps your case. This plugin lets Claude fill a case in OnTrac from your own documents, one tab at a time, with you deciding what goes in.

No AI from outside your computer is needed to use OnTrac. This plugin is for lawyers who also work in Claude.

## How it works

For every tab, such as the chronology, the discovery requests or the witnesses:

1. Claude reads your documents, works out what it would enter, checks each entry against its source and corrects its own mistakes.
2. You get one list, each item with a box and its source. The verified ones are already ticked. When two documents disagree, the item says so and you choose right there: one version, the other, or both, shown as disputed.
3. You change what you want and say go. What you ticked is entered, as approved. Nothing is entered before that.

OnTrac looks for each quoted source in your document and refuses an entry it cannot find there.

Claude takes legal authority only from your documents or a legal research connector you have turned on, never from memory.

## What you need

- The OnTrac app, with a current subscription, on your Mac or Windows computer, from OnSide Software, Inc.: https://www.onsidesoftware.com/ontrac/
- OnTrac's own tools for Claude (the OnTrac connector), already in use on the same computer. They are separate software from OnSide Software, Inc. for OnTrac subscribers. This plugin does not include them, add them or set them up.
- To copy a case into an OnTrial notebook: a Professional trial notebook, with its own tools for Claude already in use.

The plugin is written instructions for Claude. It contains no program, and it enters nothing without OnTrac's tools.

## What it adds to Claude

- **Fill a case:** case setup, chronology, claims, motions, discovery requests and responses, disclosures, witnesses, depositions, disputes, rulings and deadlines.
- **Case status:** what to check, what is coming up and what discovery is still owed.
- **Check entries again:** after a document is amended, replaced or moved.
- **Send to the notebook:** copy a case into its OnTrial notebook, one section at a time, from lists you approve.
- **Matter drafts:** save Claude's drafts in the matter's own Sandbox folder, find stray drafts in Downloads, and organize a matter's folders from a plan you approve.

## Try these

- "Read the complaint in Acme v. Doe and build the chronology."
- "Log the interrogatories they served in Acme v. Doe."
- "Where does Acme v. Doe stand?"
- "They amended the complaint. Are the entries still right?"

## Install

In Claude's app or at claude.ai: **Customize**, **Plugins**, **Discover**, then **OnTrac**, from OnSide Software, and **Add**. You can add it in either place, but it fills a case only in the Claude app on the computer that has OnTrac. Start a new chat there after you add it.

## If something does not work

- **Claude says OnTrac's tools are missing:** this plugin cannot fill a case in that conversation. It works in the Claude app on the computer that has OnTrac, not in a web browser. Write to support@onsidesoftware.com with any question about your OnTrac.
- **Claude says the matter is open for changes:** quit OnTrac, let Claude write, then open OnTrac again.
- **Claude says there is no case yet:** start the case in OnTrac's OnTrialtracker tab first.
- **You want an entry gone:** delete its row in OnTrac. Claude cannot delete rows.

## Privacy

This plugin runs nothing and makes no connection of its own. OnTrac's own tools read and write your OnTrac cases and your matters' folders on your computer, and make no network connections.

If you have turned on a legal research connector in Claude, Claude uses it to check an authority before it is entered: it sends that service the citation, the point it is cited for and words quoted from the authority. With no such connector, nothing is sent and no authority is checked that way.

The plugin sends nothing to OnSide Software. What Claude reads from your cases and documents becomes part of your conversation with Claude, which Anthropic handles under your own agreement with Anthropic. Decide whether using an AI assistant with client information fits your duties of confidentiality. OnSide Software's Privacy Notice: https://www.onsidesoftware.com/privacy/

Check every entry before you rely on it. OnTrac is an organizing tool, not legal advice.

## Support

support@onsidesoftware.com or (602) 641-9494. Terms of Service: https://www.onsidesoftware.com/terms/
