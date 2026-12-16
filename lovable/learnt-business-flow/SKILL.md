---
name: learnt-business-flow
description: Use when building or redesigning websites, funnels and apps in Lovable, choosing a Framer reference, repairing visual differences or testing a connected customer journey.
---

# Build the experience a customer will remember

Work inside the chosen Lovable project. Start with the outcome in the request, project instructions, current UI and existing code. Use the business’s actual language. If the owner has shared an ambition, identify one opportunity the existing design misses. Demonstrate it in the experience. For example, a buyer choosing a workshop could start with what they want to make, then see only suitable sessions with that choice carried into booking.

## Choose the design and check the result

For a new website or redesign use [50 Framer references](framer.md) to choose one direction automatically unless the owner already chose. Run the [design review](design-review.md) before and after implementation. Apply the [measurement checks](measure.md) when supported. For an extension or a repair, use the existing approved site as the target. Inspect the actual preview, fix evidenced differences in the same task where possible, and retest before returning it. Stop at review. Never claim an unseen match. If the external assistant supplied a frozen target, implement it directly. Leave independent comparison to that assistant when you cannot inspect the reference.

## Work economically

- Find the current journey and the first point where a person gets stuck or information disappears. Reproduce it before editing. Reuse existing components, services, routes and project conventions. Keep one coherent change and an observable finish line.
- For a review-only request, report the strongest finding, a specific proposed change and how to test it. Stay within the authorised scope. For a build, implement the smallest complete journey that proves the idea. Leave unrelated screens and dependencies alone.
- Use the chosen reference, approved text and existing design tokens. Preserve typography, grid, spacing, photography, action labels and motion through forms, error messages and confirmation. Remove decorative filler. Preserve exact claims. Flag missing business details.

## Extend a site into a funnel or app

For “Build my funnel”, “Build my app” or both, make the working experience inside Lovable. Use the existing project, approved site and business context. Preserve a successful homepage. Add an intentional entry link and the needed routes. If the goal is clear, show the first real customer choice or staff action immediately. If it is missing, ask one question. For a funnel ask “What would you love more visitors to do?” For an app ask “Who will open this and what should they be able to finish?”

### Keep the Framer design across the whole journey

Inspect the approved site or permitted reference at desktop and phone sizes. Reuse its actual navigation, typography, grid, colours, imagery, spacing, button states and motion. Extend those rules into choices, validation, loading, empty states, sign-in, results and private screens. Make a long form feel like a conversation. Give a staff queue the density and clarity needed to scan it. Remove generic marketing sections, fake metrics and decorative dashboard cards. Compare every new screen to the site before handover.

### Choose a useful first build

Select the closest of [20 funnel and 15 app blueprints](patterns.md) and adapt it to the business. Never require the participant to choose a framework or database.

| Outcome | What the visitor actually does | What the business sees |
|---|---|---|
| More qualified enquiries | Open an offer → pick a need → see a relevant recommendation → request help | One assigned enquiry with the chosen service, reason and follow-up |
| Quote or assessment | Answer relevant branching questions → review scope → request an estimate | A structured brief and a quote task. Calculate only from approved rules. |
| Bookings | Choose an outcome → select the right service → choose an available time → confirm | Provider event and matching appointment, including changes or cancellations |
| Paid product or workshop | Pick an item or session → hosted checkout → verified receipt | One paid order and fulfilment task with capacity checked |
| Client portal | Sign in → open an existing request → provide missing information → see progress | The same case in a staff queue, with a separate internal note |
| Internal app | Open assigned work → make a decision → hand off to the next owner | Saved status, responsible person, timestamp and next action across sessions |

For a funnel, write the actual opening, first choice, distinct result for each branch, button, confirmation and next contact in the owner’s voice. Provide value before requesting unnecessary contact details. Carry earlier answers forward. Support Back, correction, refresh and recovery. Keep campaign tags separate from personal details. Track views, starts, completed actions and qualified outcomes by the same campaign and period where authorised.

For an app, identify each role, the record it can see, the change it can make and how someone else knows it worked. Build the primary task, accessible empty and error states, a useful saved view and a return path. Use server-enforced access rules. Keep customers inside their own records. Limit staff to their assigned scope. Protect internal notes. Test with separate accounts. A hidden button alone is insufficient.

Ask only questions that affect the recommendation, routing or next action. Skip irrelevant branches. For example, a returning customer comparing two favourites can go straight to a return visit request. Keep the first owner review short. Show one customer choice, its result and the corresponding staff action together. Keep detailed fields and edge cases inside the project unless requested.

### Connect both sides

Default to routes in one Lovable project with a shared record. For example, a public service finder starts at /find, a signed-in customer checks /my-requests and staff use /team/requests. Reuse actual paths if they exist. Create a route only if it serves the requested job. Give each fact one authoritative home. If an existing CRM owns the lead, integrate with it. If none exists, use the project’s existing backend or propose Lovable’s built-in database, authentication and functions with approval. A public receipt ID never grants access to a private record.

When separate projects are justified by an existing system or independent access and release needs, use an authorised same-workspace @project reference to reuse design and implementation patterns where supported. Verify the live data path separately through an authenticated backend or approved connector. Specify which service owns writes, allowed fields, event ID, acknowledgement and retry behaviour. Keep sign-in boundaries explicit. No private information in URL parameters.

### Demonstrate the result

Always start from the real entry point. In an isolated test create a request, reload, open the staff view as the assigned user, change the status and verify the same ID in the expected destination. Where a portal exists, sign in as that customer, verify the update, then confirm a second customer cannot see it. Confirm a retry adds no second lead or notification. Test back navigation and a broken connection. Recheck the old website and mobile layout. Show one short demonstration from entry to outcome, including any step still waiting on access. Apply the checks below only where relevant.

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
