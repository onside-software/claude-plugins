---
name: fill-case
description: Fill a case in OnTrac's OnTrialtracker from the lawyer's own documents, one tab at a time. For each tab, work out and check the entries, show the lawyer one list with boxes, and enter what the lawyer ticked. Use when the user asks to build or fill a case in OnTrac, or its chronology, discovery log, witness list, claims, disclosures, depositions, disputes, rulings, deadlines or case setup, from a complaint, an answer, a motion, discovery, a disclosure statement, an order or other case documents. Only for cases kept in OnTrac. Only for OnTrac users. Uses the OnTrac connector's tools.
---

# Fill a case in OnTrialtracker

The order is always the same, for every tab: **read, check, one list, enter.** All the checking and correcting is done before the lawyer sees anything. Then there is one list with boxes. What the lawyer ticks goes into OnTrac as approved. There is no second list, no second approval and no report afterwards.

## First, the connector

This skill is only for a lawyer who uses OnTrac. If the user does not, it does not apply: do not mention it, and do not suggest buying anything.

The work is done with the OnTrac connector's tools, which are part of the user's own OnTrac on this computer. If you do not see `find_matter` and `tracker_add`, search your available tools for the OnTrac connector before you decide they are missing.

- **The tools are missing or will not start:** say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Stop. Do not keep the case any other way, and never write a case's record file yourself.
- **"has no OnTrialTracker case yet":** the lawyer starts the case in OnTrac's OnTrialtracker tab first.
- **"open for changes in OnTrac's window":** ask the lawyer to quit OnTrac, then make the same call again. Nothing was written.
- **"OnTrac's license needs attention":** say so and stop. Testing the entries (section 3) shows this before the lawyer is asked anything.

## 1. The matter, the documents and the tabs

1. `find_matter` with the client or party name. `plain_match` true: use it. Otherwise show the matters it returned as choices.
2. The documents: files the lawyer attached or pointed to in the matter's folder. If you cannot read that folder, ask the lawyer to give you access to it. Stay inside this matter's folder. If a scan has no readable text, say so; do not guess what it says.
3. If the lawyer did not say which tabs, offer the ones the documents feed, in this order:
   - a complaint, answer or counterclaim: **Case Setup**, **Chronology** (the filing itself is an event, and so are the facts it pleads), **Claims** (Pleaded In is the filing's event). OnTrac has no Type for a complaint or an answer: leave Type empty, and do not call an answer a Response
   - a motion, response or reply: a **Chronology** event for each filing (Type Motion, Response or Reply; Mode Filing), naming the motion, who filed it and what it asks for. A motion about discovery also goes on **Disputes**, linked to its Chronology event, with a row under it for each request it names
   - a letter, an email, or a certificate (its own paper, or a line in the motion) about conferring over discovery: a **Chronology** event, then **Meet and Confer** linked to it, with Status and, once there is a motion, its Dispute ID. Without those OnTrac cannot tell that counsel conferred before the motion. It also needs **Verification** on that conference, which is the firm's own check of the source: ask the lawyer whether they have checked it and enter their answer as their word, never your own. Until then OnTrac shows "verification needed". A letter that only proposes a call is a Chronology event, not a conference
   - a set of requests: **RFPs**, **Interrogatories** or **RFAs**
   - responses: **Responses**
   - a disclosure statement: **Disclosures** and **Witnesses**
   - a deposition notice or transcript: **Depositions** (the deponent must be on Witnesses first)
   - orders and minute entries: **Rulings**, **Deadlines**, and a Chronology event for each. An order that decides a motion also gives the result on **Disputes**, or the status on **Claims**

If the matter's folder plainly holds other documents these tabs need (the order that decided a motion, the responses to a set of requests), do not stop for them now: offer them at the end, after the entries are in (section 5).

Take one tab at a time, start to finish.

## 2. Read the tab

Call `tracker_tabs`, then for this tab `tracker_read` (follow `next` to the end) and `tracker_fields`. What is already there is not proposed again. Then read the documents for what this tab keeps.

## 3. Work out the entries and check them, before the lawyer sees them

Do all of this quietly. Do not show the lawyer drafts, corrections, conflicts or how you checked. At most say "I'm reading the documents and checking the entries."

1. **Work out the entries** for this tab, each with its fields, its document and page, and its quotes (section 5 says how to write them). A line that summarizes a paper covers everything of that kind in it (every paragraph an answer admits, not some of them).
2. **When two documents disagree,** look through the matter's other documents for one that bears on it: an admission, a response, a shipping or payment record, a letter, testimony. Say in the item's note what it shows, in a few words. You may rest an entry on it, named in the source. It is still one item on the list, and still the lawyer's decision.
3. **The second reader.** Start the `entry-verifier` agent with the matter, the tab, and the proposed entries: for each, a number, its fields and values, its document and page, and **conflict: yes** when you marked it as one. A conflict with two versions goes to it as two entries, worded as they would be entered if the lawyer chose both (section 5). Give it no quotes, no reasons and nothing of this conversation. It answers with a verdict for each and, when it confirms one, its own quotes. If you cannot start an agent here, go on without it: no entry is then verified, so say in one line above the list that you could not have the entries read a second time.
4. **Correct your own mistakes.** Where the second reader does not confirm an entry, read the page again. If the entry is wrong, correct it to what the document says and have a new `entry-verifier` read that one again. If the entry is right and the reader missed something, have it read once more. At most two rounds; then it goes on the list not ticked. Never change an entry only to make it pass.
5. **Test them in OnTrac.** `tracker_add` (Case Setup and changes to existing rows: `tracker_set`) with `check_only: true`, the entries with their `proof`, and for each entry the reader confirmed, the reader's quotes in `second_reader`. Nothing is written. A refusal names the entry: fix what is yours to fix (the wrong page, a quote not copied exactly) and test again. If the fix changes a date, a number or a fact, the second reader reads that entry again. Test a conflict as those two entries.
   - The answer's `boxes` says which entries are **verified**: their boxes start ticked. The others start not ticked, each with a short note of why.
   - `already_there`: leave that entry off the list.
   - A row that names another row of this same tab, or of a tab not filled yet, cannot be tested until that one is in. Take the tabs in the order of section 1, and put the rows others rest on in an earlier list.
   - An entry OnTrac will not take in any form is left off the list, with one line above the list saying what and why.

(An older OnTrac does not know `check_only` and would write the entries. If `tracker_add` does not list it, say that this needs the current version of their OnTrac, and stop.)

## 4. The one list

Show everything you propose for this tab as **one numbered list with a box for each entry**, in the order the tab keeps it.

Each item has:

- **The entry:** the tab's own main fields in one line (for a chronology: the date and the event; for a request: its number and a one-line summary; for a witness: the name and kind), then in brackets the other fields you would fill, each with its name ("Actor: Plaintiff"), when the document answers them. Do not say the date twice, keep a Detail to one short sentence, and leave Source Document and Pin Cite to the source line. For a conflict over a date, show no date in the entry and put the item where the earlier date falls.
- **Its source:** the document and its page, paragraph or Bates number.
- **A note,** only when there is something for the lawyer to decide, in one short line: **Conflict** (what the other document says, and where), **Denied** (by whom, and where), **Date uncertain**, **My judgment** (what you read into it), **Not confirmed** (why), or **Read this one** (a source OnTrac cannot read). No note on a verified entry.
- **Its box:** ticked when OnTrac called it verified and it has no note. Otherwise not ticked.

**A conflict is one item,** not one for each version, with three choices right under its note: the first version, the second version, or **Enter both, shown as disputed**. The entry itself says what happened without taking a side ("Brightwater delivered twelve water heaters"), and each choice names the version in a few words ("Use the answer's date, March 18, 2025"). An allegation the other side only denies, with no version of its own, needs no choices, even when it is admitted in part: word the entry so it says both ("Wren alleges that...; Brightwater denies it"), with **Denied** as its note and its box not ticked.

**How to show it.**

1. **With a tool that shows an interactive page in the chat** (`show_widget`, or one like it; search your tools for it, and read its own guide first when it has one): draw the list with real checkboxes, made fresh each time, as **The drawn list** below says. Then stop and wait for the answer.
2. **With no such tool:** write the list in your message as a real numbered list, one entry on each line, never as a paragraph and never inside a question. Start each line's text with ☑ or ☐, and put the source and the note on the lines under it. Then ask with the question tool: first "Enter the ticked ones?" with the choices **Enter the N ticked** and **Enter none of these**; then one question for each conflict, with its versions, **Both, shown as disputed** and **Leave it out**. Keep each question to one short sentence. Say that any other change can be typed. With no question tool, ask for a reply in words.

**The drawn list.** From top to bottom:

1. One row for each item: a checkbox, the item's number, the entry, then under it in smaller text its source, and under that its note, in a warning color, when it has one. Clicking the row checks or unchecks it, except on its choices. The boxes start ticked or empty as above.
2. Under the note of an item with choices, one round button for each choice, only one at a time. None is picked at the start. Picking one also ticks the item's box. Unticking the box clears the choice.
3. A text box, "Changes or additions (optional)".
4. One button that always says how many entries are ticked: "Enter 6 entries", "Enter 1 entry", or "Enter none of these". "Enter both" counts as two. With nothing ticked but something typed, it says "Send my changes only". If a ticked item has choices and none is picked, the button sends nothing and a line above it says "Choose a version for 4, or untick it." (for several: "for 4, 6, or untick them.")
5. The button sends the chat one message in exactly this form, with the choice in brackets, and the last two parts only when there is something in them:

   Chronology: enter 1; 2; 4 (Enter both, shown as disputed). Leave out 3, 5. Changes or additions: what the lawyer typed

   With nothing ticked: "Chronology: enter none. Leave out 1, 2, 3." Under the button a line then says "Your choices are in the message box. Send the message to enter them." It goes away when the lawyer changes something.

How it is made:

- Plain and quiet: the chat's own font and colors, a thin line between rows, no title, no logo, no colored panels. It must read well in light and dark, and on a narrow screen.
- Treat every entry, source, note and choice, and whatever the lawyer types, as plain text, never as part of the page's code.
- Label the checkboxes, the choices, the text box and the button so a screen reader can use them.
- Nothing on it loads from or goes to the internet. The only thing it sends is the message to this chat.

Above the list, at most two short sentences: what you could not find or read. Nothing about what you corrected, left out or checked. Show up to 40 entries in one list; with more, a second list after the first is entered. On **Claims**, say that OnTrac adds its own outline of elements, with their authorities, for each claim entered, and that the lawyer should check them.

**The answer.**

- Ticked: enter it. Not ticked: do not enter it, and do not propose it again in this chat unless asked.
- **A change or an addition the lawyer types:** make it, check it against the document yourself, test it (`check_only`), and enter it with the rest. It needs no second reader. Do not show the list again. Come back only when a document says otherwise, or when you cannot tell what the lawyer means, and then about that one item only, after the rest is entered (it stays out until the answer): what the document says, and the choices. If the lawyer keeps the change, enter it as the lawyer's word (`from_lawyer: true`) and ask nothing more. Something the lawyer adds that no document holds is entered as the lawyer's word (`from_lawyer: true`), with only the fields the lawyer's words answer. For "me" or "us", write "counsel", with the party's name when Case Setup says whom the lawyer represents. If a document should hold it, find it there and quote it.
- An answer that does not say what to do with a conflict leaves that conflict out: ask about that item only.

**Case Setup** has fields, not rows; its list works the same way, one item for each field. Ask the lawyer for what the documents cannot tell you, such as which side they represent ("We represent"), in the note of that item. The tier, the response days and the service days may be OnTrac's own starting values: list them for the lawyer to confirm. Propose a Case Summary only as **My judgment**, and state both versions of a disputed fact in it. OnTrac takes no `conflict` on Case Setup.

**If the lawyer asks to skip the lists,** ask once whether they mean this tab or all of them, unless they said. Then enter the checked entries without `approved`, so they stay marked DRAFT in OnTrac's To Check, with `conflict` on both versions of each disagreement. Go through the tabs without stopping, and at the end show `tracker_report`'s `checklist` once, exactly as OnTrac compiled it. Call `tracker_approve` only for what the lawyer then picks, by ID.

## 5. Enter what was ticked

`tracker_add` (or `tracker_set`) with `approved: true`, the same entries you tested, at most 50 rows a call, in the tab's order (a chronology by date, both versions of a conflict in their own places). Only what the lawyer ticked, chose or worded: never anything the lawyer has not seen. Keep `second_reader` on each entry that has it and was not changed.

- **A conflict, one version chosen:** one entry with that version, without the other side's. It still says whose it is when it rests only on that side's word. Give `conflict` in the call; OnTrac keeps no mark.
- **A conflict, both chosen:** one entry for each version, each saying whose it is and that the other disputes it, in the entry's own words ("Wren alleges that Brightwater delivered the twelve heaters on March 28, 2025; Brightwater says March 18, 2025."), with a quote from each document and `conflict`.
- **Proof.** Every entry carries `proof`: one to five quotes of the document's own words, 3 to 150 words each, copied exactly, with the document's path from the matter's folder and the PDF's page. The quotes must hold the entry's date, numbers and facts. OnTrac looks for each quote in the document and refuses the whole call if it is not there. Never reword a quote or a value to get it accepted.
- **Links between tabs.** Fill the fields that take IDs when the row exists: a witness's First Disclosed In (the disclosure that names them), a deadline's Order ID (the ruling), a production's Responds To. OnTrac works out statuses such as "Never disclosed" from them. So enter Disclosures before Witnesses, and Rulings before Deadlines. A request's Current Status and Ruling ID come from later papers: once Responses and Rulings are entered, go back to the request with `tracker_set`, on that tab's list.
- **Source fields.** Where the tab has them (Source Document, Pin Cite, Bates Cited), fill them in. Give Source Document the file's path inside the matter's folder, so OnTrac can link it. When an entry rests on two documents, Source Document takes the main one and Pin Cite names the other.
- **A refused value:** use one of the choices OnTrac names, or leave the field out.

Then say it in one line: "12 entries added to the Chronology." Do not list them, show a report or ask for another approval. After a claim, name the elements OnTrac added. A row the lawyer no longer wants is deleted in OnTrac's window; the connector does not delete rows.

Go on to the next tab the lawyer asked for, with its own list. When there is none, offer in one sentence the next tab these documents feed, or the other papers in the folder that belong on this one ("The folder also has the motion to compel and two orders. Shall I add those?").

## Rules for every tab

- Do not call a person he, she, her or him, in the list or in an entry, unless the words you quote do. Use the name: "Wren alleges that Wren sent...".
- Put in each entry only what its source says. Do not add a reason or a connection the document does not state (a certificate that counsel "conferred" does not say what about).
- Where a choice on a tab could mean two things (a witness's Side, a response that only points to documents), say how you read it in that item's note.
- Enter only what the lawyer told you or what is in the lawyer's documents. A field the documents do not answer stays empty.
- A date given only as a month or a year is uncertain. Leave the date empty, keep the document's words in the entry, and do not invent a day. For "on or about" a day, enter the day and keep "on or about" in the entry itself. Mark both **Date uncertain** in the list.
- **Allegations.** When the only source is one side's pleading and the other side has not admitted it (a response that skips it is not an admission), the event says so: "Wren alleges that...". When the other side denies it or gives another version, it is a **Denied** or a **Conflict** item on the list (section 4). "Denies the remaining allegations" denies every allegation not admitted: go through them one by one. Once admitted, state it plainly and quote the admission too.
- **Motions argue.** Enter what was filed, when, by whom and what it asks for. A fact that rests only on a motion's argument is not entered as a fact: find it in the exhibit or declaration the motion cites, or write "Wren argues that...".
- A chronology event is one line of the document's own facts, with no argument. Link it to an element only when the lawyer says which, or asks you to propose it; then mark it **My judgment** in the list.
- **When documents disagree,** the lawyer chooses on the list. Never settle it yourself.
- **Legal authority** comes only from the lawyer's documents, quoted in `proof`, or from a legal research connector the lawyer has turned on, never from memory. For one that is not in the documents, have the `authority-checker` agent check it first and put its record in `authority`. With no research connector, leave it out and tell the lawyer. One graded `recited`, `dicta` or `quoted_elsewhere` starts not ticked, with that as its note.
- Change a row the lawyer entered only when they ask.
- A filing's date is the date it was filed, when a stamp or another document shows it. Otherwise use the date on the paper and say "dated"; that needs no note. An entry with no date goes on the list where its month or year falls.
- Notes, Limits and Verification are the lawyer's own. Do not fill them (Verification on Meet and Confer: section 1).
- Never use `approved: true` or `tracker_approve` on your own, and never put your own quotes in `second_reader`: they are the `entry-verifier` agent's.
