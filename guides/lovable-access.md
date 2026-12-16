# Operate a Lovable project

The assistant runs this procedure. The participant authorises access, reviews changes and chooses when to go live. Use the current tool schemas. Capabilities vary by client, role and workspace.

## Connect once

Prefer a working Lovable project connection. For first-time workshop access or a stalled build, use [recovery and handover](workshop-recovery.md#connect-and-recover-a-first-draft). The [documentation lookup](first-connection.md) searches help content. For project operations the official endpoint is `https://mcp.lovable.dev`. OAuth can let the client act across all the user’s accessible projects and workspaces. Explain this before connecting and limit work to the intended target. Check workspace policy if third-party clients are unavailable. [Lovable MCP server](https://docs.lovable.dev/integrations/lovable-mcp-server)

With approval, check existing client settings and add the connection only if missing. Avoid overwriting another server name. Run the appropriate commands on the participant’s machine, then let them complete the official sign-in privately.

**Codex**

```sh
codex mcp add lovable --url https://mcp.lovable.dev
codex mcp login lovable
```

**Claude Code**

```sh
claude mcp add --transport http --scope local lovable https://mcp.lovable.dev
```

Start a new client session if needed. Check `/mcp`, then verify a known project. Save the checkpoint before any restart. When tools are unavailable use the authorised Lovable editor if accessible. If the client lacks both, prepare the handover and show the missing access. Never request a token in chat.

## Operate with the current tools

| Job | Assistant action | Confirmation |
|---|---|---|
| Identify the target | Use `get_me`, `list_workspaces`, scoped `list_projects` or direct `get_project` | Match workspace, name, ID, role and editor URL. Ask only about ambiguous matches. |
| Understand the existing app | Read `get_project_knowledge`, recent `list_edits`, relevant source files and `get_diff`. Inspect `list_connectors` and `get_database_status` if relevant. | Capture the current revision, affected path, data boundary and working baseline. Use read-only inspection for an audit. |
| Set project instructions | Read the current text again, merge the agreed change, show the edited portion, then use `set_project_knowledge` only with approval. | The setter replaces the full field. Re-read after saving and check unrelated rules survived. Keep workspace instructions separate. |
| Connect an app | Inspect supported connection types. Use `get_connector_setup_url` to open the selected service in Lovable. Complete permitted setup and let the owner handle provider consent. | Check the selected account, destination and known test item. Check runtime delivery independently. |
| Create a project | Search first. For an approved new build use `create_project` with one concise initial message and chosen workspace. Reuse an approved template or design system where available. | Record returned project ID and inspect progress. Avoid resending the initial task. |
| Change an existing app | Check `list_drafts`, reuse the intended draft or create one with approval. Inspect `get_draft` and the backend boundary. Send the scoped request with `send_message` and the correct `draft_id` where applicable. | Record message ID immediately. If asynchronous, follow `get_message`. Check recent messages and draft state on timeout before retrying. |
| Resume paused work | Check `list_open_questions` before new messages. Answer only from confirmed facts via `answer_question`. Relay decisions and use `respond_to_approval` only for the approved action. | New messages can close open questions. Secret entry and credit check-ins require the owner in the editor. Continue the existing task after confirmation. |
| Check value | Where supported use `get_workspace_credit_usage` and `get_project_analytics`. Compare the relevant periods and confirmed destination counts. | Record the scope and period. Leave unavailable amounts unknown. Keep app running costs separate from build usage. |

## Add the portable workflow on request

Check the intended workspace, role and existing skills via `list_workspace_skills`. Read a matching entry with `get_workspace_skill` and compare it with [the bundled skill](../lovable/learnt-business-flow/SKILL.md). Reuse an identical skill. If it has local edits, preserve them and propose a merged version. Show the owner the workspace-wide scope and exact change. With an authorised admin or owner, use `create_workspace_skill` or `update_workspace_skill` as appropriate, following the current schema. Install only the portable directory including SKILL.md, framer.md, design-review.md, measure.md and patterns.md. If the current tools accept only a single text field, use the full GitHub folder or ZIP import instead. Re-read and compare the installed name, description, instructions and access to all four supporting files. Check for an existing entry after a timeout. If these tools are unavailable, use the [GitHub or ZIP import](lovable.md#use-the-skill-inside-lovable). A participant can still work through the local brain without workspace administration.

## Test and release

1. **Confirm isolation.** Check the draft’s backend indicator and integrations. Some drafts share live data, including those using an external Supabase backend. Even an isolated draft can call live services. Use a test account or disable outgoing actions and rehearse locally until authorised. Never use live database queries as a stand-in for draft inspection. [Draft behaviour](https://docs.lovable.dev/features/drafts)
2. **Run the journey.** Inspect the working preview, diff and affected routes. Use available browser tools, frontend tests and function checks. Test customer and staff roles, keyboard and phone layouts, validation, failures, retry and a fresh session. Check the actual destination, duplicates and notifications. Fix the first failed link. Record the before and after. [Testing](https://docs.lovable.dev/features/testing) · [Security review](https://docs.lovable.dev/features/security)
3. **Prepare recovery.** Save a known good revision, current public destination, migration recovery steps and test results. If using GitHub sync, verify the actual app repository, branch and latest shared revision. Keep a single active editor for overlapping changes. Prevent a connected deployment pipeline from publishing a draft unintentionally. Keep the private brain separate. [GitHub](https://docs.lovable.dev/integrations/github) · [History](https://docs.lovable.dev/features/projects/history)
4. **Review live effects.** Show the exact changes, audience, costs and destination. Accepting a draft can immediately change live schema, storage settings and backend functions. Verify compatibility with the still-published frontend and obtain explicit approval covering those effects before `accept_draft`. Poll `get_draft` until complete. A discarded draft cannot reverse external side effects.
5. **Publish when authorised.** Verify publishing destination and access rules, then use `deploy_project` or the approved publishing UI. A returned URL can precede completion. Confirm the deployed revision and recheck the real URL in the intended access state. Check the approved live test receipt. On failure use the agreed recovery plan and verify restoration. A code revert alone cannot undo a sent message or recover database contents. [Publishing](https://docs.lovable.dev/features/publish)

[Return to the participant guide](lovable.md)
