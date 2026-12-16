# Build and host a business website on Lovable

Use Lovable for the site, preview, publishing and hosting by default. Operate the [Lovable project](../skills/lovable-project/SKILL.md) in the participant’s authorised workspace. Use its credit and approval rules. Start from the current project, approved materials and [design reference](framer-library.md). Keep the private brain separate. A GitHub connection, local Node installation and separate hosting account are optional.

## Run one design review

For new design work, run [selection](../lovable/learnt-business-flow/framer.md) and [comparison and repair](../lovable/learnt-business-flow/design-review.md). Prepare the target before an import or first paid message. Include the imported revision as the first candidate where relevant. Inspect it before requesting further changes. Use [project operations](lovable-access.md#operate-with-the-current-tools) to follow one task through the same draft and [measure the rendered result](../lovable/learnt-business-flow/measure.md). Never assume a rendered preview or reference browser comes with a project connector.

## Choose the starting point

| Starting point | What to do |
|---|---|
| An existing Lovable project | Verify workspace, project ID, current revision, connected domain and publishing destination. Work in that project. Use a suitable draft for the redesign. If only hosting is requested, inspect and prepare the existing version for launch. |
| An owned public website | Use the website importer below. Preserve its wording, imagery, paths and search intent. Leave the current site serving visitors until the new one passes review. |
| A new business or a private site | Create the project from an approved brief, copy and permitted assets. Use an authorised export or screenshots for private material. Keep internal records out of the website. |
| A Next.js site moving to Lovable | Prefer the public URL for a marketing site. Inventory server actions, APIs, CMS, users, uploads, scheduled jobs, redirects and data dependencies. Rebuild or reconnect the required behaviour. Where appropriate use the [project importer](https://docs.lovable.dev/features/projects/import-project) with an authorised, sanitised code export. Lovable rebuilds imported apps in its own stack. Plan data migration separately and verify counts, access and behaviour before switching. |
| The owner explicitly requires the existing Next.js runtime | Explain the trade-off before rebuilding. If both the runtime and Lovable hosting are required, clarify which takes priority. Use the [separate Next.js procedure](nextjs-operator.md) only when retaining that stack and external hosting is the chosen route. |

## Import the website

1. Check the canonical homepage, public routes, navigation, current lead destinations and approved scope. Match authorisation to the source website. A third-party design reference informs the visual direction. Import only sites the participant owns or has permission to reproduce.
2. Check for a previous import in the target workspace before creating a project. Use the available importer or the authorised dashboard **+ → Import project to Lovable → Website**. Enter the public homepage under **Website URL** and choose **Import website**. Let the participant confirm ownership or permission when Lovable asks. For a single landing page, request just that page during confirmation. If the current client cannot operate the dashboard, request browser access or show this single handoff, then resume using the returned project.
3. The first page becomes home. Check which of the additional linked pages came across, up to four initially. Add missing pages from the same site in the original import conversation, up to ten per request. Compare the actual route inventory against the source. Fix partial imports and missing assets. Keep a list of old paths, their replacements and any redirects. [Website importer](https://docs.lovable.dev/features/projects/import-website)
4. Compare original and preview on desktop and phone. Preserve the approved words and customer action. Resolve any new typography, imagery or layout against the agreed visual rules. Reconnect editable collections and product data where needed. A visible product card or form only proves its appearance.

## Restore the customer journey

Use the [connection recipes](lovable-connections.md). Where there is no existing destination, propose Lovable’s [built-in backend](https://docs.lovable.dev/features/cloud) with a staff-only way to retrieve enquiries. Check costs and permissions before enabling services. Keep credentials server-side.

- **Enquiries** — Submit with a stable ID, verify the destination, assigned owner and next action. Check a retry, invalid data, a second submission and a service outage. Verify that visitors cannot view other leads.
- **Bookings** — Reconnect the intended event type. Check service, timezone, calendar confirmation and cancellation in a test account.
- **Orders** — Reconnect the product catalogue and hosted checkout. Verify a sandbox payment event against its order and confirm retry-safe fulfilment.
- **Accounts** — Confirm the new callback and reset links, sign-in and access boundaries with separate test users. Retest after a domain change.

Keep outbound actions isolated. Run the [draft and release checks](lovable-access.md#test-and-release) before accepting changes. Fix broken links, forms, accessibility issues and unsupported copy. Show the preview, comparison, test receipt and pending items before release.

## Publish on Lovable

1. Check the target project, public audience, site title, favicon, sharing image, canonical links, sitemap, indexing and security findings. Verify the destination says **Lovable hosting**. If the project points elsewhere, show the impact and get approval to change it. Separate project editor permissions from website visibility. A preview link is for review.
2. Show the exact version, intended audience, proposed address, costs, rollback point and any domain changes. Obtain approval for the applicable actions. Publish using the authorised [project connection](lovable-access.md) or **Publish** in the editor. Verify the resulting `lovable.app` address or existing live domain once deployment completes. For a new site, test the Lovable address before moving the business domain. An existing connected domain may already receive the release. [Publishing](https://docs.lovable.dev/features/publish)
3. For an existing custom domain, check the paid plan requirement, capture current web DNS values and agree on the primary hostname. Use **More → Domains** to connect the existing domain. Prefer automatic setup when available. Otherwise apply only the exact verification and routing records Lovable displays at the authoritative DNS provider. Preserve email, other subdomains and unrelated records. Connecting a domain can leave its registration with the current provider. Handle purchases or transfers only when explicitly requested. [Connect a domain](https://docs.lovable.dev/features/custom-domain-connect)
4. Verify ownership, live status, certificate, primary domain, root and www behaviour and any old links. Choose the primary domain in the domain settings when needed. Recheck auth callbacks, payment return paths, webhooks, metadata and indexing on the final host. Open the public site signed out and verify one approved end-to-end test in the receiving service. Run a [search visibility review](https://docs.lovable.dev/features/seo-aeo). Keep DNS verification pending until observed.
5. Record the published revision, working address, domain and DNS owner, prior routing values, confirmed destinations and next review. For future changes verify the preview, publish the reviewed revision again with approval and recheck the public URL. If release fails, follow the approved rollback and verify recovery. Keep the previous site available until cutover succeeds.

[Website studio](../workflows/website-studio.md) · [Lovable domains](https://docs.lovable.dev/features/custom-domain) · [Facilitator rehearsal](website-rehearsal.md)
