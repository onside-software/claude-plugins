# OnTime for Claude

OnTime keeps a lawyer's billable time. No AI needed: OnTime records and organizes time on its own. This plugin is for firms that also work in Claude. When Claude finishes work for a client matter, it tells OnTime which matter the work was for and gives one sentence describing it for the bill. OnTime puts that time on the matter in the lawyer's daily review. Nothing is billed until the lawyer approves the day in OnTime.

Needs the OnTime app, with a current subscription, on the same computer (Mac or Windows). OnTime is sold by OnSide Software, Inc.: https://www.onsidesoftware.com/ontime/

## What it adds to Claude

- **The OnTime connector**, a program signed by OnSide Software, Inc. (`server/`, for Mac and for Windows). Its tools:
  - `status`: whether OnTime is recording on this computer.
  - `find_matter`: looks up a client matter by number, client or name, in the matter list OnTime keeps from the firm's billing system.
  - `report_work`: logs that the work just done was for a matter, with one sentence for the bill.
  - `today`: the lawyer's day so far in OnTime.
- **A skill** that tells Claude when to report and how. Claude never guesses a matter: if it does not know, it asks the lawyer.
- **One hook**, when a prompt is sent: it notes the time in OnTime's folder on the computer (`claude-turns.json`, kept 12 hours), so a report is timed from the lawyer's request. Only the time is kept, never the prompt.

Works in Claude Code (terminal, editor and the Claude app's Code tab) and in Cowork sessions on the lawyer's computer. For chat in the Claude app, OnSide's license email links to the OnTime connector for the Claude app.

## Install

- In Claude Code, type: `/plugin install ontime --marketplace onside-software/claude-plugins` (Claude Code 2.1.275 or later).
- In Claude's app or at claude.ai: **Customize**, **Plugins**, **Discover**, then **OnTime** and **Add**.

## Privacy

- The connector runs only on the lawyer's computer. It reads and writes OnTime's own encrypted records there and makes no network connections. It sends nothing to OnSide Software.
- It never reads the sign-in for the firm's billing system.
- What Claude reads through the connector (matter numbers and names, and the day's entries) becomes part of the conversation with Claude, which Anthropic handles under the firm's own agreement with Anthropic.
- OnSide Software's Privacy Notice: https://www.onsidesoftware.com/privacy/

## Support

support@onsidesoftware.com or (602) 641-9494. Terms of Service: https://www.onsidesoftware.com/terms/
