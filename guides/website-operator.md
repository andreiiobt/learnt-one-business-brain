# Website setup and launch for the assistant

Run these steps yourself. The participant supplies their business address, reviews the site and authorises access and release. Use their existing provider where practical. The default below uses Next.js and Vercel, with a database only when the business needs one.

## Run an access check in the background

Start with tools already available in this session. Look up existing project links and approved services before proposing new ones. Test access without changing accounts. Keep the owner in the design conversation while local work continues.

| What the next step needs | Do this yourself | What the owner sees only if needed |
|---|---|---|
| Local project, package installation or browser testing | Check folder scope, runtime, dependencies and browser support. Start the preview, run tests and collect screenshots. | A request to allow the named workspace, install or browser access |
| Source control | Use the existing private site repository or initialise local Git in the app. Keep a restorable revision. Direct CLI deployment can proceed without a new remote repository. | Authorise a specific private repository only if a remote backup or Git integration is requested |
| CRM, booking tool or host | Check the selected account and project, reuse a working connection and request only needed permissions. Use provider UI through available browser tools when there is no suitable connector. | An official consent screen or account choice |
| Domain cutover | Read current records and prepare the exact changes and rollback. | The old and new destinations, proposed release and an approval request |

Ask in business language. For example, “Can I connect the preview to your test bookings calendar and create one trial appointment? It will be visible only to your test team.” Bundle related permissions where the accounts, cost and effects are clear. A sign-in grants access. External changes still need the agreed scope. Recheck the account after authorisation. If a tool cannot complete a step, record the precise blocker and request the smallest missing access. Never imply that a Markdown file grants a permission.

## Prepare a safe workspace

- Check the current tools, project permissions, account and existing integrations. Reuse the intended app and its lockfile. Preserve local work and existing domains. For a new project create a separate sibling directory outside the private brain. When folder access is restricted, request access to that one location. Deploy only the app. Exclude secrets, private records, test leads, local databases and build artefacts from version control and uploads.
- Check available disk space and registry access before installing. On a stalled install, inspect the existing process and log before retrying. Stop only your own failed job. Reuse the package manager cache when possible. Clean up only temporary files you created, or use an authorised cloud workspace if the device cannot run the build. Never copy credentials or project dependencies from an unrelated business.
- Check Node and the package manager. If missing, use the supported installer or an isolated development environment with permission. Use a supported Node LTS meeting the [Next.js requirements](https://nextjs.org/docs/app/getting-started/installation). In a clean parent directory choose a unique slug, then run the [scaffold](https://nextjs.org/docs/app/api-reference/cli/create-next-app). For example:

```sh
npx --yes create-next-app@latest studio-site --ts --app --eslint --use-npm --yes
cd studio-site
npm run dev
```

- Inspect the generated files and scripts. Remove demo content and unused starter assets. Put the owner’s approved copy, routes and asset paths in an editable content module. Use App Router layouts and server components, adding interactive components where needed. Include navigation, proper titles and descriptions, canonical URLs, social previews, sitemap, robots rules, a useful 404 and permanent redirects for changed paths. Keep preview pages out of search and restrict private previews with access controls.
- Open the running site, check the console and exercise the primary click immediately. Capture the page, apply [visual checks](framer-library.md#match-the-design) and fix defects. Run the project’s lint, type checks, relevant tests and production build. Start the production build locally and retest navigation, phone layouts and form behaviour. For the npm scaffold use `npx eslint .`, `npx tsc --noEmit`, `npm run build` and `npm run start` after stopping your dev server. Keep the preview accessible for the owner.

## Make the funnel work

Pick one goal from the business context. Follow the [funnel skill](../skills/funnel/SKILL.md) and use the shortest complete path. Carry the selected service, campaign and source into the next step without personal details in URLs. Document who receives the result and how they follow up.

| Goal | Implement | Verify at the destination |
|---|---|---|
| Book | Service choice → correct scheduling link or embed → available time → provider confirmation | Matching test appointment in the intended calendar, correct timezone and service |
| Enquire | Relevant proof → short form → durable lead → truthful receipt → assigned follow-up | One matching lead, stage, owner and next action |
| Sell | Product choice → provider-hosted checkout → verified payment event → order receipt | Matching sandbox order and amount, replay-safe processing and a cancellation path |
| Download | Offer → minimal form if needed → accessible file or delivery link | Correct file opens and any promised delivery arrives |

Use the owner’s existing booking, checkout, form or CRM provider first. Preserve working links and account routing. Use hosted checkout and test mode for payments. A return URL alone cannot prove payment. Keep checkouts, form writes and notification tests inside the approved test scope.

### When building a custom enquiry form

1. Implement a [Next.js server action](https://nextjs.org/docs/app/guides/forms) or route handler. Validate field type, length, required fields, contact format and service IDs on the server. Include labels, useful inline errors, accessible pending, success and retry states, a privacy link and appropriate spam and rate controls. Keep typed answers after temporary failures. Use server-only credentials.
2. Use the existing CRM’s external ID or a durable Postgres table. Give each new form intent a random submission ID. Keep that ID on double-clicks and uncertain retries. Use an atomic unique insert or provider upsert. Compare normalised payloads on conflict. A matching retry returns the original receipt, a conflicting one asks for a new submission. Rotate the ID after success. Avoid duplicate notifications by queuing delivery once per submission and tracking delivery status separately.
3. If there is no destination, build and test locally with a temporary isolated datastore and fictional data. Use loopback only for local previews. Keep test storage outside public paths, disable it in hosted environments and inspect it privately. Return only the receipt ID. Label the preview clearly. For hosted use, connect a durable destination with permission. Never rely on server memory or the deployed filesystem for leads. If hosting configuration is missing, fail closed with a useful contact fallback. Only show success after durable acceptance. Only promise email or a booking once verified.
4. With a new database, provide an owner-accessible inbox through their approved CRM, a protected view or an authorised notification integration. Confirm that the owner can retrieve and act on a test lead. Keep sensitive fields out of analytics, logs and public pages. Record page visit, form start and confirmed conversion separately where tracking is authorised.

## Connect hosting

Prefer an authenticated provider connector or CLI. Use the owner’s account and an approved business plan. Vercel Hobby is for personal, non-commercial use. Show any proposed cost before provisioning. If access is missing, open the official sign-in or consent flow and say what access is needed. Never collect passwords, codes or tokens in conversation. If a client lacks permission to run commands, use a connected development workspace or request local tool access. Continue any independent work.

1. In the app directory check the installed CLI and identity with `vercel whoami`. Use `npx --yes vercel@latest` in place of `vercel` if absent. Use `vercel login` for owner sign-in when needed. Inspect the link with `vercel project inspect --non-interactive`. If unlinked, confirm the exact team and new or existing project before using `vercel link --project <project> --team <team>`. Recheck the resolved project. On a mismatch stop the remote operation and correct the target. Never link the brain folder.
2. Connect only required integrations. For example, with permission for a new Postgres resource, check existing installations and `vercel integration add neon --help` for current plans. Use the [integration flow](https://vercel.com/docs/cli/integration) with explicit environment scope, resource name, approved plan and `--no-env-pull`. Keep test and live stores isolated. Prefer provider-managed variables. Apply versioned migrations to the intended database through the approved connection. Confirm the schema and read/write path without displaying secrets. Set any other required variables in the right environment and redeploy after changes.
3. After preview approval, run `vercel deploy` from the verified app folder. Check deployment status, access and the preview URL. Test the deployed build with the intended integration. Repair failures and rerun. Before retrying a failed provisioning or deployment check for a resource or deployment already created. [Deployment guide](https://vercel.com/docs/projects/deploy-from-cli)

## Verify and launch

- In each environment test a valid synthetic enquiry, same-ID retry, changed payload under that ID, missing required field, a distinct enquiry and a destination outage. Expect two distinct accepted leads, no duplicate side effects and no success on failed writes. Inspect actual destination records. For an external scheduler or checkout, use the equivalent provider sandbox cases. Report only the stages observed.
- Show the owner the URL, desktop and phone previews, copy changes, test receipt, account, domain, costs, proposed DNS changes and rollback target. Obtain launch approval. Keep the current site available until cutover. Release the reviewed revision with `vercel deploy --prod` from the verified clean app or the owner’s established release process. Check production variables and build status.
- For a custom domain, use the authorised provider connection to add the domain and its preferred host, retrieve the exact records, preserve prior values, and change only approved web entries. Preserve mail and other unrelated records. Check TLS, redirects, apex and www, old paths, indexing and the final funnel in a signed-out browser. If DNS access is missing, request scoped authorisation and keep the tested hosted URL available. [Domain setup](https://vercel.com/docs/domains/set-up-custom-domain)
- If the release fails, use the agreed rollback to the prior deployment or DNS values within the authorised scope. Recheck the restored site. Record local, hosted preview, production and destination results separately with date and next owner. Remove synthetic records only where authorised. [Hosting plan limits](https://vercel.com/docs/plans/hobby)

[Back to the website studio](../skills/website-studio/SKILL.md)
