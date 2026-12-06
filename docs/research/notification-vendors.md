# Research: third-party in-app notification vendors for Cadence

**Question:** Which third-party vendors offering an in-app inbox/feed fit Cadence? Cadence is a React Router 8.3 framework-mode SSR app on React 19.2, with Drizzle and SQLite. Users are integer DB ids held in a server session, and the DevUI panel switches users in place. The app needs in-app notifications only, at small scale: a few hundred to low thousands of users and low thousands of notifications per month.

**Accessed:** 2026-12-06. Every pricing figure below is what the page said on this date. Pricing pages change often.

**Method:** Claims come from vendor pricing pages, vendor docs, official GitHub repos and licence files, and npm registry metadata (`npm view`, plus static reading of the published tarballs). No vendor package was executed. A runtime SSR import test was not run, so the SSR notes come from the docs plus static reading of the published `dist`/`src`.

This document does not pick a vendor. That decision is left for a later grilling.

---

## Summary

- **Five vendors offer a real in-app inbox with a permanent free tier:** Knock, Novu, Courier, MagicBell and SuprSend. All five free tiers are self-serve and need no credit card or trial. All five SDKs accept React 19 at the top level.
- **Capacity at Cadence's scale:**
  - Knock, Novu, Courier and SuprSend each allow about **10,000 messages/runs per month** on free. That covers Cadence comfortably.
  - **MagicBell allows only 1,000 deliveries per month** and counts each channel separately, which is tight for "low thousands".
- **Branding:** Knock, Novu and SuprSend free tiers show vendor branding in the inbox UI. Removing it needs a paid plan.
- **Retention:** Novu's free tier keeps inbox messages for only **30 days**.
- **Courier:** its pricing page does not list the Inbox among free-plan features. Only the FAQ and a first-party blog imply it is included.
- **Self-hosting:** only Novu is open source and self-hostable (MIT core, with proprietary enterprise packages). The other platforms are SaaS-only. Their client SDKs are MIT, except MagicBell's, which uses a restrictive proprietary licence.
- **Dropped:**
  - **Engagespot:** the marketing and pricing site returns 404, the docs root is empty, and the SDKs are stale.
  - **Stream Activity Feeds:** it offers feed infrastructure plus hooks but no prebuilt inbox, so it is not a vendor-delivered inbox.
  - **Brevo:** not investigated in depth. It is an email/marketing platform with no in-app inbox product found in its own materials, so it is out of scope.

---

## Comparison table

| Vendor | 1. Free tier (as of 2026-12-06) | 2. React inbox and SSR / React 19 | 3. Node SDK trigger | 4. Identity and client auth | 5. Real-time and states | 6. UI customisability | 7. Adding email later | 8. Open source / self-host |
|---|---|---|---|---|---|---|---|---|
| **Knock** | 10,000 messages/mo, unlimited seats and environments. Feed retention: "No limit". Logs kept 30 days. Knock branding cannot be removed on free. Described as "for evaluation or small-scale deployments". Next tier is **$250/mo**. | `@knocklabs/react` 0.15.1. Peers: react `^17\|\|^18\|\|^19`, with `next` and `@tanstack/react-router` as optional peers. Entry file starts with `"use client"`. No React Router-specific adapter (only Next and TanStack). | `@knocklabs/node` 1.41.1 (Apache-2.0): `client.workflows.trigger('key', { recipients: ['42'], data })`. Recipients can be identified inline. | String user id (≤256 chars, no `/` or `#`, immutable). Public key + user id. "Enhanced security" requires an RS256 JWT minted server-side (`signUserToken`). Provider re-authenticates in place when the user id changes and remounts the feed subtree. | WebSocket. States: seen, read, interacted, archived. Unread and seen counts. | Prebuilt popover/feed components, `renderItem`/`renderHeader`, headless hooks in `@knocklabs/react-core`. | Same workflow, add an email step. Needs your own provider (Resend, Postmark, SES and others). Knock's built-in email is "testing only". | SaaS only. SDKs MIT. |
| **Novu** | 10,000 workflow runs/mo, **5 workflows**, **3 team members**, 2 environments (Dev and Prod), unlimited subscribers. **Inbox feed retention 30 days**. Activity log kept 24 hours. "Remove Novu branding" is paid. Pro is **$30/mo**. | `@novu/react` 3.21.1. Peers: react `^18\|\|^19`. The package has a dedicated **server export**: in non-browser environments `<Inbox/>` renders a stub, so it is SSR-safe by construction. | `@novu/api` 3.21.0: `novu.trigger({ workflowId, to: { subscriberId: '42' }, payload })`. Subscribers are auto-created on trigger. | Any unique string `subscriberId`. Public `applicationIdentifier` + `subscriberId`. HMAC-SHA256 `subscriberHash` computed server-side with the secret key; required once enabled. Provider builds a new client when the subscriber or hash changes. | WebSocket. States: read, seen, archived, snoozed. | Prebuilt `<Inbox/>` with appearance theming (variables, elements, CSS). Headless hooks such as `useNotifications`. | Same workflow, add an email step. Email is listed as a free-tier channel. | **MIT core** plus proprietary `enterprise/packages`. Self-hostable Community edition, with some cloud-only features. |
| **Courier** | 10,000 sends/mo. One send is one template to one recipient, whatever the number of channels. Test environments count too. Inbox is **not listed** in the plan features; the FAQ only implies it. Above 10k you pay $0.005 per send **including the first 10k**. Retention and branding not stated. | `@trycourier/courier-react` 9.3.7. Peers: react `>=18`. Docs say components "render client-side only". Built on web components, with an `HTMLElement` guard for Node. | `@trycourier/courier` 10.4.3 (Apache-2.0): `client.send.message({ message: { to: { user_id: '42' }, template, data } })`. No pre-created profile needed. | String `user_id`. Client uses a **JWT minted server-side** via `POST /auth/issue-token` with scope `user_id:42 inbox:read:messages inbox:write:events`. `courier.shared.signIn({ userId, jwt })`, plus `signOut`. Tokens are not refreshed by the SDK. | WebSocket via `inbox.listenForUpdates()`. States: read, opened, archived. | Prebuilt `CourierInbox`/popup/toast with themes and custom renderers. Headless `useCourier()`. | Strongest multichannel story. The same send routes to email once a provider is configured. | SaaS only. Web SDK MIT. |
| **MagicBell** | **1,000 deliveries/mo**, counted per channel. Unlimited users and seats, 1 project. Retention, branding and production use not stated. Next tier is **$249/mo**. | `@magicbell/react` 1.14.0 (new API) declares **no `peerDependencies` and no licence field**. Source files carry `"use client"`. The legacy `@magicbell/magicbell-react` needs react `>=18.3.1`. SSR not documented. | `magicbell-js` 2.0.1 project client: `client.broadcasts.createBroadcast(...)` with recipients by `external_id`. | `external_id` or email. Client needs an **HS256 user JWT** signed with the project secret, carrying `user_external_id` and `api_key`. Provider takes a `token` prop. | WebSocket (depends on `reconnecting-websocket`). States: read and unread are documented; archived is not. | Prebuilt `Inbox`/`FloatingInbox` with CSS variables, `ItemComponent`, `unstyled`. No headless hooks documented in the new package. | Channels such as email (SES and others) exist. Each channel counts as a separate delivery. | **Proprietary SDK licence** (no commercial use, no benchmarking, no removing branding). SaaS only. |
| **SuprSend** | 10,000 notifications/mo on every channel. Unlimited team members. Logs kept 30 days, and **inbox retention matches log retention**. **SuprSend branding in the inbox on free.** Not hard-stopped on overage. Entry paid plan (Essentials) is **$100/mo**. | `@suprsend/react` 1.6.0. Peers: react `>=16.8`. **But its transitive deps `react-popper` 2.3.0 and `react-timeago` 7.2.0 declare peers that exclude React 19** (npm `ERESOLVE` warnings on install). SSR not documented. | `@suprsend/node-sdk` 1.15.1 (MIT): `supr_client.workflows.trigger(new WorkflowTriggerRequest({ workflow, recipients: [{ distinct_id: '42' }], data }))`. Recipients can be inline. | String `distinct_id`. Public key + `distinctId`. Enhanced security uses an **ES256 JWT** signed server-side. Provider props `userToken` and `refreshUserToken`. Changing or nulling `distinctId` re-identifies or logs out. | Socket with a reachability status. States: seen, read, unread, archived. | Prebuilt `Inbox` with many render props, plus headless `useFeedData`/`useFeedClient`. | Same workflow, add an email channel. | SaaS. SDKs MIT. |
| ~~Engagespot~~ | Pricing page **404** on 2026-12-06. Figures only on third-party aggregators. | `@engagespot/react-component` 3.0.1, last published May 2025. | `@engagespot/node` 1.7.0. Repo last pushed May 2023. | n/a | n/a | n/a | n/a | SDKs MIT. **Dropped:** the primary sources cannot be verified. |
| ~~Stream Activity Feeds~~ | "Build" plan free (5,000 activities, 125k API calls). Separate "Free for Maker" programme (<5 staff, <$10k MRR). | `@stream-io/feeds-react-sdk` documents hooks and state, not a prebuilt inbox UI. | n/a | n/a | Notification feed type with mark-read. | You build the UI. | No email. | **Dropped:** not a vendor-delivered inbox. |

---

## Per-vendor notes

### Knock

**Free tier**
- The free ("Developer") tier gives up to 10,000 messages/month, unlimited team members, unlimited environments, unlimited feeds per recipient, and the Feed API ([knock.app/pricing](https://knock.app/pricing)).
- Feed retention is "No limit, but can be configured", and logs are kept 30 days ([knock.app/pricing](https://knock.app/pricing)).
- "Remove Knock branding" is marked No on free ([knock.app/pricing](https://knock.app/pricing)).
- The plan is described "For evaluation or small-scale deployments" ([knock.app/pricing](https://knock.app/pricing)).
- The next tier, Starter, is $250/month plus usage ([knock.app/pricing](https://knock.app/pricing)).

**Branding**
- The published `NotificationFeed` component renders a "Powered by Knock" link when the account setting `settings.features.branding_required` is true. Source: `@knocklabs/react` 0.15.1 `dist/esm/modules/feed/components/NotificationFeed/NotificationFeed.mjs` ([npm](https://www.npmjs.com/package/@knocklabs/react), [GitHub](https://github.com/knocklabs/javascript/tree/main/packages/react)).

**React and SSR**
- Peer ranges are react/react-dom `^17 || ^18 || ^19`, plus optional `next` and `@tanstack/react-router` peers. The package also ships `./next` and `./tanstack` sub-exports but no React Router-specific one (`npm view @knocklabs/react peerDependencies peerDependenciesMeta exports`).
- The ESM entry `dist/esm/index.mjs` begins with `"use client"`.
- Setup is `KnockProvider` (apiKey + `user={{ id }}`), then `KnockFeedProvider` (feedId), then `NotificationIconButton` with `NotificationFeedPopover`, or `NotificationFeed` directly. Import `@knocklabs/react/dist/index.css` ([docs.knock.app/in-app-ui/react/feed](https://docs.knock.app/in-app-ui/react/feed)).
- The docs do not mention SSR ([docs.knock.app/in-app-ui/react/feed](https://docs.knock.app/in-app-ui/react/feed)).

**Server trigger**
- Example: `client.workflows.trigger('dinosaurs-loose', { recipients: ['dnedry'], data: {...} })` ([knock-node README](https://github.com/knocklabs/knock-node)).
- You can pass a full Recipient object to `recipients`/`actor`. Knock then guarantees the recipient is "identified **before** the workflow is triggered" ([docs.knock.app/send-notifications/triggering-workflows/api](https://docs.knock.app/send-notifications/triggering-workflows/api)).

**Identity**
- The user id is your internal identifier, ≤256 characters, cannot contain `/` or `#`, and cannot be changed once set ([docs.knock.app/concepts/users](https://docs.knock.app/concepts/users)).
- Without enhanced security, the public key + user id is enough, "so anyone with the public key can act as any user". With enhanced security on, requests need an RS256 JWT whose `sub` is the user id, signed with the signing key. The docs recommend enabling it before release ([docs.knock.app/in-app-ui/security-and-authentication](https://docs.knock.app/in-app-ui/security-and-authentication)).
- `signUserToken` defaults to a 3600 s expiry, and the client offers an `onUserTokenExpiring` callback ([docs.knock.app/in-app-ui/security-and-authentication](https://docs.knock.app/in-app-ui/security-and-authentication)).
- Import path differs between sources. The docs say `@knocklabs/node/lib/tokenSigner`; the v1 README imports `signUserToken` from `@knocklabs/node` directly ([knock-node README](https://github.com/knocklabs/knock-node)).

**User switching**
- `KnockProvider` accepts `userToken`, `onUserTokenExpiring`, and an `enabled` flag. `enabled` keeps the client idle until both id and token are ready ([react-core KnockProvider.tsx](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/context/KnockProvider.tsx)).
- When the user id or token changes, the hook "reauthenticate[s] in place", and "A userId change still remounts the feed subtree downstream because `feedProviderKey` includes the userId" ([useAuthenticatedKnockClient.ts](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/hooks/useAuthenticatedKnockClient.ts)).
- This suits DevUI's instant switching. Pass `String(user.id)` and a loader-minted token.

**Real-time and states**
- Real-time is over a websocket. States are seen, read, interacted and archived, with unread and seen counts ([docs.knock.app/in-app-ui/feeds/overview](https://docs.knock.app/in-app-ui/feeds/overview)).
- By default the popover marks all items seen on open ([docs.knock.app/in-app-ui/react/feed](https://docs.knock.app/in-app-ui/react/feed)).

**Email later**
- Email providers include Resend, Postmark, SES, SendGrid, SMTP and others. "Knock" itself is listed as an email provider for testing only ([docs.knock.app/integrations/email/overview](https://docs.knock.app/integrations/email/overview)).

**Licence**
- The `knocklabs/javascript` repo is MIT (GitHub API licence field). `@knocklabs/node` is Apache-2.0 (npm).
- The platform is SaaS only.

### Novu

**Free tier**
- $0, no credit card ([novu.co/pricing](https://novu.co/pricing)):
  - 10,000 workflow runs/month and up to 5 workflows.
  - 2 environments (Dev + Prod) and up to 3 team members.
  - Unlimited subscribers.
  - Channels: Email, In-app, SMS, Chat, Push.
  - Activity feed retention 24 hours.
- Pro starts at $30/month for 30,000+ runs, with additional runs at $1.20 per 1K. Pro lists "Remove Novu branding" ([novu.co/pricing](https://novu.co/pricing)).

**Retention**
- The limits table gives **Inbox feed retention: Free 30 days, Pro 90 days**, and activity feed retention Free 1 day, Pro 7 days ([docs.novu.co/platform/developer/limits](https://docs.novu.co/platform/developer/limits)).

**Branding**
- Removing branding is a dashboard toggle that is disabled on free. Branding appears on the Inbox UI and emails ([docs.novu.co/platform/inbox/prepare-for-production](https://docs.novu.co/platform/inbox/prepare-for-production)).

**React and SSR**
- `@novu/react` 3.21.1 has peers react/react-dom `^18 || ^19` (npm).
- Its `exports` map sends the `browser` condition to the full client build. The default `import`/`require` condition goes to `dist/esm/server/index.js`, where `Inbox` renders only a `ShadowRootDetector` and the subcomponents are `() => null` stubs. So the server render is a placeholder and the client renders the real inbox. Under Vite SSR the server build resolves the non-browser condition (inspected from the published tarball).
- The React quickstart wires `routerPush` to React Router ([docs.novu.co/platform/inbox/setup-inbox](https://docs.novu.co/platform/inbox/setup-inbox)).

**Server trigger**
- `@novu/api` example: `new Novu({ secretKey }).trigger({ to: { subscriberId, ... }, workflowId, payload })` ([docs.novu.co/platform/sdks/server/typescript](https://docs.novu.co/platform/sdks/server/typescript)).
- "Novu allows you to create a subscriber automatically at the moment a notification is triggered". Any unique, stable id works ([docs.novu.co/platform/concepts/subscribers](https://docs.novu.co/platform/concepts/subscribers)).

**Identity**
- The public `applicationIdentifier` + `subscriberId` (or a `subscriber` object) is enough unless HMAC is on ([docs.novu.co/platform/inbox/setup-inbox](https://docs.novu.co/platform/inbox/setup-inbox)).
- With HMAC on, `subscriberHash = HMAC-SHA256(secretKey, subscriberId)` in hex, computed server-side. "If HMAC encryption is active ... and `subscriberHash` is not provided, the Inbox will not load" ([docs.novu.co/platform/inbox/prepare-for-production](https://docs.novu.co/platform/inbox/prepare-for-production)).
- A loader can compute the hash with `node:crypto` and no SDK.

**User switching**
- In the published `NovuProvider`, a `useMemo` builds a `new Novu(...)` whenever `subscriber`/`subscriberHash` changes, and `useDisconnectReleasedNovu` disconnects the old instance (`dist/esm/hooks/NovuProvider.js`).
- The same file also accepts `getToken`/`tokenEndpoint` props, an alternative token flow that the docs pages fetched here do not cover.

**Real-time, states and UI**
- `useNotifications` auto-updates over a WebSocket subscription. States are read, seen, archived and snoozed ([docs.novu.co/platform/sdks/react/hooks/use-notifications](https://docs.novu.co/platform/sdks/react/hooks/use-notifications)).
- Styling covers base theme, variables, per-element classes (Tailwind or CSS modules), icons and global CSS ([docs.novu.co/platform/inbox/configuration/styling](https://docs.novu.co/platform/inbox/configuration/styling)).

**Licence and self-hosting**
- The repo has `LICENSE-ENTERPRISE`: content outside `enterprise/packages` is MIT, and `enterprise/packages` is under the "Novu Proprietary Software License" ([LICENSE-ENTERPRISE](https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE), [EE-PACKAGES-LICENSE](https://github.com/novuhq/novu/blob/next/EE-PACKAGES-LICENSE)).
- `@novu/react` and `@novu/js` are ISC on npm.
- A self-hosted Community edition exists. "some features exclusive to Novu's cloud-managed solution will not be available" ([docs.novu.co/community/self-hosting-novu/overview](https://docs.novu.co/community/self-hosting-novu/overview)).

### Courier

**Free tier**
- The Developer plan is free with 10,000 sends/month ([courier.com/pricing](https://www.courier.com/pricing)).
- "One send is one template sent to one recipient". A multi-channel template "still counts as one send", and "Sends from Test and custom environments count the same as Production" ([courier.com/pricing](https://www.courier.com/pricing)).
- Overage: "Add a credit card to move to Courier's Business plan. Business charges $0.005 for every send, including the first 10,000" ([courier.com/pricing](https://www.courier.com/pricing)).
- The pricing page's Developer feature list **does not name Inbox**. A first-party blog says "Courier Inbox has no separate fee" ([courier.com/blog/best-in-app-notification-centers](https://www.courier.com/blog/best-in-app-notification-centers), last updated Nov 2026).

**React and SSR**
- Install `@trycourier/courier-react` for React 18+. "Courier Inbox and Toast support Next.js but render client-side only" ([courier.com/docs/platform/inbox/web/react-sdk](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
- The underlying elements are web components whose base class falls back to a plain class when `typeof HTMLElement === "undefined"` (`@trycourier/courier-ui-core` dist), so importing on the server should not crash.
- In React Router, expect to render the inbox only after hydration.

**Server trigger**
- `client.send.message({ message: { to: { user_id }, template, data } })` with `@trycourier/courier` v7+ ([courier.com/docs/platform/sending/send-message](https://www.courier.com/docs/platform/sending/send-message)).
- A recipient can be a saved user or inline contact details ([courier.com/docs/platform/sending/send-message](https://www.courier.com/docs/platform/sending/send-message)).

**Identity**
- Your backend mints a JWT via `client.auth.issueToken({ scope: "user_id:<id> inbox:read:messages inbox:write:events", expires_in })` ([courier.com/docs/platform/inbox/authentication](https://courier.com/docs/platform/inbox/authentication)).
- Omitting `expires_in` makes a token that never expires. The SDKs do not auto-refresh ([courier.com/docs/platform/inbox/authentication](https://courier.com/docs/platform/inbox/authentication)).

**User switching**
- The client calls `courier.shared.signIn({ userId, jwt })` or `useCourier().auth.signIn` / `signOut` ([react-sdk](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
- There is no declarative user prop, so DevUI switching means an effect that calls `signOut`, then `signIn`, when the loader's userId changes. The order is signIn, registerFeeds, listenForUpdates, load ([react-sdk](https://www.courier.com/docs/platform/inbox/web/react-sdk)).

**Real-time, states and UI**
- Real-time is a WebSocket opened by `listenForUpdates()`. Messages carry `read`, `opened` and `archived` ([react-sdk](https://www.courier.com/docs/platform/inbox/web/react-sdk)).
- UI options: `CourierInbox`, `CourierInboxPopupMenu`, `CourierToast`, `CourierPreferences`, themes, and headless `useCourier()` ([react-sdk](https://www.courier.com/docs/platform/inbox/web/react-sdk)).

**Licence**
- `trycourier/courier-web` is MIT (GitHub API). `@trycourier/courier` is Apache-2.0 (npm).
- The platform is SaaS only.

### MagicBell

**Free tier**
- "Builder" plan ([magicbell.com/pricing](https://www.magicbell.com/pricing)):
  - "1,000 Deliveries/mo."
  - "1 Project"
  - "Unlimited Team Members"
  - "Unlimited Users"
  - "All integrations"
- A delivery is counted per channel a notification reaches ([magicbell.com/pricing](https://www.magicbell.com/pricing)).
- When you exceed the limit, "extra deliveries are billed per use", which implies a card on file. Startup is $249/month for 50,000 deliveries ([magicbell.com/pricing](https://www.magicbell.com/pricing)).
- Retention, branding and production use are not stated ([magicbell.com/pricing](https://www.magicbell.com/pricing)).

**React and SSR**
- The current package is `@magicbell/react`. Its `ContextProvider` takes a required `token` (User JWT), and it provides `Inbox`/`FloatingInbox`, CSS variables and an `ItemComponent` override ([magicbell.com/docs/libraries/magicbell-react](https://www.magicbell.com/docs/libraries/magicbell-react)).
- The published 1.14.0 `package.json` has **no `peerDependencies` and no `license`** field, and the tarball has no LICENSE file (inspected).
- Source files start with `"use client"`. No SSR guidance exists ([magicbell-react docs](https://www.magicbell.com/docs/libraries/magicbell-react)).
- The legacy `@magicbell/magicbell-react` 11.5.1 needs react `>=18.3.1` (npm).
- Inspected source shows `ContextProvider` calls `createMagicBellContext(...)` on every render without memoisation ([src/context-provider.tsx](https://github.com/magicbell/magicbell-js)). This is untested, but worth watching with DevUI switching.

**Identity**
- User JWTs use HS256 with the project Secret Key. Claims are `user_external_id` and/or `user_email` plus `api_key`. The Node example uses `jsonwebtoken` with `expiresIn: '1y'` ([magicbell.com/docs/api/authentication/user](https://www.magicbell.com/docs/api/authentication/user)).

**Server trigger**
- The project client in `magicbell-js` exposes broadcasts with recipients by `external_id` ([magicbell.com/docs/libraries/magicbell-js](https://www.magicbell.com/docs/libraries/magicbell-js), [Broadcast primitive](https://www.magicbell.com/docs/primitive/broadcast)).

**Real-time**
- The package depends on `reconnecting-websocket` (npm).

**Licence**
- [magicbell-js LICENSE](https://github.com/magicbell/magicbell-js/blob/main/LICENSE) is a proprietary "LICENSE AGREEMENT". It grants a limited licence solely to customise the UI of the MagicBell product.
- It forbids "any commercial use", benchmarking or "comparisons", and removing "proprietary notices or branding".

### SuprSend

**Free tier**
- 10,000 notifications/month, unlimited team members, 30-day log retention, embeddable and headless in-app inbox ([suprsend.com/pricing](https://www.suprsend.com/pricing)).
- "SuprSend branding" is shown in the in-app feed on free and removed on Essentials+ ([suprsend.com/pricing](https://www.suprsend.com/pricing)).
- Overage does not stop processing ([suprsend.com/pricing](https://www.suprsend.com/pricing)).
- Essentials is $100/month for 50,000 notifications ([suprsend.com/pricing](https://www.suprsend.com/pricing)).
- First-party comparison page: inbox content retention is "Same as log retention", and log retention is "30 days Free, 90 days paid" ([suprsend.com/compare/suprsend-vs-airship](https://www.suprsend.com/compare/suprsend-vs-airship)).

**React and React 19**
- `@suprsend/react` 1.6.0 has peer react `>=16.8` (npm). The older `@suprsend/react-inbox` has reached end of support ([docs.suprsend.com/docs/inbox-react](https://docs.suprsend.com/docs/inbox-react)).
- Its direct deps include `react-popper` 2.3.0 (peer react `^16.8 || ^17 || ^18`) and `react-timeago` 7.2.0 (peer react `^16 || ^17 || ^18`). Installing alongside React 19.2 produced npm `ERESOLVE overriding peer dependency` warnings (local `npm install`, 2026-12-06).
- It also pins `react-markdown` 6.0.3 (npm).
- SSR is not documented ([react-in-app-feed](https://docs.suprsend.com/docs/react-in-app-feed)).

**Identity**
- Provider props are `publicApiKey`, `distinctId`, `userToken`, `refreshUserToken` and `tenantId` ([suprsend-react-sdk README](https://github.com/suprsend/suprsend-react-sdk)).
- "When a value is passed, the SDK creates and authenticates the user. Passing `null` clears the authenticated user's instance data ... similar to a logout" ([suprsend-react-sdk README](https://github.com/suprsend/suprsend-react-sdk)).
- Enhanced security uses an ES256 JWT with `entity_type: 'subscriber'`, `entity_id`, `exp`, `iat` and optional `scope.tenant_id`, signed with a dashboard-generated key. "For production workspaces public API Keys alone isn't enough" ([docs.suprsend.com/docs/client-authentication](https://docs.suprsend.com/docs/client-authentication)).

**Server trigger**
- Example: `supr_client.workflows.trigger(new WorkflowTriggerRequest(body))`. Recipients are `distinct_id`s or inline objects, up to 100 ([suprsend-node-sdk README](https://github.com/suprsend/suprsend-node-sdk)).

**Real-time, states and UI**
- The feed uses a socket with an `ONLINE`/`CONNECTING`/`DEGRADED`/... reachability status. `Inbox` render props cover the bell, badge, card, header and more ([docs.suprsend.com/docs/react-in-app-feed](https://docs.suprsend.com/docs/react-in-app-feed)).
- Headless `useFeedData`/`useFeedClient` offer `markAsSeen`/`markAsRead` and more ([docs.suprsend.com/docs/react-sdk-headless-feed](https://docs.suprsend.com/docs/react-sdk-headless-feed)).

**Licence**
- The SDK repos are MIT (GitHub API, npm). The platform is SaaS.

### Dropped

**Engagespot**
- `engagespot.co/`, `/pricing` and `/pricing.php` all returned 404 on 2026-12-06, and `docs.engagespot.co` returned an empty page titled "Engagespot".
- `@engagespot/react-component` was last published 2025-05 and `Engagespot/engagespot-node` was last pushed 2023-05 (npm, GitHub API).
- Free-tier figures exist only on third-party aggregators, which fails the primary-source bar.

**Stream Activity Feeds**
- The free "Build" plan (5,000 activities, 125,000 API calls) and the "Free for Maker" programme (<5 team members, <$10k monthly revenue) exist ([getstream.io/activity-feeds/pricing](https://getstream.io/activity-feeds/pricing/)).
- The React SDK `@stream-io/feeds-react-sdk` documents data hooks ("Read state reactively with hooks") and `markActivity`, not a prebuilt inbox ([getstream.io/activity-feeds/docs/react](https://getstream.io/activity-feeds/docs/react/)).
- You would hand-build the inbox UI and notification orchestration, which is close to the ruled-out hand-rolling.

**Brevo**
- Not verified in depth. No first-party in-app inbox product was found.

---

## Shortlist (2-3, no pick)

1. **Knock**
   - **For:**
     - Most generous free tier on the dimensions that matter: 10k messages, unlimited feed retention, unlimited environments and seats.
     - React 19 peer support and a `"use client"` entry.
     - Its React provider handles a userId change in place, which is good for DevUI switching.
     - Signed RS256 user tokens are minted in a loader with `signUserToken`.
   - **Against:**
     - "Powered by Knock" stays in the feed on free.
     - The next tier jumps to $250/mo.
     - SaaS only, and there is no React Router adapter.
2. **Novu**
   - **For:**
     - Open-source MIT core with a self-host option.
     - The cheapest paid tier ($30/mo).
     - `@novu/react` ships an explicit server stub, so SSR needs no client-only wrapper.
     - Subscribers are auto-created on trigger.
     - HMAC is a one-liner with `node:crypto`.
   - **Against:**
     - Free-tier inbox messages are kept only **30 days**.
     - Free is capped at 5 workflows and 3 seats.
     - Novu branding stays on free.
     - The activity log is kept only 24 h, which makes debugging harder.
3. **Courier** (or SuprSend as the alternate third)
   - **For (Courier):**
     - One send covers all channels, the clearest path to adding email later.
     - Free of branding claims.
     - React 18+/19.
   - **Against (Courier):**
     - The Inbox is not explicitly listed in free-plan features.
     - The imperative `signIn`/`signOut`, plus "client-side only" rendering, needs manual wiring for SSR and DevUI switching.
     - Crossing 10k bills all sends from the first.
   - **SuprSend instead:**
     - **For:** 10k free, an explicit `distinctId`-driven provider, and a headless option.
     - **Against:** branded inbox on free, React 19 transitive peer conflicts, and 30-day inbox retention on free.

MagicBell is not shortlisted. Its free tier is 1,000 per-channel deliveries, which is below "low thousands/month". It also has a restrictive proprietary SDK licence and missing peer and licence metadata on its current React package.

---

## Surprises / caveats

- **Free tiers are narrower than advertised:**
  - **Novu:** 30-day inbox retention on free ([limits](https://docs.novu.co/platform/developer/limits)), 5 workflows, 3 seats, and a 24 h activity log ([pricing](https://novu.co/pricing)).
  - **Branding:** Knock ([pricing](https://knock.app/pricing)), Novu ([prepare-for-production](https://docs.novu.co/platform/inbox/prepare-for-production)) and SuprSend ([pricing](https://www.suprsend.com/pricing)) all keep vendor branding in the inbox on free.
  - **Courier:** the pricing page lists no Inbox under the free plan. Only the FAQ ("a template that delivers by ... in-app still counts as one send") and a blog post imply it is included ([pricing](https://www.courier.com/pricing)).
  - **Courier overage:** crossing 10k makes **all** sends billable, $50 at 10k ([pricing](https://www.courier.com/pricing)).
  - **MagicBell:** "1,000 Deliveries/mo." counted **per channel**, so adding email later halves the effective cap ([pricing](https://www.magicbell.com/pricing)).
  - **SuprSend:** inbox content retention equals log retention, 30 days on free ([vs-airship](https://www.suprsend.com/compare/suprsend-vs-airship)).
- **No vendor states outright that production use is allowed on free.** None forbids it either. Knock calls free "for evaluation or small-scale deployments", and Novu's free tier includes a Prod environment.
- **Unauthenticated client mode is the default everywhere except Courier and MagicBell.** Knock, Novu and SuprSend let anyone holding the public key read any user's feed until you enable enhanced security or HMAC. For production, mint a per-user token or hash in a loader.
- **Courier and MagicBell tokens can be non-expiring.** Courier tokens never expire if `expires_in` is omitted. MagicBell's own example uses a 1-year JWT.
- **MagicBell's SDK licence** forbids "benchmarking" and "comparisons" and "any commercial use" outside its product ([LICENSE](https://github.com/magicbell/magicbell-js/blob/main/LICENSE)). The new `@magicbell/react` publishes no peer deps or licence field.
- **SuprSend and React 19:** the top-level peer is permissive (`>=16.8`), but transitive deps (`react-popper` 2.3.0, `react-timeago` 7.2.0) exclude React 19. Expect npm warnings and a possible strict-peer install failure.
- **Knock's token-signer import path** differs between the docs (`@knocklabs/node/lib/tokenSigner`) and the v1 README (`@knocklabs/node`).
- **Integer DB ids must be stringified** for every vendor. Knock ids are also immutable once set, so `String(user.id)` is the stable choice. A prefix like `user_42` is optional, per Knock's guidance for multiple user types ([users](https://docs.knock.app/concepts/users)).
- **SSR testing was static only.** A runtime SSR import test of the packages was not performed (code execution was not permitted in this session). Verify with a prototype route before committing.

---

## Sources (all accessed 2026-12-06)

Pricing
- https://knock.app/pricing
- https://novu.co/pricing
- https://www.courier.com/pricing
- https://www.magicbell.com/pricing
- https://www.suprsend.com/pricing
- https://getstream.io/activity-feeds/pricing/
- https://engagespot.co/pricing (404)

Knock
- https://docs.knock.app/in-app-ui/react/feed
- https://docs.knock.app/in-app-ui/security-and-authentication
- https://docs.knock.app/concepts/users
- https://docs.knock.app/send-notifications/triggering-workflows/api
- https://docs.knock.app/in-app-ui/feeds/overview
- https://docs.knock.app/integrations/email/overview
- https://github.com/knocklabs/javascript (packages/react, packages/react-core)
- https://github.com/knocklabs/knock-node

Novu
- https://docs.novu.co/platform/inbox/setup-inbox
- https://docs.novu.co/platform/inbox/prepare-for-production
- https://docs.novu.co/platform/inbox/configuration/styling
- https://docs.novu.co/platform/sdks/react/hooks/use-notifications
- https://docs.novu.co/platform/sdks/server/typescript
- https://docs.novu.co/platform/concepts/subscribers
- https://docs.novu.co/platform/developer/limits
- https://docs.novu.co/community/self-hosting-novu/overview
- https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE
- https://github.com/novuhq/novu/blob/next/EE-PACKAGES-LICENSE
- https://github.com/novuhq/novu/blob/next/LICENSE-MIT

Courier
- https://www.courier.com/docs/platform/inbox/web/react-sdk
- https://courier.com/docs/platform/inbox/authentication
- https://www.courier.com/docs/platform/sending/send-message
- https://www.courier.com/blog/best-in-app-notification-centers
- https://github.com/trycourier/courier-web

MagicBell
- https://www.magicbell.com/docs/libraries/magicbell-react
- https://www.magicbell.com/docs/api/authentication
- https://www.magicbell.com/docs/api/authentication/user
- https://www.magicbell.com/docs/libraries/magicbell-js
- https://www.magicbell.com/docs/primitive/broadcast
- https://github.com/magicbell/magicbell-js/blob/main/LICENSE

SuprSend
- https://docs.suprsend.com/docs/inbox-react
- https://docs.suprsend.com/docs/react-in-app-feed
- https://docs.suprsend.com/docs/react-sdk-headless-feed
- https://docs.suprsend.com/docs/client-authentication
- https://www.suprsend.com/compare/suprsend-vs-airship
- https://github.com/suprsend/suprsend-react-sdk
- https://github.com/suprsend/suprsend-node-sdk

Stream
- https://getstream.io/activity-feeds/docs/react/

npm registry (`npm view` / `npm pack`)
- @knocklabs/react, @knocklabs/react-core, @knocklabs/node
- @novu/react, @novu/js, @novu/api, @novu/nextjs
- @trycourier/courier-react, @trycourier/courier-ui-core, @trycourier/courier
- @magicbell/react, @magicbell/magicbell-react, magicbell-js
- @suprsend/react, @suprsend/node-sdk
- @engagespot/react-component, @engagespot/node
