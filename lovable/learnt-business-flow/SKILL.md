---
name: learnt-business-flow
description: Use when a Lovable project needs an end-to-end business workflow, a connected customer journey, or a measured improvement to an existing funnel.
---

# Build the experience a customer will remember

Work inside the chosen Lovable project. Start with the outcome in the request, project instructions, current UI and existing code. Use the business’s actual language. If the owner has shared an ambition, identify one opportunity the existing design misses. Demonstrate it in the experience. For example, a buyer choosing a workshop could start with what they want to make, then see only suitable sessions with that choice carried into booking.

## Work economically

- Find the current journey and the first point where a person gets stuck or information disappears. Reproduce it before editing. Reuse existing components, services, routes and project conventions. Keep one coherent change and an observable finish line.
- For a review-only request, report the strongest finding, a specific proposed change and how to test it. Stay within the authorised scope. For a build, implement the smallest complete journey that proves the idea. Leave unrelated screens and dependencies alone.
- Use the chosen reference, approved text and existing design tokens. Preserve typography, grid, spacing, photography, action labels and motion through forms, error messages and confirmation. Remove decorative filler. Preserve exact claims. Flag missing business details.

## Build and host the website on Lovable

Use the current Lovable project for website work. For an imported site, check page coverage, layout, approved wording and missing functionality against the original. Reconnect forms, bookings, product data and sign-in where needed. For an existing project requested only for hosting, preserve its design. Keep the current site serving visitors until handover.

Use Lovable hosting by default. Review the deployment target, public audience, security findings, metadata and prior working revision. Show the owner the preview, working customer journey, live effects, costs and intended domain. Obtain approval before publishing or changing domain records. Check the deployed URL after completion. With a paid plan and approved domain, verify the primary host, HTTPS, www, redirects and the final customer action. Keep mail DNS intact. Record the published revision and any pending steps. Republish approved updates and retest.

## Connect the right accounts

Trace the entry page → customer choice → submit → authoritative record → staff action → customer outcome. For each hop identify the actual integration, account, event, stable ID, required fields, destination and owner. Inspect available connectors and existing backend before proposing another service.

- Use an app + chat connection for a business-owned destination when available. Use an app user connection for each signed-in customer’s own resources. A chat-only lookup provides context while building. Verify that a published app can make its own calls.
- Use an existing server integration or backend function if no suitable app connector exists. Keep credentials in the provider’s secure setup. Limit each user to the intended records. Never give visitors arbitrary access to a shared mailbox, database or CRM.
- Check whether this draft shares production data. Connected services and secrets can still be live. Use isolated destinations, fictional records and sandbox payments. If isolation or approval is unclear, use a clearly labelled simulation, disable outbound effects and state which tests remain pending. Confirm scope before changing live records, sending, spending, accepting backend changes or publishing.

## Make it work twice

For an enquiry, validate on the server, generate one ID per submission intent and persist it across retries. Use an atomic unique key. Match the submitted fields on a retry and surface conflicting content. Give a reference only after durable acceptance. Keep recoverable input on failure. Store the owner, next action and stage. Record delivery to each downstream service separately. Recover a failed notification without recreating the lead. Never call an email sent until delivery status supports it.

Adapt the test to the real journey. For appointments check service, time zone and the calendar event. For orders check the verified payment event and matching order. For an internal tool verify permissions, assignment and the saved state from another session.

Test on a phone and desktop. With an isolated destination try a valid submission, a duplicate, an invalid one, a different valid one and a failed handoff. Check the actual records and next action. Two different valid submissions should leave two distinct records. Check for repeat alerts. Repair the exact failing step, then rerun the original case. When diagnosis stalls, report the attempted fix, error and missing evidence before another paid iteration.

## Report back to the owner

Give a short plain-language demonstration of what changed and what the customer can now do. Include a compact handover the private business brain can index. Include project and revision, changed paths, connected services and their roles, test IDs and observed counts, what is still simulated or awaiting access, rollback point and one outcome to measure. Keep customer data and secrets out. Distinguish preview, accepted backend changes and published behaviour. Finish at the requested release boundary.
