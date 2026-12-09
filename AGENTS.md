<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules

- KronoX and staff-site parsing lives in `src/lib/kronox-parse.ts` as pure functions (tested in `src/test/kronox-parse.test.ts`); network access only in `src/lib/kronox.server.ts`, exposed through `src/lib/kronox.functions.ts`. Why: browsers cannot fetch KronoX directly (CORS), and parsers must be testable offline.
- Server functions that fetch a user-configured URL validate it with `assertPublicHttpsUrl` and return only parsed fields, never the raw page. Why: they are public and must not become an open proxy.
- Third-party images (logo, staff photos) are returned as URLs and loaded by the browser from the source; never download, cache to disk or commit them. Why: no redistribution rights.
- Fonts come from `@fontsource/*` packages imported in `src/styles.css`; no remote font or CSS links. Why: the design must be self-hosted.
- The board is a fixed 1920x1080 stage scaled to the window; its styles are the `tt-*` classes in `src/styles.css`, coloured only through tokens. Row text sizes use container units so rows shrink instead of overflowing.
- Display settings live in `src/lib/settings.ts` (per-browser localStorage). Times are always shown in the `TIME_ZONE` constant, not the viewer's zone.
- Canvas follows the same split: pure matching/filtering in `src/lib/canvas-parse.ts`, network in `src/lib/canvas.server.ts`, exposed through `src/lib/canvas.functions.ts`. Canvas is reached only with the user's personal access token or their pasted browser session cookie (the school uses SSO; never collect or automate a school password), sent per request, never stored or logged on the server, and never following redirects. Why: the token must only reach the Canvas host the user entered.
- The Canvas sign-in and the proxy login live only in the browser, in `src/lib/canvas-vault.ts` (IndexedDB, AES-GCM with a non-extractable key); never put it in `Settings`/localStorage. Why: the user requires encrypted, per-screen storage.
- All server-side outgoing requests go through `fetchVia` in `src/lib/net.server.ts`, which tunnels through the screen's optional HTTP CONNECT or SOCKS5 proxy (raw sockets: `cloudflare:sockets` when published, `node:net`/`node:tls` in dev). Proxy hosts must pass `assertPublicProxyHost`. Why: Workers' fetch has no proxy support, and a user-set proxy must not reach private networks.
- Board texts come from `src/lib/i18n.ts` (`STRINGS`, `momentLabel`); the settings menu stays English. Why: the language setting targets what viewers of the screen read.
- Board text sizes are multiplied by the `--tt-text` variable set on `.tt-stage` from the text size setting; new board text must use it too. Why: one setting has to resize every text on the board.
- The app is installable through `public/manifest.webmanifest` and icons only; no service worker or `vite-plugin-pwa`. Why: offline use was not requested and a worker would serve stale previews.
- The desktop program lives in `electron/` (`main.cjs` serves the built `dist` on `http://127.0.0.1` and runs the server build in-process; `build.mjs` packages it with `@electron/packager`, run as `npm run dist:win`). Electron is not a project dependency, and the build output stays out of the repository. Keep `productName` in `electron/package.json` unchanged. Why: the saved settings and the encrypted Canvas vault belong to the local origin derived from that name.
- Server code must keep working on plain Node as well as on Workers (runtime-detected sockets, no static `cloudflare:*` imports). Why: the desktop program runs the same server build inside Electron.
