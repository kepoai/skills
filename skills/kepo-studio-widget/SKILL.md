---
name: kepo-studio-widget
description: Build, edit, and debug Kepo Studio desktop widgets from external AI editors with live multi-size preview, light/dark theme verification, permission review, and desktop installation in Kepo Studio.
metadata:
  version: "1.6.0"
---

# Kepo Studio Widget Authoring

Author and maintain desktop widgets for **Kepo Studio** from an external AI coding editor (such as Claude Code, Codex, or Cursor) while Kepo Studio is open for automatic live preview, compile checks, permission review, and installation.

- **User language**: Respond to the user and write all widget UI copy, labels, settings titles, sample data, and error messages in the user's language.
- **References**:
  - Read `references/sdk-and-permissions.md` for complete `widget.json` schemas, `@kepoai/ui/hooks` and `@kepoai/provider/api` signatures, permission enums, `defaultSchedule` syntax, and sandbox limits.
  - Read only the matching example in `references/examples.md` (Example 1 for viewer-only widgets, Example 2 for provider-backed widgets) instead of loading the entire file every time.

## Workspace & File Contract

Write every widget directly into its own `<widget-slug>/` folder inside the fixed **Kepo Studio widgets directory** (prefer the `widgetsDir` path reported in `studio-api.json` when present):

- **macOS / Linux**: `~/.kepo/studio-widgets/<widget-slug>/`
- **Windows**: `%USERPROFILE%\.kepo\studio-widgets\<widget-slug>\`

**Slug rules**: Use `lowercase-kebab-case` (`1–64` ASCII characters matching `[a-z0-9_-]`, starting with `[a-z0-9]`, e.g. `focus-sprint`, `github-releases`). Create `~/.kepo/studio-widgets/<widget-slug>/` (or `<widgetsDir>/<widget-slug>/`) if missing. Keep all widget files inside that folder rather than an unrelated repository root.

Kepo Studio watches this fixed directory automatically and compiles, type-checks, and previews up to four files per `<widget-slug>/` folder live as you save—do **not** add Vite, Webpack, Rollup, or local bundler boilerplate.

| File | Required | Role & Contract |
| --- | --- | --- |
| `widget.json` | Yes | Widget metadata (`name`, `description`), `sizes`, `configs` (≤ 40), `permissions`, optional `defaultSchedule`, and optional `siteIcon` (valid PNG data URL `data:image/png;base64,...`, ≤ 16 KB decoded / ≤ 24 KB string, packaged at `./assets/site-icon.png`). |
| `viewer.tsx` | Yes | Complete TypeScript/JSX module with a **default-exported** React component and optional named export `Popup({ payload, close })` for custom popup layers. Import only from `react`, `react-dom`, and `@kepoai/ui/hooks` (automatic JSX runtime; import every hook explicitly). |
| `style.css` | Optional | Complete stylesheet supporting light mode and `:root.dark` dark mode. May be omitted or empty when using inline styles. |
| `provider.ts` | Optional | Background TypeScript module for remote data, browser reads, scheduled refreshes, or provider actions. Default-export `{ actions, events, configEvents }` (omit unused groups) and import from `@kepoai/provider/api` (plus supported Node built-ins). **Omit or keep empty for viewer-only widgets** (including widgets with local `configs`). |

### Local Kepo Studio API (When Kepo Is Running)

When Kepo is running, it writes a loopback-only discovery file (permissions `0600`) at:

- **macOS / Linux**: `~/.kepo/studio-api.json`
- **Windows**: `%USERPROFILE%\.kepo\studio-api.json`

Fields: `{ "url": "http://127.0.0.1:<port>", "token": "<hex>", "widgetsDir": "<path>", "appVersion": "...", "pid": 12345 }`.

Send `Authorization: Bearer <token>` on every request and do **not** send an `Origin` header. All endpoints are read-only or preview-only—installation and permission review always stay with the user in Kepo Studio.

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/health` | Verify Kepo is reachable, check `widgetsDir`, `studioOpen`, and `lastPreview`. |
| `GET /v1/widgets` | List installed widgets (`pluginId`, `origin`, `version`, `digest`, `editable`, widget definitions) and existing `localFolders` (`slug`, `hasWidgetJson`, `hasViewer`). |
| `GET /v1/widgets/<pluginId>/source` | Fetch the full `Source` of an installed Studio widget (`editable: true`). Add `?export=<slug>` (and optional `&force=1` to overwrite) to write `widget.json`, `viewer.tsx`, `style.css`, and optional `provider.ts` directly into `<widgetsDir>/<slug>/`. |
| `POST /v1/studio/preview` | Body `{ "slug": "<widget-slug>", "openStudio": true }` (default `true`). Validates the folder synchronously (`422` with error code if malformed), opens or refreshes Kepo Studio, and starts live compile & preview checks (`200` with `name`, `sizes`, `matchedPluginId`). |
| `GET /v1/studio/preview-status?slug=<slug>` | Read Studio's latest compile/check result: `{ slug, status: "pending" \| "ready" \| "error", canInstall, errors, warnings, updatedAt }` (or `null`). |

If `studio-api.json` does not exist or the local port does not respond (Kepo is not running yet), fall back cleanly to writing the widget files directly into `<widgetsDir>/<widget-slug>/`—Kepo Studio will still pick them up once opened.

### Single-File `studio.json` Bundle Equivalence

If the user imports or pastes a single `studio.json` bundle instead of a folder, use one flat JSON object containing the exact `widget.json` fields plus string fields `viewer`, `css`, and `provider` (`provider: ""` for viewer-only widgets; `css: ""` when using inline styles). Do not add unknown top-level keys. Limits: `name` non-empty (≤ 256 UTF-8 bytes), `description` ≤ 4096 UTF-8 bytes, serialized bundle ≤ 512 KB, compiled viewer/provider output ≤ 1 MB each.

## End-to-End Authoring & Live Preview Loop

1. **Clarify requirements and sizes**
   - Confirm the widget's core job, data source (local vs. public API vs. logged-in webpage vs. device info), and target sizes.
   - Ask a concise question **only** when required details are missing (data endpoint, page URL/selectors, credentials, or a requested size that cannot fit the task). Never fabricate endpoints or selectors.
   - If the user does not specify sizes, pick 2–3 well-matched sizes ordered with the best default first. Include `giant` only when multi-module content, long lists, or rich manipulation genuinely need it—or when explicitly requested.

2. **Check existing widgets and write files**
   - If `studio-api.json` is available, check `GET /v1/widgets` first to inspect installed widgets and existing folders under `widgetsDir`.
   - For a **new widget**, pick a clear `lowercase-kebab-case` `<widget-slug>` (e.g. `focus-sprint`, `github-releases`), create `<widget-slug>/` directly inside `<widgetsDir>` (the fixed Kepo Studio widgets directory), and write `widget.json`, `viewer.tsx`, `style.css`, and (only when needed) `provider.ts`.
   - For an **existing Studio widget**, if local files are not already under `<widgetsDir>/<widget-slug>/`, pull them via `GET /v1/widgets/<pluginId>/source?export=<widget-slug>`. Read all present files first and write updates back to that same `<widget-slug>/` folder, keeping `widget.json` `name` stable—along with `sizes`, `configs`, storage keys, permissions, and unrelated behavior unless asked to change them—so Kepo Studio automatically treats the update as a new semantic version.
   - For viewer-only widgets, keep `permissions: {}`, omit `provider.ts` (or leave `provider: ""`), omit `defaultSchedule`, and restrict `configs` to `input`, `switch`, and `select`.

3. **Trigger preview, verify diagnostics, and inspect live in Kepo Studio**
   - When the local API is reachable, call `POST /v1/studio/preview` with `{ "slug": "<widget-slug>", "openStudio": true }`. If it returns `422`, fix the reported file/manifest error and retry.
   - After a `200` response, wait briefly (~1–2s) and poll `GET /v1/studio/preview-status?slug=<widget-slug>` once or twice until `status` is `"ready"` or `"error"`. If `status` is `"error"` (or `canInstall` is `false`), fix all reported `errors` and re-trigger preview before handing off to the user.
   - If Kepo is not running yet, save the files in `~/.kepo/studio-widgets/<widget-slug>/` (Windows: `%USERPROFILE%\.kepo\studio-widgets\<widget-slug>\`) and invite the user to open Kepo Studio to preview them.
   - Once preview is ready in Kepo Studio, have the user inspect:
     - Switch through **every** declared size in the preview toolbar and check for clipping, overlap, or wasted space.
     - Toggle **light and dark** themes (`:root.dark`) to confirm contrast and surface harmony.
     - Exercise interactive controls in preview mode and verify zero compile, type, unresolved-identifier, or unexpected host-call errors.
     - Inspect the declared permissions summary to confirm minimal access.

4. **Iterate**
   - Address any layout overflow, contrast issue, missing state, type diagnostic, or parsing edge case without breaking working sizes or existing storage keys.

5. **Review permissions and install**
   - Once all sizes, themes, and checks pass in Kepo Studio, have the user review permissions and install (or update) the widget to the desktop directly from Kepo Studio.

## Core Rules

### 1. Sizes & Responsive Layout

Kepo supports exactly five widget canvases (CSS pixels):

| Size key | Dimensions | Composition Guidance |
| --- | --- | --- |
| `short` | `174×83` | Essential result or single primary action only. ~10px padding leaves ~154×63px (about two 28px rows). Reveal editing in place if needed. |
| `small` | `174×174` | Core status or action legible at a glance; reveal secondary controls on demand. |
| `wide` | `356×174` | Use horizontal space for paired information, trends, or direct controls. |
| `large` | `356×356` | Compose for the square; let main content expand into vertical height. |
| `giant` | `538×538` | Recompose for dense multi-module views, long lists, or richer interaction. Never inflate font size or blank padding just to fill it. |

- Call `const size = useSizeType()` from `@kepoai/ui/hooks` after shared hooks, then genuinely reflow JSX per declared size and match CSS to each canvas.
- Use `*, *::before, *::after { box-sizing: border-box }` (including the outermost wrapper).
- Prevent clipping and overflow: use `min-width: 0` / `min-height: 0` on flex/grid children, size grid tracks with `minmax(0, 1fr)`, reserve single-line controls first, and scroll lists in remaining space.
- Keep text/number inputs ≥ `4ch` wide and date inputs ≥ `10ch` wide inside padding. Keep all SVG drawings, labels, and endpoints inside the `viewBox`.
- Test layouts mentally against longest labels, largest numbers, empty states, and completed states. Prefer compact density over sparse empty space.

### 2. Preview-Safe Rendering (`useWidgetPreview`)

- `const preview = useWidgetPreview()` takes no arguments and returns a boolean.
- In read-only previews, layout checks, and thumbnails, `preview` is true. Show an informative empty state or clearly labeled local examples. Keep controls local to the frame and guard host calls.
- The active, checked Studio draft can use the browser assistant with a provider, `permissions.browser: true` and the required HTTPS origins in `permissions.network`. Here `preview` is false. Call hooks at the top level. Open settings or invoke actions on an explicit click. Read the page in the provider with `getPage()`. Keep device access, direct HTTP, AI, popup layers, and background schedules for installed widgets.
- Use Studio's draft settings to test the declared field events with `origin: 'studio'`. A successful `onChange` returning `refreshAfterSave: true` triggers one `onScheduled` with `trigger: 'afterSave'`. The toolbar refresh sends `'manual'` to a scheduled handler. Switching the supported size or theme preserves the selection. Changing or closing the draft clears its temporary fields and provider data. Installation has separate settings and permission review.

### 3. Data Fetching, Provider Lifecycle & Native Scheduling

- **No network in `viewer.tsx`**: Never call `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `WebTransport`, or `navigator.sendBeacon` in `viewer.tsx` (enforced by sandbox CSP).
- **Provider module (`provider.ts`)**: Perform all HTTP (`$fetch` / `$fetch.raw`), browser page reads (`getPage()`), and background sync in `provider.ts` importing from `@kepoai/provider/api`. Persist results with `await Storage.set(key, value)` and subscribe in `viewer.tsx` with `const [saved] = useStorage(key, initial)`.
- **Provider lifecycle** — Share one read routine across `events.onCreated`, `events.onScheduled` and any user-initiated retry. Respect the user's schedule and manual refresh. Never replay a command, write or other side effect to recover a read.
  - Supported provider lifecycle events: `onCreated`, `onScheduled`, `onShow`, `onHide`, `onPopupLayerOpened`, `onPopupLayerClosed`.
- **Host recovery** — Kepo manages browser connection, permission prompts and interrupted host reads. Avoid duplicate prompts, connection probes, permission polling and retry timers. Pause viewer reads and local UI timers while hidden. Ignore obsolete replies after hiding, unmounting or changing inputs.
- **Interactive settings**: Declare field metadata and typed defaults in `widget.json`. For validation, dependent controls, a search with suggestions or a button, bind `provider.ts` `configEvents[fieldKey]`. Follow [setting event timing and results](references/sdk-and-permissions.md#setting-events) and the [working example](references/examples.md#example-3-searchable-settings). Ask the user to select a real candidate. Verify the callback, commit and error path in an actual provider instance.
  - For translated search results, supply `labelZh`, `descriptionZh` and `disabledReasonZh` alongside the default text. Keep the same selection value across languages. Verify the selected row after changing languages.
  - When `onSearch` filters a public, fixed directory locally, `$fetch` can reuse it in the current settings session with `cacheSearchDirectory: true`. See the [SDK limits](references/sdk-and-permissions.md). Validate the saved item again when requesting its current data.
- **Native scheduling only**: Never add a refresh-interval setting in `configs`. Configure `defaultSchedule` in `widget.json` using Kepo's built-in modes (manual: omit or `""`; interval: `@every Ns` 1–59s, `*/N * * * MON,TUE,WED,THU,FRI,SAT,SUN` 1–59m, or `0 */N * * MON,TUE,WED,THU,FRI,SAT,SUN` 1–23h; fixed local time: `M H * * <days>`). See `references/sdk-and-permissions.md` for full syntax.
- **Data integrity** — Validate parsed fields. Keep the last valid view through a temporary interruption only for the same instance, account and inputs while access remains valid. Apply confirmed empty results, zero and a stopped player immediately. Clear affected private data on loss of access. Handle verified website sign-in, configuration and source errors in the widget with an actionable message. Log the operation and error code without private data.
- **Logged-in / JS-rendered pages (`getPage()`)**: Declare `permissions.browser: true` and the page's exact HTTPS origin in `permissions.network`. Provider has no `DOMParser`—parse returned HTML fragments directly from strings while preserving record boundaries and order. For lazy-loaded lists, use `await page.capture({ rows, key, target, scrolls, waitFor, end })` instead of assuming the first screen is complete; log `stats.first`, `stats.added`, `stats.rows`, and `stats.stop`, and surface incomplete captures clearly.

### 4. Design & UX Craft

- **Instant clarity**: Decide what the user reads first and does next. The widget's purpose should remain recognizable even without its title. Show each fact once.
- **Explicit states** — Guide first setup, use a skeleton only before the first result, explain confirmed empty results and offer recovery for source errors. Keep primary action positions stable.
- **Composition & hierarchy**: Organize around the real subject or data relationship rather than uniform gray tile grids. Group with whitespace, proportion, and subtle dividers rather than heavy card borders. Keep units attached to numbers.
- **Light & dark surfaces**: Support both desktop themes via `:root.dark` (and `useDarkMode()` when needed in JS/SVG). Verify text contrast in both modes and never rely on color alone for critical states. When `siteIcon` is set, prefer `<img src="./assets/site-icon.png" alt="..." />` for concise brand identity.
- **Controls vs. settings**: Keep daily inputs and frequent actions directly on the card with immediate in-place feedback. Put long-term preferences in `configs` with sensible typed `defaultValue`s (`input`: `string`, `switch`: `boolean`, `select`: `string[]`) and read them via `useConfig(key, defaultValue)`.
- **Content and windows** — Edit the record itself, including its name, text and dates. Keep quick edits and the full editor on the same data. Give a card a named `Popup` only when it benefits from an independent workspace. When that window is a primary destination, register `usePopupLayer({ verb, target, onOpen })` in the main component. The host draws the panel and desktop menu item and the window’s settings shortcut. Keep the resting card clear of diagonal launch arrows. A clickable title or object with a tooltip, hover and keyboard focus gives direct access without taking over the other controls.
- **Card dragging**: Add `data-panel-widget-no-drag=""` **only** on internal drag surfaces (sliders, canvases, sortable handles) so the rest of the card stays draggable.
- **Hard visual prohibitions**:
  - **No pulsing/breathing/blinking status dots or animations**: Never add online-status dots, `animate-pulse`, `animate-ping`, or CSS `@keyframes`/animation names containing `pulse`, `ping`, `breathe`, or `blink`.
  - **No sheen or diagonal sweep highlight animations** on buttons, cards, or badges.
- **User-facing copy only**: Never show developer jargon, raw error codes, stack traces, byte sizes, token counts, or internal sync states in widget UI.

### 5. Minimal Permissions Principle

- Declare **only** the capabilities the widget actually calls; use `permissions: {}` when no special capability is needed.
- List exact public `https://` origins (no paths, ports, or HTTP) in `permissions.network`, including redirect targets and image hosts.
- Use [runtime grant handling](references/sdk-and-permissions.md#runtime-grant-handling-capabilities) for device and file access. Query `capabilities()` only to choose which optional metrics to request. Keep file and device contents in memory unless the user requested persistence.
- Check `references/sdk-and-permissions.md` for every valid enum, file extension restriction, and runtime behavior.

## Pre-Handoff Self-Check

Before asking the user to preview the widget in Kepo Studio, verify every item:

- [ ] When Kepo is running, `POST /v1/studio/preview` returned `200` and `GET /v1/studio/preview-status?slug=<widget-slug>` reported `status: "ready"` and `canInstall: true` with zero `errors`.
- [ ] Files are written inside `~/.kepo/studio-widgets/<widget-slug>/` (or `<widgetsDir>/<widget-slug>/` from `studio-api.json`) with a valid `lowercase-kebab-case` slug (reusing the same `<widget-slug>/` and `widget.json` `name` when updating an existing widget).
- [ ] `widget.json` has valid `name`, `description`, unique `sizes` (ordered best-first), `configs` (≤ 40 with typed `defaultValue`s), minimal `permissions`, and valid `defaultSchedule` (omitted for viewer-only widgets).
- [ ] For a primary custom window, check the installed card’s heading and right-click action on both panel and desktop. Verify the active selection, two separate cards, repeated opens, and a draft after returning from widget settings. Mark this pending when only the read-only preview is available.
- [ ] `viewer.tsx` default-exports a React component (plus named `Popup` if using custom popup layers), imports only from `react`, `react-dom`, and `@kepoai/ui/hooks`, and has zero unresolved identifiers.
- [ ] Every declared size is handled cleanly via `useSizeType()` with `box-sizing: border-box`, flex/grid overflow guards (`min-width: 0`, `minmax(0, 1fr)`), and no text/SVG clipping.
- [ ] Test read-only rendering without a host request. For a browser draft, check real settings, selection, refresh and loss of temporary data on replacement. Report any connection or page access blocking verification.
- [ ] `viewer.tsx` has no direct network calls or polling. UI-only timers pause when hidden or unmounted. With multiple cards, check that a missed read leaves the current view intact, recovery shows fresh data, and a real denial removes private content without a duplicate prompt.
- [ ] `provider.ts` (when present) imports from `@kepoai/provider/api`, shares a fetch helper across refresh paths, validates fields and never assumes `DOMParser`.
- [ ] `style.css` covers both light mode and `:root.dark` with readable contrast, contains no pulsing/breathing/blinking dots or animations, and contains no sheen/sweep effects.
- [ ] Setting handlers match each declared key and field type. Search changes only the candidate list. A rejected change preserves the saved value. Check dependent controls and any requested refresh after a successful save.
- [ ] No refresh-interval setting in `configs`, no unrequested normal-state refresh button or timestamp, and `data-panel-widget-no-drag=""` is used only on internal drag surfaces.

## Version Check (Optional, Every 7 Days)

- Store only a timestamp in a user-level cache file outside any project repository: `~/.cache/kepo-studio-widget/last-update-check` (or `%LOCALAPPDATA%\kepo-studio-widget\last-update-check` on Windows).
- When this skill is invoked and the cache file is missing or older than 7 days, run a fast read-only check with a 3–5 second timeout: fetch the frontmatter `version` from `https://raw.githubusercontent.com/kepoai/skills/main/skills/kepo-studio-widget/SKILL.md` or run `npx skills check`.
- Write the current timestamp regardless of whether the check succeeds, times out, or fails in an offline/sandboxed environment, so future runs do not stall repeatedly.
- If a newer `version` is available, add one brief note suggesting `npx skills update kepo-studio-widget` (or `npx skills add kepoai/skills`). Never silently overwrite local skill files and never block widget authoring if the check cannot run.
