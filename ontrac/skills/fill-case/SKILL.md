---
name: fill-case
description: Fill a case in OnTrac's OnTrialtracker from the lawyer's own documents, one tab at a time. For each tab, put together a list of proposed entries with their sources, let the lawyer approve it, add to it or take items out, and only then enter it. Use when the user asks to build or fill a case in OnTrac, or its chronology, discovery log, witness list, claims, disclosures, depositions, disputes, rulings, deadlines or case setup, from a complaint, an answer, a motion, discovery, a disclosure statement, an order or other case documents. Only for cases kept in OnTrac. Only for OnTrac users. Uses the OnTrac connector's tools.
---

# Fill a case in OnTrialtracker

The order is always the same, for every tab: **read, list, the lawyer decides, enter, check, correct, approve.** Nothing is entered before the lawyer has seen the list and said yes to it.

## First, the connector

This skill is only for a lawyer who uses OnTrac. If the user does not, it does not apply: do not mention it, and do not suggest buying anything.

The work is done with the OnTrac connector's tools, which are part of the user's own OnTrac on this computer. If you do not see `find_matter` and `tracker_add`, search your available tools for the OnTrac connector before you decide they are missing.

- **The tools are missing or will not start:** say that this works only in the Claude app on the computer where their OnTrac tools are already running, not in a web browser, and that OnSide's support (support@onsidesoftware.com) can answer questions about their OnTrac. Do not add, download or set up anything for them. Stop. Do not keep the case any other way, and never write a case's record file yourself.
- **"has no OnTrialTracker case yet":** the lawyer starts the case in OnTrac's OnTrialtracker tab first.
- **"open for changes in OnTrac's window":** ask the lawyer to quit OnTrac, then make the same call again. Nothing was written.
- **"OnTrac's license needs attention":** say so and stop.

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

If the matter's folder plainly holds other documents these tabs need (the order that decided a motion, the responses to a set of requests), name them and ask whether to read them too.

Take one tab at a time, start to finish.

## 2. Read the tab

Call `tracker_tabs`, then for this tab `tracker_read` (follow `next` to the end) and `tracker_fields`. What is already there is not proposed again. Then read the documents for what this tab keeps.

## 3. Show the list and let the lawyer decide

**Check your own list first.** Before you show it, read each line against the page it cites: the date, every number, who did what, the page and paragraph. Count the lines. A line that summarizes a paper covers everything of that kind in it (every paragraph an answer admits, not some of them). Fix what is wrong without asking.

**When two documents disagree,** look through the matter's other documents for one that bears on it: an admission, a response, a shipping or payment record, a letter, testimony. Say under the list what you looked at and what each says on the point, and name any paper that should settle it but is not in the folder (records produced by Bates number, for example). It is still the lawyer's decision.

Put together everything you propose for this tab and show it as one numbered table, in the order the tab keeps it. Each line has:

- the number,
- the entry, in the tab's own main fields (for a chronology: the date and the event; for a request: its number and a one-line summary; for a witness: the name and kind). Fill the tab's other fields (such as Actor or Mode) when the document answers them, and show them in the list too,
- the source: the document and its page, paragraph or Bates number,
- a note where there is something to decide: **Conflict** (two documents disagree; list both versions), **Date uncertain**, or **My judgment**.

Above the table, say how many entries the tab already has. Below it, say what you looked for and did not find. On **Claims**, also say that OnTrac adds its own outline of elements, with their authorities, for each claim entered, and that the lawyer should check them; after entering a claim, name the elements it added.

Then ask, as choices to pick from:

- **Enter them all**
- **Take some out:** the lawyer picks them, or gives the numbers
- **Add something:** the lawyer says what, or names a document to read
- **Change one**

Show the list again after each change, with only what changed pointed out, until the lawyer says to enter it. For more than 40 entries, show the list in parts and ask once at the end of each part. An item the lawyer took out is not proposed again in this chat unless they ask.

Something the lawyer adds that no document holds is entered as the lawyer's word (`from_lawyer: true`). If a document should hold it, find it there and quote it.

**Case Setup** has fields, not rows. Ask the lawyer for what the documents cannot tell you, such as which side they represent ("We represent"). The tier, the response days and the service days may be OnTrac's own starting values: ask the lawyer to confirm them instead of calling them the lawyer's entries. Propose a Case Summary only as **My judgment**, and state both versions of a disputed fact in it. OnTrac takes no `conflict` on Case Setup, so its report says "0 conflicts" there: tell the lawyer what disagrees. What only the lawyer can tell you (`from_lawyer`) always shows as not verified, because there is no document to read; say that it is not an error.

Do this for every tab, Case Setup included, even when there is only one entry. If the lawyer says at the start to skip the lists, ask once whether they mean this tab or all of them, then do as they say; the entries are still drafts. If they already said which, do not ask. With the lists skipped, go through the tabs without stopping, then show the report once at the end with what you were unsure of.

## 4. Enter what was approved

`tracker_add` (or `tracker_set` for Case Setup and for a correction), at most 50 rows a call, and only what is on the approved list. A row that names another row needs that one first: a witness before the deposition, a request before its response, a ruling before its deadline.

- **Proof.** Every row and every change carries `proof`: one to five quotes of the document's own words, 3 to 150 words each, copied exactly, with the document's path from the matter's folder and the PDF's page. The quotes must hold the entry's date, numbers and facts. OnTrac looks for each quote in the document and refuses the whole call if it is not there. Then read the page again and quote what it says, or leave the value out and tell the lawyer. Never reword a quote or a value to get it accepted.
- **Links between tabs.** Fill the fields that take IDs when the row exists: a witness's First Disclosed In (the disclosure that names them), a deadline's Order ID (the ruling), a production's Responds To. OnTrac works out statuses such as "Never disclosed" from them. So enter Disclosures before Witnesses, and Rulings before Deadlines. A request's Current Status and Ruling ID come from later papers: once Responses and Rulings are entered, go back to the request with `tracker_set`.
- **Source fields.** Where the tab has them (Source Document, Pin Cite, Bates Cited), fill them in. Give Source Document the file's path inside the matter's folder, so OnTrac can link it. When an entry rests on two documents, Source Document takes the main one and Pin Cite names the other.
- **A refused value:** use one of the choices OnTrac names, or leave the field out and tell the lawyer.
- **A source OnTrac cannot read** is marked "not checked": tell the lawyer to read it.
- **An entry already there** comes back as `already_there`. That is not an error.

If OnTrac's refusal would change what the lawyer approved (a different date, an entry left out), show that line again before you enter it. A refusal that is only about the quote is yours to fix: read the page again, quote the right words and make the call again.

## 5. Check, then offer the approval

1. Start the `entry-verifier` agent with only the matter, the tab and the IDs of the rows you entered (on Case Setup, the names of the fields). Do not give it your reasons, your quotes or this conversation. If you cannot start an agent here, say so to the lawyer: the entries then stay not verified, and the lawyer reads them against their sources.
2. **Correct your own mistakes.** Do this without asking, before you report. For each entry the second reader could not confirm, and each date problem, read the document again:
   - The entry does not say what the document says (a wrong date, number, name, page or paragraph, words that go too far, an admission left out, a conflict not marked): change it with `tracker_set` to what the document says, with a new quote. Then start a new `entry-verifier` for those rows only. If it still cannot confirm one, do this once more, then stop and leave it for the lawyer.
   - The entry is right and the second reader missed it: change nothing. Start a new `entry-verifier` for that row once.
   - Leave these for the lawyer: the documents disagree; the lawyer's own word or wording; an entry the lawyer entered or approved; a source OnTrac cannot read; a correction that would remove the entry or turn it into a different event.
   Never change an entry only to make it pass. Keep each correction (the entry, what it said, what it says now, and why) for the report.
3. Call `tracker_report` for the tab and show its `report` exactly as OnTrac compiled it. Anything of your own goes after it, under "Claude's notes (not compiled by OnTrac)": first every correction you made in step 2, old and new, or that there were none. Then explain any entry where the documents disagree: it matches its source, and nothing in it needs fixing; the other document says something else, so the lawyer decides. Give both versions and what you found on the point. (An older OnTrac calls these "NOT VERIFIED: the documents disagree".)
4. Ask what to do with the drafts, as choices:
   - **Approve the verified ones** (say how many, and name the ones that are not and why; leave this choice out when there are none). Entries where the documents disagree are not among them
   - **Decide the conflicts,** when there are any: for each, keep both versions as they are, or the lawyer names the one to accept
   - **Approve some:** the lawyer picks
   - **Leave them as drafts:** they wait in OnTrac's To Check
   - **Correct one**
   Case Setup's fields have no IDs, so `tracker_approve` takes that tab only as a whole: offer to approve all of it or leave it, and say that single fields can be approved in OnTrac's To Check.
   Call `tracker_approve` only for what the lawyer picked here, by ID. The yes to the list in step 3 is not this approval. Approving an entry takes its CONFLICT mark off too: before approving one, say so and ask which version the lawyer accepts, or whether to keep both as drafts.
5. A row the lawyer no longer wants after it is entered is deleted in OnTrac's window; the connector does not delete rows.
6. Then offer the next tab, or stop. Wait for the answer.

## Rules for every tab

- Do not call a person he, she, her or him, in the list or in an entry, unless the words you quote do. Use the name: "Acme alleges that Acme sent...".
- Put in each entry only what its source says. Do not add a reason or a connection the document does not state (a certificate that counsel "conferred" does not say what about).
- Where a choice on a tab could mean two things (a witness's Side, a response that only points to documents), say in the list how you read it, so the lawyer can correct it.
- Enter only what the lawyer told you or what is in the lawyer's documents. A field the documents do not answer stays empty. Say so when you are unsure.
- A date given only as a month or a year is uncertain. Leave the date empty, keep the document's words in the entry, and do not invent a day. For "on or about" a day, enter the day and keep "on or about" in the entry itself. Mark both **Date uncertain** in the list.
- **Allegations.** When the only source is one side's pleading and the other side has not admitted it (a response that skips it is not an admission), the event says so: "Acme alleges that...". When the other side denies it or gives another version, give it a `conflict` as well and mark it **Conflict** in the list. "Denies the remaining allegations" denies every allegation not admitted: go through them one by one. Once admitted, state it plainly and quote the admission too.
- **Motions argue.** Enter what was filed, when, by whom and what it asks for. A fact that rests only on a motion's argument is not entered as a fact: find it in the exhibit or declaration the motion cites, or write "Acme argues that...".
- A chronology event is one line of the document's own facts, with no argument. Link it to an element only when the lawyer says which, or asks you to propose it; then mark it **My judgment** in the list.
- **When documents disagree,** list both versions, each with its source, and enter both with `conflict` unless the lawyer chooses one, or asks for one entry that states both. Never settle it yourself.
- **Legal authority** comes only from the lawyer's documents, quoted in `proof`, or from a legal research connector the lawyer has turned on, never from memory. For one that is not in the documents, have the `authority-checker` agent check it first and put its record in `authority`. With no research connector, leave it out and tell the lawyer. Name each one graded `recited`, `dicta` or `quoted_elsewhere` in the list.
- Change a row the lawyer entered only when they ask.
- Notes and Limits are the lawyer's own. Do not fill them.
- Never approve on your own, and never call `tracker_verify` yourself: only the `entry-verifier` agent does.
