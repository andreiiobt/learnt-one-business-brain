# Make a first live lookup

To open, change or connect a real project, say **“Connect my Lovable project.”** [Use the project connection](lovable-access.md).

Find the current Lovable instructions for a business project. This exercise sends one public documentation question to Lovable’s documentation MCP server. You can complete it without a mailbox, CRM or Lovable project account. Your AI client still needs its usual sign-in and internet access.

## 1. Add the documentation server

If the client already has a working Lovable **documentation** connection, use it. For a new connection choose the instructions for the client you opened. The endpoint is `https://docs.lovable.dev/mcp`.

**Claude Code.** Open a terminal in the extracted brain folder. This registers a local connection scoped to this project for your user:

```sh
claude mcp add --transport http --scope local learnt-lovable-docs https://docs.lovable.dev/mcp
```

Start or reopen Claude Code in that folder. Use `/mcp` to check its status.

**Codex.** To save this connection to your own Codex client, run:

```sh
codex mcp add learnt-lovable-docs --url https://docs.lovable.dev/mcp
```

Reopen Codex. Use `codex mcp get learnt-lovable-docs` to check the configured URL. The saved setting can be available in your other projects. The tool’s successful reply in the next step establishes that it actually works.

## 2. Run a known lookup

> Use the Lovable documentation MCP search to find where I should save persistent instructions for one business project. Return the official page link, the answer in a sentence and the tool you actually used.

The workshop lookup on 15 December 2026 used `search_lovable_documentation` and returned Lovable’s **Instructions** page. Open the current result yourself. It should distinguish guidance for one project from workspace-wide or personal preferences. [Official instructions](https://docs.lovable.dev/features/knowledge)

## 3. Put the result to work

Say **“Use that source to draft three project instructions for my enquiry page. Save the source and draft in my brain.”** Use only the business brief you approved. Keep the local draft ready to paste into your own project.

| What happened | What to record |
|---|---|
| Search returned a matching official page | App: Lovable Documentation. Scope: public docs. Source key: official page URL. Checked date: today. Access: verified MCP lookup. Link the source card to the draft. |
| Only the browser or a copied excerpt worked | Record a web or manual source and leave the MCP check pending. |
| Connection exists, but search failed | Record the failed step. Check the configured endpoint, reopen the client and retry the same public query. |

To remove this optional client setting, run `claude mcp remove --scope local learnt-lovable-docs` or `codex mcp remove learnt-lovable-docs`. For your own business apps, choose one known item in [the Composio directory](apps.md).

[Lovable documentation index](https://docs.lovable.dev/llms.txt) · [Return to Start](../START.md)
