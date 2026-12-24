# UI guidelines

Rules every app's UI follows. The overall direction (agent-first, information-first, minimal forms) is in [design-principles.md](design-principles.md). Shared look (colors, tokens, font): see the 2026-11-10 theme entry in [decisions.md](decisions.md). Bill Splitter's "liquid glass" surface style, for an app that wants it: the 2026-11-12 entry there.

## Disabled controls say why

_Decided on 2026-11-12 (Dang, from Bill Splitter's "Make treasurer" button)._

A button, input or other control that is disabled because of something the user can understand or fix always explains why, in a tooltip:

- **Desktop:** shown on mouse hover.
- **Phone / touch:** shown when the user taps the disabled control. It closes on a second tap, a tap elsewhere, scrolling, or after about 4 seconds.
- **Keyboard:** shown on keyboard focus, closed with Escape.

How to write the reason:

- One or two short sentences: what is missing and what to do, e.g. "Lan hasn't linked an account yet. They can become treasurer after joining with the invite link while signed in."
- Use the person's or item's name when there is one.

Exceptions: no tooltip is needed while a control is only busy and its label already says so ("Saving…", "Loading…"), or when visible text right next to it already gives the same reason. A plain `title` attribute is not enough: it never shows on touch screens.

Implementation notes:

- A disabled `<button>` receives no pointer events, so wrap it in an element that takes hover and tap, and give the child `pointer-events: none`. Make the wrapper focusable and link the tooltip with `aria-describedby`.
- Keep the tooltip inside the screen (clamp to the viewport edges, flip below when there is no room above).
- Inside a dialog, render the tooltip in `document.body` (`createPortal`): a dialog with a transform or `backdrop-filter` makes `position: fixed` relative to itself, so the tooltip lands in the wrong place or is cut off. Journei's copy of `DisabledReason` does this.
- Reference implementation: `DisabledReason` in Bill Splitter (`frontend/src/components/DisabledReason.tsx`, bill-splitter #19). Copy it rather than inventing a new pattern. Apps on shadcn/Base UI (Journei) can build the same behaviour on their Tooltip/Popover primitives as long as tap works.

## Opens like an app from the iPhone Home Screen

_Added on 2026-12-23 (Dang: a pinned Event Manager looked like an app, a pinned Bill Splitter like a Safari page)._

- A web manifest with `display: standalone`, `start_url: /` and `scope: /` instead of `apple-mobile-web-app-capable` (2026-12-24). With only the tag, opening another page of Bill Splitter showed Safari's bars, because iOS had no scope to tell which pages belong to the app. Event Manager still uses the tag.
- `index.html` also has `apple-mobile-web-app-title`, an opaque 180×180 `apple-touch-icon` PNG and `viewport-fit=cover`. iOS reads them when the icon is added, so people must remove and add the icon again after a change.
- nginx answers a missing static file (`.png`, `.js`, …) with 404, never with the `index.html` fallback. Cloudflare caches those extensions for hours, so a request made before a new icon is deployed leaves HTML cached under the icon's URL. If that has happened, give the icon a new file name (Event Manager DAN-140, `nginx/default.conf`). On 2026-12-23 Bill Splitter and News still fell back to `index.html`.
- Status bar style: `default` for an app that follows light and dark mode. `black-translucent` always writes white text, so it only suits an app that is always dark.
- With `black-translucent`, iOS opens the app one status bar short and leaves an empty strip at the bottom that nothing can draw in. A page sized with `100dvh` or `100%` stays that way. In the Home Screen app only, set `html` and `body` to `height: 100vh`, and iOS grows the app to the full screen; keep `dvh` in a browser tab. Confirmed on an iPhone 11 Pro with iOS 18.3 (Event Manager DAN-141: `home-screen-app` in `frontend/index.html` and `frontend/src/index.css`).
- Anything fixed to the top or bottom leaves room with `env(safe-area-inset-*)`.
- The app has its own storage. Since iOS 17.2 iOS copies Safari's cookies into it once, when it is added; localStorage is never copied. State that must carry over belongs in a cookie (Bill Splitter's `bs_device`).
- Links from a chat open in Safari, never in the app. Links from the app to other sites open Safari with `openInSafari` (Event Manager `frontend/src/lib/openInSafari.ts`, DAN-139).
- There is no reload button: offer pull to refresh, but never on a form being typed in, and keep the page still when there is nothing to scroll. Reference: `PullToRefresh`, `refreshApp` and `lockPageBounce` in Event Manager (DAN-138; panes scroll) and Bill Splitter (the page scrolls). An app with fields edited in place holds back the reload for a new version while one has unsaved text (`refreshApp` in Journei).
- iOS cannot open one Home Screen app from another: a link from Event Manager to Bill Splitter opens in Event Manager's Safari view.
- A full screen button on a map (MapLibre) has no real full screen on an iPhone: the map only grows over the page, so lift it above a sticky header, or the button that closes it is hidden (Journei `ItineraryView`). A pull on a map must move the map, not refresh.
- Status on 2026-12-24: Event Manager, Bill Splitter and Journei; News not checked.
