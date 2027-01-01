# Decision log

Newest first. Each entry: date, decision, reason.

## 2027-01-01: Lost things are kept on record in Journei, not deleted

Dang wants to look back at belongings they lost instead of removing them from the app. Journei marks a wardrobe item with the day and the circumstances of the loss and lists it under "Lost items"; deleting for good stays as a separate choice. **For agents in every app:** when the user says something in the wardrobe was lost, use `update_wardrobe_item` with `lostOn`, not `delete_wardrobe_item`.

## 2026-12-27: Every new feature ships with its full set of MCP tools

Dang's rule for every app: when building a new feature, always implement all of its MCP functions for agents, in the same piece of work. That means reading, creating, updating and deleting each kind of data the feature adds, not only what the first use needs. Reason: Journei's wardrobe shipped without photo upload and delete tools, and each gap was only found when an agent could not do what Dang asked. The checklist is in [design-principles.md](design-principles.md), section 4.

## 2026-12-26: Journei's agents may delete

Dang asked for delete tools in Journei's MCP, after an agent could not remove lost gloves from the wardrobe. This replaces the rule that Journei exposes no deletes. Because these deletes cannot be undone, the tools carry `destructiveHint`, return what was deleted, and refuse the first time when more would be lost than the thing named; a whole plan needs its exact title. A delete over MCP cannot reach Event Manager (the OAuth token is not accepted there), so the result lists the calendar events that stay, for the agent to remove with `delete_event`. Expenses stay in Bill Splitter. **Other apps should use the same pattern** ([design-principles.md](design-principles.md), section 6). Bill Splitter does not expose deletes yet.

## 2026-12-24: A trip's real spending is shown and entered in Journei, but stays in Bill Splitter

Dang wants lists of things to prepare and buy for a trip in Journei, and what they cost to be in sync with Bill Splitter (DAN-144, extends DAN-94). A Journei plan is connected to one splitter, and each item keeps only a reference to its expense. Journei writes an expense straight into Bill Splitter (shared equally, or personal) and reads every amount live, so a change or delete in either app shows in both and there is no sync job. The rule of 2026-12-23 holds: estimates stay in Journei, real spending in Bill Splitter, and the two are labelled and never added together. Patterns for other apps: **an app calling Bill Splitter for a signed-in user needs no device id** (the entry is recorded on a server-side device named after the app, such as "Journei"), and **a call that adds an expense should send a `requestId`**, so that repeating it after a timeout does not add it twice. Agents connect the two themselves: add the expense with Bill Splitter's MCP, then pass its id to Journei's `update_trip_item`.

## 2026-12-24: Journei takes the shared "liquid glass" look

Dang asked for Journei to look like Event Manager and Bill Splitter (Journei #64). It copies Bill Splitter's tokens and `glass*` utilities, follows the system light or dark setting like Bill Splitter, and moved to Tailwind v4 so all three apps can share the same CSS. **A change to the shared tokens or glass utilities now has to be made in three `frontend/src/index.css` files**: Event Manager, Bill Splitter and Journei. Maps stay light in dark mode, because route and day colours are drawn for a light map. News is the only app still on its own look.

## 2026-12-24: The wardrobe lives in Journei, and the user's agent picks the outfits

Dang wants to record what they own, from clothes to electronics, and have an AI agent suggest what to wear on a trip by weather and scenery (DAN-143, Journei #62). It is part of Journei rather than a new app, because the suggestion needs the trip's days, places and weather, which Journei already has. Journei calls no AI itself: its MCP tool `get_outfit_context` returns the days, weather and wardrobe in one call, the agent chooses, and `upsert_outfit` saves the choice on the day. **Another app that needs what the user owns asks Journei instead of keeping its own list.**

## 2026-12-24: Maps come from OpenStreetMap services, not Google Maps

Journei's trip map never loaded in production: every Google call was refused, and the console then said Maps Platform cannot be billed to accounts in our region. Vietnam is on Google's list of prohibited territories, so a new key or project does not help. Dang chose free OpenStreetMap services over Mapbox (needs an account and key) and over hiding the map. **No app should plan on Google Maps, Places or Routes.** Details in [infra/maps.md](infra/maps.md).

## 2026-12-24: The shared MongoDB is backed up daily to Google Cloud Storage

DAN-64 (ecosystem-infra, `backup/`). One job covers every app's database, so **apps do not write their own scheduled backups**. A GitHub Actions schedule dumps `ecosystem-mongo` over SSH, restores the dump into a throwaway MongoDB to prove it works, then uploads it to a private bucket in `yolo-ecosystem` and keeps the newest 30. It runs on GitHub rather than as cron on the VPS, so the VPS (whose disk has filled up before) stores no dumps and holds no credentials that could delete the backups. GitHub signs in with Workload Identity Federation, without a key; other repos that need Google Cloud from Actions should add a provider to the same `github` pool instead of creating service account keys. A workflow that deletes production data must take its own dump first (Journei's `clear-mongodb.yml` does). Details in [infra/mongo.md](infra/mongo.md#backups).

## 2026-12-23: Journei keeps estimated costs, Bill Splitter keeps real spending

Dang asked for a trip's total cost in Journei, labelled as an estimate so it is not mistaken for money spent (DAN-67, Journei #58). Journei stores estimates per person in VND: `Place.estimatedCost`, `ScheduledActivity.travelCost` and `Plan.otherCosts` (flights). Real expenses, currencies and who owes whom stay in Bill Splitter. **Never copy one into the other or add them together**; an app that shows both labels each.

## 2026-12-23: Weather comes from Open-Meteo, not Google

Google's Weather API has no data for China, where Dang's next trip is. Journei calls Open-Meteo from the browser: no key, no account, 16 days ahead, free for non-commercial use. This is an exception to "Google, GitHub or Cloudflare first" because none of them covers the need. An app that needs weather uses Open-Meteo too, and must credit it with a link.

## 2026-12-23: Bill Splitter takes expenses in any currency and settles in VND

Dang decided that the currency chosen for a splitter is only the default for new expenses, not a rule. An expense paid in another currency (10 ¥) shows an estimate in VND from the day's rate, and the user enters the exact amount later, once the bank's conversion fees are known (DAN-111 to DAN-113, bill-splitter #33). For other apps: **`Splitter.currency` no longer says what balances are in; read `Splitter.settlementCurrency`** (VND for new splitters). `amount` is always in the settlement currency and may be an estimate (`estimated` is true). An app that needs exchange rates calls Bill Splitter's `exchangeRate(from, to)` instead of adding its own provider.

## 2026-12-23: Event Manager shows which events have a bill, asked live from Bill Splitter

Dang wants to see at a glance whether an event already has a bill. Event Manager marks those events with a green receipt on the calendar and a green "Bill" tag in the list, and the event's button turns from "Split costs" into a green "Open bill". Event Manager stores no reference: its backend asks Bill Splitter's `splittersOfEvents(eventManagerEventIds)` with the user's session token, so linking, unlinking and deleting a bill never leave a stale mark. Calls between the two apps now go both ways, and Bill Splitter's backend has its own alias on the `ecosystem` network, `http://bill-splitter-backend:4000/graphql`, which other apps should use too (Journei, DAN-94). When Bill Splitter is down, Event Manager works without the marks. Green (`--success`, `--success-soft`) means "has a bill"; orange and the dashed outline keep meaning joined and interested.

## 2026-12-23: A splitter and its event stay linked, however the splitter was made

Dang wants a bill and its event to be linked to each other. Event Manager's "Split costs" already opened the event's own splitter, but one made by an AI agent, or in Bill Splitter without picking an event, had no link, so the button created a second one. Now (bill-splitter #28, extends DAN-96) the button first offers the user's unlinked splitters with the same name or overlapping days, the admin can link or unlink an event on the edit page, and agents pass `eventId` to `create_splitter` or call `link_splitter_to_event`. Still one splitter per event, and Event Manager still stores no splitter reference. **Agents that create a splitter for an event in the calendar should always pass its id.** A pattern other apps may need: MCP requests carry no Clerk session token, so an app cannot call another app for the user from its MCP tools. Bill Splitter stores the agent's link as a request and confirms it at the user's next signed-in visit from the event, only if the splitter's admin takes part in that event.

## 2026-12-23: Personal expenses in Bill Splitter are visible only to the person who added them

Dang asked for a way to track what a trip cost one person, including things bought just for themselves, which other people must not see (DAN-135). Bill Splitter keeps them in a separate collection from the group's transactions, and no role gives access, not even admin. They belong to the account, or to the device when the name was picked without signing in, because anyone with the join link can pick any name. For other apps: the total cost of a trip for a user (e.g. a Journei trip budget) is `Splitter.mySpending`, read with that user's own session token. Never show it to other members of the trip or copy it into data they can see.

## 2026-12-23: Bill Splitter members can edit their own expenses from any device they are signed in on

Dang decided (DAN-47) that the account proves who someone is, so a member whose name is linked to their account may change or delete their own expenses from any signed-in device, and so may their AI agent. Members who are not signed in stay bound to the device an expense was added on. One limit: anyone with a join link can claim a name nobody has linked, so entries made on other devices before the claim stay bound to those devices. This replaces the part of the 2026-11-15 "AI agent" entry that said only the agent, the admin and treasurers can edit what an agent added.

## 2026-12-21: VPS SSH keeps password login alongside key login

Hardening the VPS (DAN-5): the root password was rotated and Dang added an SSH key, but Dang chose to keep password login enabled too, so SSH is not key-only. Because of that, fail2ban for sshd is required rather than optional (installed 2026-12-21). The same day ufw was enabled allowing only SSH and HTTP (Cloudflare terminates HTTPS; app ports are bound to `127.0.0.1`) and the public iperf3 server was removed, which closed DAN-5. Deploys are unaffected: they log in with the deploy key from Doppler. Status: [infra/vps-deploy.md](infra/vps-deploy.md#security).

## 2026-12-21: Every container caps its Docker logs

On 2026-12-21 every app lost its database: the VPS disk (20 GB) was full, mostly because the `ecosystem-mongo` container log had reached 6.9 GB (its healthcheck ran `mongosh` every 5 seconds and Mongo logged every connection), and Docker keeps `json-file` logs with no limit by default. Event Manager showed `getaddrinfo ENOTFOUND ecosystem-mongo`. Fix (ecosystem-infra #6): `mongod --quiet`, healthcheck every 30 seconds, and `logging: json-file` with `max-size: 10m`, `max-file: 3` on every ecosystem-infra service. **New services in any repo should set the same `logging:` block.** Troubleshooting steps: [infra/vps-deploy.md](infra/vps-deploy.md#disk-full).

## 2026-11-20: Use GitHub, Google Cloud and Cloudflare before any other third-party service

Dang does not want to depend on more third-party services. Besides GitHub, the ecosystem uses Google: Dang's Google AI Pro plan comes with monthly Google Cloud credit, and the project `yolo-ecosystem` is already set up (Clerk's Google sign-in, Gemini). Cloudflare (free plan, already used for DNS and TLS) is the third option. So when an app needs a hosted service, first use GitHub (Actions, GHCR), Google Cloud in `yolo-ecosystem`, or Cloudflare's free plan ([infra/cloudflare.md](infra/cloudflare.md)). The first case is uptime monitoring for Journei (DAN-65): a Cloud Monitoring uptime check on `/health` instead of UptimeRobot or Better Stack, because a monitor on the VPS itself cannot report the VPS going down. Details in [infra/google-cloud.md](infra/google-cloud.md).

## 2026-11-15: Bill Splitter's MCP acts as the signed-in user from an "AI agent" device

Bill Splitter's MCP server (DAN-125, bill-splitter #24) follows design-principles §6. Two choices other apps may meet again: (1) an agent acts only as the signed-in account, so names picked anonymously on a phone are not reachable over MCP; (2) since Bill Splitter binds edit rights to the device an entry was added on (DAN-47), each account gets one server-side device labelled "AI agent" whose id never leaves the server, and what the agent adds is editable by the agent, the admin and treasurers. Duplicate expenses use the same guard pattern as Event Manager's conflicts (`allowDuplicate`). API keys use the `bsk_` prefix and, like Event Manager's, cannot be minted with another app's session token.

## 2026-11-15: Every app is designed agent-first, with information-first UI and minimal forms

Dang set the design direction for every app: users mainly create and edit data through AI agents (their own, connected to our MCP servers, or bots we build), and agents also surface information (for example Event Manager checks the calendar before creating an event). The web UI focuses on showing information and quick in-place edits; buttons are few and forms show only required fields, with a toggle for optional ones. Consequences: any create or edit a form offers must also exist as an MCP tool with the same rules (deletes may stay UI only), writes that could surprise the user check first and refuse with the reason, and Bill Splitter's liquid-glass look stays the visual baseline. Full guide and per-app gaps: [design-principles.md](design-principles.md).

## 2026-11-12: A static homepage on the root domain lists every app

Dang asked for a homepage at `https://dantepham.site` that shows all ecosystem apps. It is a static page (Dang chose no Clerk on it: sessions are already shared across subdomains) in `ecosystem-infra` (`home/`, ecosystem-infra #4), with the same "liquid glass" look as Bill Splitter. Any unknown path on the root domain shows the app list, so a sign-in redirect that lands there is never a dead end. **When an app is added, add a card to `home/site/index.html`.** Host ports now: Event Manager 8080, Journei 8081, News 8082, Bill Splitter 8083, core-users 8084, homepage 8085.

## 2026-11-12: Every app signs in on its own domain, never on the Account Portal

After signing in, Dang landed on `https://dantepham.site`, which had no site. The shared Clerk app's Account Portal (`accounts.dantepham.site`) sends people to the Clerk Home URL (the root domain) whenever it has no usable redirect, and one instance-wide fallback cannot point back to four different apps. Rule: every app sets `signInUrl="/sign-in"`, `signUpUrl="/sign-up"`, `signInFallbackRedirectUrl="/"` and `signUpFallbackRedirectUrl="/"` on `ClerkProvider` and serves Clerk's `<SignIn>` / `<SignUp>` on those routes (modal buttons are fine; the routes catch steps that need a full page). Event Manager and Journei already did; News (news #9) and Bill Splitter (bill-splitter #22) were changed. The Account Portal is only used by Clerk's OAuth consent for MCP connectors and by direct visits. See [infra/clerk.md](infra/clerk.md).

## 2026-11-12: Bill Splitter gets a "liquid glass" look on top of the shared theme

Dang asked for Bill Splitter to follow the trending "liquid glass" style (bill-splitter #23). The shared palette and token names stay the same (see the 2026-11-10 entry); what changes is the surface style: translucent, blurred panes (`glass`, `glass-strong`, `glass-thumb`, `glass-primary` utilities in Bill Splitter's `frontend/src/index.css`) over a soft fixed backdrop of orange, violet and teal light, capsule buttons and `rounded-3xl` cards. `--card`, `--muted`, `--accent`, `--border`, `--input` and `--primary-soft` are translucent there. Text must keep the contrast of the solid theme: dialogs and bars use the more opaque glass, and browsers without `backdrop-filter` or with `prefers-reduced-transparency` get solid panes. Another app that wants the same look copies those utilities and token values rather than inventing new ones. Event Manager adopted it on 2026-11-15 (DAN-123): same utilities and values in its `frontend/src/index.css`, keeping its dark-by-default theme; the calendar sits in one large glass pane under a `glass-strong` header. Since 2026-12-23 (DAN-136) Event Manager keeps backdrop blur only on open dialogs and sheets (`glass-popup`): stacked blurred panes made hover and scroll drop far below 60 fps. Bill Splitter does the same since 2026-12-23, and any app copying the look should too. In Bill Splitter `glass-strong` is fully opaque, because on a phone content scrolls under its bars and tabs.

## 2026-11-12: Disabled controls always explain why, on hover and on tap

Dang could not tell why Bill Splitter's "Make treasurer" button was disabled, and the `title` hint never shows on a phone. Rule for every app: a control disabled for a reason the user can act on shows that reason in a tooltip, on hover with a mouse, on tap on a touch screen, and on keyboard focus. Details and the reference component in [ui-guidelines.md](ui-guidelines.md) (bill-splitter #19).

## 2026-11-12: One Google Cloud project for the ecosystem; Gemini for receipt OCR

Bill Splitter's receipt scan (DAN-116) is the first external AI API in the ecosystem. Dang chose Gemini Flash over Claude API and Tesseract.js because his Google AI Pro plan comes with monthly Google Cloud credits. It runs in the existing project `yolo-ecosystem` (already used for Clerk's Google sign-in) instead of a new project per app, on the paid tier so user data is not used for training, behind a spend-cap budget. Each app gets its own restricted key in its own Doppler project. Details in [infra/google-cloud.md](infra/google-cloud.md).

## 2026-11-10: Ecosystem apps share Event Manager's theme

Dang asked for Bill Splitter's redesign (bill-splitter #14) to use Event Manager's main color. Event Manager's palette is now the shared look for every app: orange primary `oklch(0.60 0.19 45)` (`oklch(0.68 0.19 45)` in dark mode), violet-tinted neutrals (hue 275) and the Geist font. The tokens use shadcn-style names (`--primary`, `--background`, `--muted-foreground`, ...), so a component looks the same in every app. Source of truth: `frontend/src/index.css` in Event Manager. Bill Splitter copies those values and follows the system light or dark setting, while Event Manager defaults to dark. Journei adopted it on 2026-12-24; News keeps its current colors until someone redesigns it; a redesign should start from these tokens.

## 2026-10-26: Bill Splitter creates splitters from Event Manager events; attendees become linked members

DAN-96 (bill-splitter #8, EventManager #33), the second data-sharing flow. Two entry points: Bill Splitter's create form lists the user's Event Manager events and copies one's title, description, dates and attendees; and Event Manager's "Split costs" button (Dang's ask: it creates the splitter right away if there is none) links to `https://bills.dantepham.site/events/<id>`, where Bill Splitter's `splitterForEvent` opens the event's splitter or creates it with everyone who JOINED as linked members. **One splitter per event** (unique index on `linkedEvent`); an attendee who is not in an existing splitter is told to ask its admin. It follows the cross-app rules below: Bill Splitter's backend reads Event Manager's existing `getEvents` / `getEvent` with the user's session token (no Event Manager change), stores only `Splitter.linkedEvent { app: "event-manager", id }`, and does not keep the copy in sync. Attendees the admin keeps become members with `Member.userId` = their Clerk id, so the splitter is in their list when they sign in; Bill Splitter re-reads the event and refuses any Clerk id that is not an attendee, so a client cannot push a splitter into a stranger's list. Event Manager stores nothing (DAN-96's "store the link on the event" item was dropped): the reference lives only on the splitter, so Event Manager needs no write API from another app and its button is a plain link.

## 2026-10-26: Apps call each other server to server with the user's session token

DAN-95 (EventManager #32, Journei #54), the first data-sharing flow. Journei's backend calls Event Manager's GraphQL with the user's own Clerk session token, forwarded from the browser request, so Event Manager does its own ownership checks and no service account or shared secret exists. Rules for every cross-app call:

- Every app trusts every ecosystem app: each app's `CLERK_AUTHORIZED_PARTIES` is `${shared.prd.CLERK_AUTHORIZED_PARTIES}`, one list of the real app origins in Doppler `shared/prd` (Dang's choice, 2026-10-26). A new app is added to that list once. No `*.dantepham.site` wildcard: a forgotten subdomain left pointing at a deleted service could be taken over.
- Risk accepted: an XSS bug in one app lets its token reach the other apps. To limit that, a callee gives tokens from another app (`azp` other than its own origin) only what cross-app flows need, never anything that outlives the session: API keys, share links and settings stay own-app only (Event Manager: `requireOwnApp`). Each app adds the same check when it starts taking calls from other apps.
- Calls stay on the shared `ecosystem` Docker network: the callee's backend gets a network alias `<app>-backend` (Event Manager: `event-manager-backend:4000`), because every stack has a service named `backend`.
- The caller stores only an `{ app, id }` reference (Journei: `ScheduledActivity.calendarEvent`), and a failed call never fails the caller's own change; the user can retry ("Sync now").
- MCP requests carry Clerk OAuth access tokens, which the other apps' GraphQL does not accept, so agent-made changes are synced later from the browser.

DAN-94 (Journei → Bill Splitter) waits for Bill Splitter's own create-splitter feature (DAN-35); it will follow the same rules.

## 2026-10-26: Every app reads users from `core.users`; no app has its own user table

DAN-93 (Journei #53, bill-splitter #6). Journei dropped its `users` collection: plans reference their owner by `clerkId`, moved on startup by email match in `core.users`, with a one-time dump in `backups/pre-dan-93.archive`. Bill Splitter never had a user table and now reads email, name and avatar from `core.users` too. Both use the same Clerk API fallback as Event Manager. Looking people up by email in `core.users` (for invites) exists only as an internal helper in each app: it is not exposed through any API until an invite feature needs it, because an open email lookup lets anyone probe who has an account.

## 2026-10-25: Event Manager has no user table; it reads `core.users`

DAN-92 (EventManager PRs #30, #31). Users are referenced by `clerkId` everywhere in Event Manager's database; identity comes from `core.users`, read-only. App-specific per-user data stays in the app's own database keyed by `clerkId` (Event Manager: `usersettings`). If `core.users` does not have a user yet (webhook delay on first sign-up), the app asks the Clerk API instead and never writes `core`. This is the pattern for Journei and Bill Splitter (DAN-93).

## 2026-10-25: `core.users` is written only by a small core-users service

DAN-91 (ecosystem-infra PR #2). Dang chose a dedicated service over putting the webhook in Event Manager's backend, so no app needs write access to `core` and user sync does not depend on any one app being up. The service lives in `ecosystem-infra` (`core/`), receives Clerk webhooks at `https://core.dantepham.site/webhooks/clerk`, and is the only Mongo user (`core`) that can write the `core` database. A full sync from the Clerk API runs on every deploy, which is both the backfill and the fix for missed webhooks. Apps read `core.users` by `clerkId` (DAN-92, DAN-93). Details in [infra/core-users.md](infra/core-users.md).

## 2026-10-25: One shared MongoDB instance, one database per app

DAN-90. Dang asked whether to normalize everything into a single database; the answer was no. One instance (`ecosystem-mongo`, repo `ecosystem-infra`, `/opt/ecosystem-mongo`) with authentication, but each app keeps its own database and its own Mongo user that can only write that database (plus read `core`). Reasons: a bug in one app cannot touch another app's data, schemas change independently, and backups and removals stay per app. Only user identity is shared (`core.users`, DAN-91); everything else still goes through APIs. Infrastructure code lives in the new private repo `ecosystem-infra`, not in this public repo. Only Event Manager's data was migrated. Details in [infra/mongo.md](infra/mongo.md).

## 2026-10-25: News is live with optional sign-in on the shared Clerk app

DAN-86 done (news PRs #5 and #6). Dang chose optional sign-in: the feed stays public, and sign-in only identifies the person (`me { clerkId }`) for future per-person features. No user table. First deploy of News: `news.dantepham.site`, `/opt/news`, host port 8082. Host ports on the VPS: Event Manager 8080, Journei 8081, News 8082, Bill Splitter 8083.

## 2026-10-25: GitHub keeps only DOPPLER_TOKEN; deploy secrets live in Doppler

GitHub never shows a secret's value again, so Dang could not copy deploy secrets from one repo to another. Every app's workflows now read `VPS_HOST`, `VPS_USERNAME` and `VPS_SSH_KEY` from Doppler (one copy in `shared/prd`, referenced by each app's `prd`), masked in the logs. GHCR push and the VPS pull use the job's own `GITHUB_TOKEN`, so the `GH_PAT` / `GHCR_PAT` personal access tokens go away. A new deploy SSH key replaces the old ones. PRs: EventManager #28, Journei #50, news #5, bill-splitter #4.

## 2026-10-25: Event Manager is on the shared Clerk app

DAN-100 done (EventManager PR #27). Existing users were relinked by email on their first sign-in, so no user import was needed. Doppler `event-manager/prd` references `${shared.prd.CLERK_*}` and keeps its own `CLERK_AUTHORIZED_PARTIES`, so session tokens from other apps are refused. MCP OAuth needs CIMD and DCR turned on in Clerk (see [infra/clerk.md](infra/clerk.md)); OAuth connectors had to reconnect, API keys kept working. Both apps with users (Event Manager, Journei) now share one Clerk app and one session.

## 2026-10-24: Shared Clerk app `yolo-ecosystem` is live; only production keys are stored

DAN-82 done. Production instance on `dantepham.site` with the allowed-subdomains list on. Only production keys go into Doppler `shared/prd`, because there is no dev environment. A new app's subdomain must be added to Clerk's allowed subdomains and to `CLERK_AUTHORIZED_PARTIES`. Details in [infra/clerk.md](infra/clerk.md).

## 2026-10-23: This repo is written in English

Files, commits and PRs in this repo use English; chat with Dang stays in Vietnamese.

## 2026-10-23: The `ecosystem-knowledge` repo is how projects share knowledge

Each Claude project has its own memory and does not sync with the others. This repo is added to every project (Ecosystem, Event Manager, Journei), and each project's instructions say to read it before working and to record decisions that affect other apps. Work items stay in Linear.

## 2026-10-22: Production is the only environment

Mock mode will be removed (DAN-108). No dev or staging environment and no `.env` on dev machines; changes are verified on the live site after deploy. Doppler keeps only the `prd` environment. See [workflow.md](workflow.md).

## 2026-10-22: Keep the Doppler layout with cross-project references

Dang verified that `${shared.prd.X}` works on the free plan, so the design stays: a `shared` project plus one project per app. Accepted risk: Doppler may block this feature (its docs list it as paid). The fallback is in [infra/doppler.md](infra/doppler.md).

## 2026-10-22: Journei uses the shared Clerk app, not its own

Journei's code already uses Clerk but has no Clerk app or keys. Journei waits for the shared Clerk app (DAN-82) and reads its keys from the Doppler `shared` project.

## 2026-10-22: Event Manager uses Clerk's Development instance in production

Deliberate choice (`pk_test_` / `sk_test_`); no Production instance is planned for Event Manager's old Clerk app. Event Manager will move to the shared Clerk app (DAN-100).

## 2026-10-12: Create a NEW Clerk application for the whole ecosystem

Replaces the original proposal (reuse Event Manager's Clerk app) to avoid confusion later. Its Production instance is tied to the root domain `dantepham.site` so SSO works across all subdomains. Event Manager must migrate too (DAN-100).

## 2026-10-12: Centralize secrets in Doppler

Done before Clerk (DAN-99 blocks DAN-82). DAN-99 was completed on 2026-10-22.

## 2026-10-12: Shared architecture

- The Clerk user ID is the shared identity; no app manages sign-in on its own.
- One thin user table, `core.users`, synced by a Clerk webhook, replaces each app's own User table.
- Data is shared through APIs (the other app's GraphQL, called with the user's Clerk token), never by reading another app's database. Only `core.users` is shared data.
- Cross-app links are stored as `{ app, id }` references, not copies.

Source: the feasibility report of 2026-10-12. Details in [architecture.md](architecture.md).
