# Connect the business behind the app

Start with a real outcome. For example, “When someone requests a quote, I want the right person to find it in HubSpot, see what was requested and know who replies next.” Read existing project connections and the [app directory](apps.md) before proposing another tool.

## Choose the connection

| What should happen | Use | Test |
|---|---|---|
| The brain works on the Lovable project | [Lovable project MCP](lovable-access.md) | Read the intended project ID and revision |
| The assistant needs approved brand copy, a proposal or a process document | A selected Drive, Notion or other [chat connection](https://docs.lovable.dev/integrations/chat-connectors), or an authorised [Composio lookup](apps.md) in the brain | Open the right source, verify version and carry only approved content into the project |
| A customer submits to the business’s CRM, sheet or staff channel | A supported [app + chat connector](https://docs.lovable.dev/integrations/app-connectors) using the business account | Submit from the app with the assistant chat closed and match the destination ID |
| Each signed-in customer works with their own calendar or files | An [app user connector](https://docs.lovable.dev/integrations/app-user-connectors) where available | Two test users see their own records, and disconnecting one leaves the other working |
| A service lacks the needed runtime action | Reuse an approved server API or backend function with provider-managed secrets, explicit permissions and retry handling | Confirm authenticated receipt, failure handling and a replay in the destination |

Check the available connection types for the specific service. Chat access alone provides no unattended delivery. For a shared connection, restrict what visitors can do on the server. A lead form needs a narrow create action. Keep CRM search, administration and other customers’ details private. [Connector overview](https://docs.lovable.dev/integrations/introduction)

## Project instructions

Use this as a short editable starting point. Fill it from approved evidence. Remove unknowns, reconcile with existing instructions and keep the live settings and secrets in their respective services.

> We help [audience] achieve [result] through [offer]. The most important action is [action]. Preserve [approved wording] and use [components and design rules] on every screen. The business owns [destination]. Customers may [allowed action]. Staff may [allowed action]. Save [minimum fields] against [stable key]. Show [receipt] after confirmed acceptance. On failure [recovery]. Keep [existing routes and policies] functioning. Confirm completion by [observable check].

Store durable project rules here. Keep the current campaign, test IDs and results in the task record. For repeated work across projects, offer the [portable skill](../lovable/learnt-business-flow/SKILL.md) with workspace approval. Reuse only authorised design assets from related projects. [Instructions](https://docs.lovable.dev/features/knowledge) · [Cross-project references](https://docs.lovable.dev/features/cross-project-referencing)

## Work through the handoffs

**Enquiry → CRM → inbox → next action.** A Next.js campaign page can link directly to the right Lovable intake route with an allowlisted service code and non-personal campaign tag. Pick one form and one writer. For example, accept a quote request in the app, create one enquiry in the existing CRM and assign its owner. Use the organisation’s actual field names. Keep contact identity distinct from enquiry identity. A second job for one contact needs a new enquiry. Prepare the reply using the [email skill](../skills/email-desk/SKILL.md). If a staff alert is approved, send minimal details and a private CRM link. On failure retry just the alert. Use the [pipeline skill](../skills/pipeline/SKILL.md) to index the CRM ID and next action in the private brain.

**One focused build request**

> In the existing quote flow, keep the current visual system and service selection. Save contact email, service, job summary and campaign with one request ID. Show “Request received” only after the request is saved. Give staff an assigned enquiry with the same ID. If the CRM is unavailable, show the real delivery state and let staff retry without creating another job. Use our test destination only. Leave live email off. Show the changed screens, error state and destination evidence.

**Booking → calendar → preparation.** Preserve the chosen service through to the correct event type and timezone. Use the booking provider’s event ID to update the same appointment on reschedule or cancellation. Verify the event in the intended calendar. Link it to a [meeting brief](../skills/meeting-and-day/SKILL.md). Keep reminders in one system.

**Checkout → order → fulfilment.** Use hosted checkout in test mode. Verify the provider event on the server. Deduplicate by event ID and enforce one fulfilment per order. Test cancellation, repeated payment events and a refund status change. Confirm order state against the provider before showing a paid receipt.

**Customer portal → operations.** Reuse the current identity provider and authoritative store. Check one customer’s permissions against a second test account. Confirm staff assignment, status changes, sign-out and subsequent sign-in. Test both permitted access and isolation before release.

## Keep the brain current

For each connection record its purpose, environment, account label, trigger, permitted action, stable key, receiving system, owner, last successful test and unresolved step. Link source and project records by ID. Keep the full contact or order in its business system. Include only needed references in the brain.

On “Refresh my brain”, compare connected records since the previous verified checkpoint and reconcile missing or duplicate events. Follow [index rules](records.md). An unattended refresh needs an approved running trigger. Use the [scheduled intake guide](scheduled-intake.md) and verify a run with the chat closed before describing it as automatic.

For “What should we improve?”, compare visits, starts, durable submissions, qualified leads and wins from matching periods. Find the first uncertain handoff before redesigning. If ten submissions were saved and seven reached the CRM, reconcile the three IDs first. Retest one repair, record what changed and use the [weekly review](../workflows/weekly-review.md) to decide whether to expand it.

[Back to Lovable](lovable.md)
