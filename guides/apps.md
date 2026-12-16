# Which app can help with this job?

Start with a single, known item. “Connect my tools” works better when you can finish the sentence “so I can find **this**.” Claude Code and Codex can already read your local Markdown CRM and draft an email in your folder. MCP gives your assistant a way to use an app you authorise.

**First connection without a business account:** [try a live Lovable documentation search](first-connection.md). When you have a specific business job ready, use [the connected work recipes](connected-jobs.md).

**Connecting a Lovable app?** Use the [connection map](lovable-connections.md) to choose how the published app will work after the chat closes.

## Connect one app

1. Choose a tool below and a fictional item in an account you control. You can also supply a short anonymised excerpt and record the lookup as manual.
2. To add Composio Connect in **Claude Code**, open a terminal in the project and run `claude mcp add --transport http --scope local composio https://connect.composio.dev/mcp`. Start Claude, use `/mcp` to select the server and complete its sign-in if requested.
3. In **Codex CLI**, run `codex mcp add composio --url https://connect.composio.dev/mcp` followed by `codex mcp login composio` if prompted for OAuth. Reopen the client and check `codex mcp list`. You can also add the HTTP endpoint through the client's MCP settings where available. A server connection and authorising a particular business app are two separate steps.
4. Say “Discover the tool for this test. Show me the app, action and intended account.” Use the authorisation link from the connected service. Review the account and scopes shown by the provider. Inspect the current tool schema before executing. A toolkit may require provider-admin consent or a paid plan.
5. Do a known-item lookup, inspect the same item in its own app, and record which account and scope succeeded in the [source register](../sources/register.md). For external writes, preview exactly what will change and get the owner's go-ahead. On a timeout after a write, look for the item before retrying.
6. To disconnect, use Composio’s connection manager to remove the upstream app connection; revoke its grant in the provider if desired. Remove the client entry using `claude mcp remove composio` or `codex mcp remove composio` if also retiring the MCP server. Record the last successful check. If an app is blocked, index a manually supplied excerpt.

## Action directory

These action names were checked against the provider catalogue on 15 December 2026. They are documentation-checked recipes; record your own live results in the register. All first actions read. The Gmail, Outlook and Sheets second actions write; the other listed second actions read.

| App and action | Try saying | What to inspect |
|---|---|---|
| [Gmail](https://docs.composio.dev/toolkits/gmail) · `GMAIL_FETCH_EMAILS` · `GMAIL_CREATE_EMAIL_DRAFT` | In my workshop mailbox, find the test thread called Counter quote and prepare a draft reply. | Check thread ID, recipient and the unsent item in Drafts. |
| [Outlook](https://docs.composio.dev/toolkits/outlook) · `OUTLOOK_SEARCH_MESSAGES` · `OUTLOOK_CREATE_DRAFT_REPLY` | Find the test message about the revised counter quote and draft a reply to it. | Open the same account’s Drafts and check the parent conversation. |
| [Google Calendar](https://docs.composio.dev/toolkits/googlecalendar) · `GOOGLECALENDAR_EVENTS_LIST` | Find tomorrow’s studio check-in in my selected calendar and prepare a local brief. | Match calendar, event time, timezone and title in Calendar. |
| [Cal.com](https://docs.composio.dev/toolkits/cal) · `CAL_LIST_EVENT_TYPES` | Which event type do I use for a quote consultation? | Compare its title and slug on the booking page before linking it. |
| [Google Drive](https://docs.composio.dev/toolkits/googledrive) · `GOOGLEDRIVE_FIND_FILE` | Find the approved fit-out offer in my selected Drive folder. | Open the returned file ID and verify folder and modified date. Read the document before quoting its contents. |
| [Notion](https://docs.composio.dev/toolkits/notion) · `NOTION_SEARCH_NOTION_PAGE` · `NOTION_FETCH_ALL_BLOCK_CONTENTS` | Find the named intake procedure and read its steps. | Open the page and compare the cited block. Both actions read. |
| [Google Sheets](https://docs.composio.dev/toolkits/googlesheets) · `GOOGLESHEETS_BATCH_GET` · `GOOGLESHEETS_SPREADSHEETS_VALUES_APPEND` | Read the ID column in my test tab. Add my fictional enquiry only if its ID is missing. | Inspect the added row. Repeat sequentially. A simultaneous production intake needs a unique key enforced by the destination. |
| [Attio](https://docs.composio.dev/toolkits/attio) · `ATTIO_SEARCH_RECORDS` | Find the test company and show me the next-action change you propose. | Compare company and record ID in the selected workspace before any update. |
| [HubSpot](https://docs.composio.dev/toolkits/hubspot) · `HUBSPOT_SEARCH_CONTACTS_BY_CRITERIA` | Find the test contact by email and prepare a proposed note. | Open the matching contact in the intended portal. Save the proposed note locally. |
| [Slack](https://docs.composio.dev/toolkits/slack) · `SLACK_SEARCH_MESSAGES` | Find the decision in the workshop test channel and summarise it for me. | Open the cited message. Check whether it was agreed or merely suggested. |
| [GitHub](https://docs.composio.dev/toolkits/github) · `GITHUB_SEARCH_ISSUES` | Find the enquiry-form issue in the named repository and write a retest checklist. | Compare repository, issue number and acceptance criteria. |
| [Canva](https://docs.composio.dev/toolkits/canva) · `CANVA_LIST_USER_DESIGNS` · `CANVA_FETCH_DESIGN_METADATA_AND_ACCESS_INFORMATION` | Find my approved studio logo design and link it to the brand record. | Open the design and check ownership and version. Both actions read; approval comes from the owner. |

**When to use another tool.** Use the assistant for writing and source-backed reasoning, a design app for editable logo assets, Lovable for a working project preview, and the owner's CRM for its live pipeline. The local brain connects the brief, source links, output and business decision across those tools.

[Composio Connect and authorisation](https://docs.composio.dev/docs/composio-connect) · [Search the full directory](https://docs.composio.dev/toolkits) · [Lovable project guide](lovable.md)
