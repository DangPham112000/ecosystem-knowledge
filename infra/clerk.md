# Clerk

_Updated 2026-12-24._

## Shared Clerk application

Created and set up in [DAN-82](https://linear.app/dangphamworkspace/issue/DAN-82/clerk-tao-clerk-application-moi-cho-he-sinh-thai) (done 2026-10-24).

- Clerk app **`yolo-ecosystem`**, Hobby (free) plan. Sign-in with Email and Google.
- Production instance on the root domain `dantepham.site`: Frontend API `clerk.dantepham.site`, Account Portal `accounts.dantepham.site`. The session cookie lives on the root domain, so every subdomain shares one session (no satellite domains, which are paid).
- DNS (Cloudflare): five CNAMEs from Clerk's Domains page (`clerk`, `accounts`, `clkmail`, `clk._domainkey`, `clk2._domainkey`). They **must stay "DNS only"** (not proxied), or verification and SSL break. Clerk issues SSL itself.
- Google sign-in uses custom OAuth credentials from the Google Cloud project `yolo-ecosystem` ([google-cloud.md](google-cloud.md); External, published; only email/profile scopes, so no Google review). Its consent screen points to `https://events.dantepham.site` and `https://events.dantepham.site/privacy` (the page is DAN-109).
- **Allowed subdomains** (Clerk → Domains) is on: `events`, `journei`, `bills`, `news`, `accounts` under `dantepham.site`.
- Keys: only the production keys are stored, in Doppler `shared/prd` (`CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_AUTHORIZED_PARTIES`). Apps reference them as `${shared.prd.CLERK_SECRET_KEY}` etc. Development keys are not stored, since there is no dev environment.
- OAuth applications → Settings (for MCP sign-in, enabled 2026-10-25): **Publish CIMD support** on with client admission "Any compatible CIMD client", **Publish DCR support** on (Clerk marks it deprecated, still needed for older clients), allowed and default scopes `email`, `profile`, `offline_access`.
- **Each MCP server's `/.well-known/oauth-protected-resource` metadata must list `scopes_supported: ['profile', 'email']`** (2026-12-24). Journei's did not, and Clerk refused the sign-in when Dang added it as a claude.ai connector; after Journei #59 added it, the same connector connected. The missing scopes are the inferred cause (Event Manager and Bill Splitter already had them), not one read from Clerk's logs.
- **Each MCP server should also serve `/.well-known/oauth-authorization-server`** (2026-12-24): a copy of Clerk's metadata, as JSON, with an nginx `location` for it, because Google documents that Gemini looks there. Journei answered with its web page (status 200) until Journei #66. Journei's copy lists only the scopes this Clerk app grants (`profile`, `email`, `offline_access`), because Clerk's own list has more.
- **Connect Gemini to an MCP server on the web, not in the Gemini Windows app** (2026-12-24): the Windows app showed "Access restricted: Access is not provisioned for this application" for Journei, before and after #66, while adding the same URL at gemini.google.com (Settings → Connected Apps → Add a custom app) worked. [Google's help](https://support.google.com/gemini/answer/17209137) says custom apps are connected in the web app only. That screen is not a Clerk scope error. The web was not tried before #66, so it is unknown whether Gemini needed that fix.
- Webhooks: one endpoint, `https://core.dantepham.site/webhooks/clerk`, events `user.created/updated/deleted`, feeding `core.users` (DAN-91, see [core-users.md](core-users.md)). Its signing secret is `CLERK_WEBHOOK_SIGNING_SECRET` in Doppler `ecosystem-infra/prd`.
- Hobby limits (checked 2026-10-24): 50,000 monthly retained users per app, shared by the whole ecosystem; up to 3 social providers.

- **Redirects after sign-in (2026-11-12):** the Account Portal falls back to the Clerk Home URL `https://dantepham.site` when it has no `redirect_url`. So apps never send users there: each app's `ClerkProvider` sets `signInUrl="/sign-in"`, `signUpUrl="/sign-up"` and both fallback redirect URLs to `/`, and the app serves `<SignIn routing="path">` / `<SignUp routing="path">` on those routes. Clerk Dashboard → Account Portal → Redirects should point the portal's fallbacks at a real page (see decisions.md).

**Adding a new app or subdomain:** give it in-app `/sign-in` and `/sign-up` routes as above, add it to Allowed subdomains (the `core` webhook subdomain is not a sign-in origin and needs neither) in Clerk **and** to `CLERK_AUTHORIZED_PARTIES` in Doppler `shared/prd`, then redeploy the apps. Every app's own `CLERK_AUTHORIZED_PARTIES` is `${shared.prd.CLERK_AUTHORIZED_PARTIES}` (since 2026-10-26), so all apps accept each other's session tokens; see decisions.md.

## Current state per app

| App | Clerk |
| --- | --- |
| Event Manager | On the shared app since 2026-10-25 (DAN-100, EventManager PR #27). Existing users were relinked by email on first sign-in. Clerk OAuth for MCP; connectors had to reconnect. The old Clerk app is no longer used and can be deleted. |
| Journei | On the shared app since 2026-10-24 (DAN-85), first app to use it. Clerk OAuth for MCP. |
| Bill Splitter | On the shared app since 2026-10-25 (DAN-84, bill-splitter PR #4), optional sign-in. Anonymous members still allowed; `clerkId` in the GraphQL context. |
| News | On the shared app since 2026-10-25 (DAN-86, news PR #5). Optional sign-in, feed public, no user table (`me { clerkId }`). Agents/MCP still use `nwk_...` API keys. |

## Common environment variables

- Backend: `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY` (OAuth discovery for MCP), `CLERK_AUTHORIZED_PARTIES` (comma-separated origins).
- Frontend (build time): `VITE_CLERK_PUBLISHABLE_KEY`, set in Doppler as `${CLERK_PUBLISHABLE_KEY}`.
