# Kepo Studio Widget SDK & Permissions Reference

Complete contract for authoring Kepo Studio widgets (`widget.json`, `viewer.tsx`, `style.css`, and optional `provider.ts`).

---

## 1. `widget.json` Schema & Limits

`widget.json` defines the widget metadata, supported sizes, user-configurable settings, permissions, optional native schedule, and optional site icon.

```json
{
  "name": "GitHub Releases",
  "description": "Track the latest release of a GitHub repository.",
  "sizes": ["wide", "large"],
  "configs": [],
  "permissions": {
    "network": ["https://api.github.com"]
  },
  "defaultSchedule": "*/30 * * * MON,TUE,WED,THU,FRI,SAT,SUN"
}
```

### Top-Level Fields

| Field | Type | Required | Rules & Limits |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Non-empty after trimming, `<= 256` UTF-8 bytes, no control characters, cannot be `__proto__`, `constructor`, or `prototype`. Must remain stable across updates to the same widget. |
| `description` | `string` | Yes | Plain text string (may be `""`), `<= 4096` bytes. |
| `sizes` | `Size[]` | Yes | `1` to `5` unique values from `"short"`, `"small"`, `"wide"`, `"large"`, `"giant"`. |
| `configs` | `ConfigField[]` | Yes | Array of settings (use `[]` if none). Maximum `40` fields; every `key` must be unique. |
| `permissions` | `WidgetPermissions` | Recommended | Defaults to `{}` (no network, system, file, browser, or AI access) when omitted. Declare only capabilities actually used. |
| `defaultSchedule` | `string` | Optional | Provider widgets only. Must be omitted or `""` for viewer-only widgets. Max `128` characters. Must match one of the 3 native schedule modes (see Section 5). |
| `siteIcon` | `string` | Optional | Base64 PNG data URI (`^data:image/png;base64,[A-Za-z0-9+/=]+$`). Encoded string `<= 24 KB` (`24576` bytes); decoded PNG `<= 16 KB` (`16384` bytes) with valid PNG header. Packaged as `./assets/site-icon.png` for `<img src="./assets/site-icon.png" />` in `viewer.tsx`. |

### Exact Widget Sizes

Kepo sizes widgets on an `83 px` base grid with `8 px` gutters (`cols * 83 + (cols - 1) * 8` by `rows * 83 + (rows - 1) * 8`):

| Size | Grid (`cols × rows`) | Exact Pixels (`W × H`) |
| --- | --- | --- |
| `short` | `2 × 1` | `174 × 83` |
| `small` | `2 × 2` | `174 × 174` |
| `wide` | `4 × 2` | `356 × 174` |
| `large` | `4 × 4` | `356 × 356` |
| `giant` | `6 × 6` | `538 × 538` |

### `configs` Schema

Widget settings are rendered natively by Kepo in the widget's Settings window and work in both viewer-only and provider widgets.

Viewer-only widgets support `input`, `switch` and non-empty static `select`. Widgets with a provider can also use `button`, dynamic options and [setting events](#setting-events).

#### Common Properties

| Property | Type | Required | Notes |
| --- | --- | --- | --- |
| `key` | `string` | Yes | Unique across `configs`. Trimmed non-empty, `<= 256` UTF-8 bytes, no control chars, not `__proto__`, `constructor`, or `prototype`. |
| `type` | `"input" \| "switch" \| "select" \| "button"` | Yes | Control type rendered in Widget Settings. |
| `title` | `string` | Yes | Non-empty field label. |
| `description` | `string` | Optional | Short helper text displayed beneath the control. |
| `placeholder` | `string` | Optional | Placeholder for `input` or unselected single `select`. |
| `sizes` | `Size[]` | Optional | Restricts this setting to appear only when the widget is displayed in one of the listed sizes. |
| `disabled` (legacy `disable`) | `boolean` | Optional | Renders the field read-only in Widget Settings. |
| `zh` | `{ title: string, description?: string, placeholder?: string, options?: Record<string, string> }` | Optional | Chinese labels for the field title and `select` option labels (keyed by option `value`). |

#### Type-Specific & `defaultValue` Rules

| `type` | Required Extra Fields | `defaultValue` Type | Runtime Value (`useConfig` / `Config.get`) |
| --- | --- | --- | --- |
| `input` | — | `string` | `string` |
| `switch` | — | `boolean` | `boolean` |
| `select` | `options: SelectItem[]`, may start empty with `onSearch` or `onLoad` | `string[]` referencing initial values, or `[]` | `string[]`, read `value[0]` for single selection. Use `multiple: true` for multiple choices. |
| `button` | `onClick` in the provider | omit | Triggers a command without a value change. |

```json
{
  "configs": [
    {
      "key": "repo",
      "type": "input",
      "title": "Repository",
      "placeholder": "owner/repo",
      "defaultValue": "vercel/next.js"
    },
    {
      "key": "includePrerelease",
      "type": "switch",
      "title": "Include Pre-releases",
      "defaultValue": false
    },
    {
      "key": "range",
      "type": "select",
      "title": "Range",
      "multiple": false,
      "defaultValue": ["7d"],
      "options": [
        { "label": "Last 7 Days", "value": "7d" },
        { "label": "Last 30 Days", "value": "30d" }
      ]
    }
  ]
}
```

- **Saved values**: The viewer receives committed changes through `useConfig`. Read the corresponding value with `await Config.get(key)` inside provider tasks. Use the opt-in refresh below for a change that requires new data.
- **Do not add refresh-interval settings**: Kepo provides native scheduling in Widget Settings (see Section 5).

### Setting events

Use plain JSON in `widget.json`. Bind functions in the default export of `provider.ts` under `configEvents`, keyed by the exact field key. For a plugin CLI project attach the same functions to `configs[].event`. Use one binding per field. Keep widget lifecycle callbacks in `events` and viewer commands in `actions`.

| Callback | Controls | Trigger and payload |
| --- | --- | --- |
| `onLoad` | all | Once per mounted field when the instance is ready. Make initialization safe to repeat after remount. |
| `onFocus` / `onBlur` | input | Focus enters or leaves. `draftValue` is the unsaved text. Losing focus can precede Apply. Update a hint without submitting. |
| `onSearch` | select | A non-empty term after composition and a 300 ms pause, filter changes or a page request. Read `currentTarget.search`, `context.filters` and optional `context.cursor`. |
| `onChange` | input, switch, select | Enter or Apply submits a string. Toggling submits a boolean. Explicit selection submits a string array, including for single-select. |
| `onClick` | button | An explicit click without a value change. Keep repeat clicks safe. |

Type callbacks with `NonNullable<SelectOption['event']>` or the corresponding option type. An `OptionEvent` carries `type`, `key`, `previousValue` (saved value, default or null), `currentTarget` and `context` (`origin` is `settings` or `studio`, plus `requestId`, `filters` and optional `cursor`). On change both `currentTarget.value` and `Config.get(key)` expose the proposed value.

- Return nothing or `{ success: true }` to commit. To reject the whole task, return `{ success: false, code: 'INVALID_CAPTION', error: 'Enter a caption.', errorZh: '请填写标题。' }`. Keep raw exceptions and sensitive values out of messages. Explicit writes with `Config.set` and `Config.updateStruct` never recursively fire `onChange`.
- To fetch once after a successful change, implement `events.onScheduled` and return `{ success: true, refreshAfterSave: true }` from `onChange`. Avoid duplicating it in the viewer or `onLoad`. A failed refresh leaves the saved choice intact.
- Return a `SearchResult` with `{ success: true, data: { options, nextCursor?, notice?, noticeZh? } }`. Each `SelectItem` needs a stable unique string `value` and a readable `label`. Optional `description`, `disabled` and `disabledReason` clarify lookalikes and unavailable rows. Keep identities from the data source. Return an empty array for a completed empty search. Report incomplete results with a notice. Only supply a real continuation cursor, distinct from the last one.
- For a thumbnail in search results and the saved selection, set `SelectItem.icon` to an inline `data:image/png;base64,` image. Keep the entire string within 8,192 characters and both dimensions within 128 pixels. Use a small image for the specific result. The title and description should identify the choice even if the image is unavailable.
- Search pages belong to one instance, field and window for up to five minutes and 256 KiB per query. Returning a search page discards all Config and Storage writes. Selection rechecks the returned values and saves only the chosen rows in `currentTarget.selected`. Search again after expiry. Existing plugins that update `options` through `Config.updateStruct` can continue to do so.
- Optional `searchFilters` is an array of `{ key, title, defaultValue, options: [{ label, value }] }` on a searchable select. Each default must belong to its choices. Read the selected strings from `context.filters`. Filters leave the saved choice untouched. Package initialization reloads the current filter definitions and translations while retaining the selected values.
- Test the callbacks in Settings or the Studio instance. Static preview alone cannot verify them. See [Searchable settings](examples.md#example-3-searchable-settings).

### Package & Data Size Limits

| Artifact / Payload | Maximum Size |
| --- | --- |
| Complete serialized widget source (`studio.json`) | `512 KB` (`524288` bytes) |
| Compiled viewer bundle (`viewer.tsx`) | `1 MB` (`1048576` bytes) |
| Compiled provider bundle (`provider.ts`) | `1 MB` (`1048576` bytes) |
| Per-instance persisted data (`storage` + `fields`) | `5 MB` (`5242880` bytes) |
| Custom popup payload / provider task params | `512 KB` (`524288` bytes) |
| Storage key length | `256` UTF-8 bytes (trimmed non-empty, no control chars, no prototype keys) |

---

## 2. Viewer Runtime & `@kepoai/ui/hooks` Reference

`viewer.tsx` renders inside a sandboxed iframe and communicates with Kepo exclusively through `@kepoai/ui/hooks`.

### Module Exports

```tsx
import { useSizeType } from '@kepoai/ui/hooks'
import type { PopupComponentProps } from '@kepoai/ui/hooks'

// Required: main widget card component
export default function MyWidget() {
  const size = useSizeType()
  return <div className={`card card-${size}`}>...</div>
}

// Optional: rendered in a native detail window when openPopupLayer('custom', payload) is called
export function Popup({ payload, popupLayerId, close, onEvent }: PopupComponentProps<{ id: string }>) {
  return (
    <div className="popup">
      <button type="button" onClick={() => void close('completed')}>Done</button>
    </div>
  )
}
```

- **Allowed runtime imports**: `react`, `react-dom`, `react/jsx-runtime` (auto-injected by JSX transform), and `@kepoai/ui/hooks`.
- **Allowed type-only imports**: `import type { ... } from '@kepoai/types'` or `'clsx'` (erased during compilation; never value-import them).

### Complete `@kepoai/ui/hooks` API

All 16 hooks available in Kepo Studio:

#### Layout, Theme & Lifecycle Hooks

| Hook | Signature | Behavior |
| --- | --- | --- |
| `useSizeType` | `(): Size` | Returns current card size: `'short' \| 'small' \| 'wide' \| 'large' \| 'giant'`. |
| `useWidgetSizePx` | `(size: Size): { width: number; height: number }` | Returns exact pixel dimensions for a given `Size`. |
| `useDarkMode` | `(): boolean` | Returns `true` when dark theme is active. The host also toggles `.dark` on `<html>` (`:root.dark`) and sets `color-scheme`. |
| `useWidgetVisible` | `(): boolean` | Returns `true` when the card is visible in its panel or desktop window. Pause UI timers (`setInterval`/`setTimeout`) when `false` or unmounted. |
| `useWidgetPreview` | `(): boolean` | Returns `true` for read-only views, including layout checks and catalog previews. Keep those views local. An installed widget or an interactive Studio browser draft returns `false`. In the draft, user clicks can open temporary settings and run provider actions. The provider may use `getPage()` only for declared origins. Installation, other permissions and recurring timers are separate. |
| `useWidgetLocale` | `(): 'en' \| 'zh'` | Returns the active Kepo UI language (`'en'` or `'zh'`). Also reflected on `<html lang>`. |
| `useCn` | `(): (...args: ClassValue[]) => string` | Merges class names (`clsx` + `tailwind-merge`). For object arguments, keys matching a `Size` (`short`, `small`, `wide`, `large`, `giant`) emit their class string only when matching the current `useSizeType()`. Use conditional expressions (`active && 'is-active'`) for boolean flags. |

#### State, Settings & Provider Hooks

| Hook | Signature | Behavior |
| --- | --- | --- |
| `useLocalData` | `<T>(key: string): T \| null` | Reads the current provider's `Storage.setLocal` cache, scoped to this instance. The cache is separate from ordinary storage and excluded from use-case sync. |
| `useStorage` | `<T>(key: string): [T \| null, (value: T \| null) => void]`<br>`<T>(key: string, initial: T): [T, (next: T \| ((prev: T) => T)) => void]` | Reads and writes per-instance storage shared with `provider.ts` `Storage`. Supports functional updates (`setVal(prev => ...)`). Applies optimistically and rolls back on write error. In Studio preview, updates work locally in memory without contacting the host or persisting. |
| `useConfig` | `<T>(name: string): T \| null`<br>`<T>(name: string, defaultValue: T): T` | Reads `field.value ?? field.defaultValue ?? defaultValue` for a key declared in `widget.json` `configs`. `select` fields return `string[]`. |
| `useConfigRaw` | `(name: string): unknown` | Returns the raw field definition/state object (`key`, `type`, `title`, `value`, `defaultValue`, `options`, `error`, `disable`, etc.) for a declared config key. |
| `useAction` | `(): <T = any, P = any>(actionName: string, params?: P) => Promise<T>` | Returns a caller that invokes `actions[actionName](params)` in `provider.ts`. Call `useAction()` unconditionally at component top level; guard invocations with `if (!preview)` (rejects with `READ_ONLY` in preview). |
| `useOpenSettings` | `(): () => Promise<void>` | Opens this widget's Settings window. Must be triggered from a direct user click (`onClick`) in a visible, installed card (not in preview or inside a popup). |

#### Popup Layer Hook

```ts
type PopupLayerType = 'browser' | 'custom'
type PopupLayerCloseReason = 'user-close' | 'completed' | 'cancelled' | 'host-reset'
type PopupLayerContext = Record<string, unknown>

type PopupLayerEvent =
  | {
      event: 'popupLayer:opened'
      popupLayerId: string
      type: PopupLayerType
      source: 'widget' | 'panel'
      context?: PopupLayerContext
      widgetId?: string
      panelRequestId?: string
    }
  | {
      event: 'popupLayer:closed'
      popupLayerId: string
      type: PopupLayerType
      source: 'widget' | 'panel'
      reason: PopupLayerCloseReason
      context?: PopupLayerContext
      widgetId?: string
      panelRequestId?: string
    }

interface PopupLayerHandle {
  popupLayerId: string
  close(reason?: PopupLayerCloseReason): Promise<void>
}

interface PopupLayerHookApi {
  openPopupLayer(
    type: 'browser',
    payload: { url?: string; context?: PopupLayerContext }
  ): Promise<PopupLayerHandle>
  openPopupLayer<TPayload extends Record<string, unknown> & { context?: PopupLayerContext }>(
    type: 'custom',
    payload: TPayload
  ): Promise<PopupLayerHandle>
  closePopupLayer(reason?: PopupLayerCloseReason): Promise<void>
  subscribeEvents(listener: (event: PopupLayerEvent) => void): () => void
}

interface WidgetOpenAction {
  verb: 'open' | 'view'
  target: string
  onOpen: () => void | Promise<void>
}

function usePopupLayer(action?: WidgetOpenAction): PopupLayerHookApi
```

- `'custom'` popup opens a native detail window rendering the widget's named `Popup` export. `payload` must be a plain JSON-serializable object `<= 512 KB`. Cannot open another popup from inside a popup. Pressing `Escape` closes it with `'user-close'`.
- `'browser'` popup opens a host-managed browser login dialog for an HTTPS `url` (no credentials or custom port) whose origin is declared in `permissions.network`, requiring `permissions.browser: true` and user browser grant. Only one browser popup can be active at a time (`BUSY` otherwise).

#### Primary window action

For an installed card with a named `Popup`, the host can put a single command above **Widget settings…** in the panel and pinned desktop menus. Supply a short destination (up to 64 characters). Use `open` with an app name or `view` with a particular report. The hook may receive `undefined` if the destination is unavailable. Opening a confirmation or a login window alone does not register a primary action.

```tsx
// Inside the card. The selection belongs to this widget instance.
const preview = useWidgetPreview()
const [problem, setProblem] = useState('')
const { openPopupLayer } = usePopupLayer({
  verb: 'open',
  target: 'Notes',
  onOpen: openNotebook
})
async function openNotebook() {
  if (preview) return
  try {
    await openPopupLayer('custom', { id: selectedNoteId })
    setProblem('')
  } catch {
    setProblem('Could not open Notes. Try again.')
  }
}
// Use openNotebook on the title button too. Render problem as an inline alert.
```

The callback stays in the mounted card. Send current selections as plain data when the user chooses the action. Preserve unsaved work on repeated opens. The host’s **…** menu opens settings for the originating card without replacing its editor.

#### Device, Files & AI Hooks

| Hook | Signature | Viewer-Specific Rules |
| --- | --- | --- |
| `useSystem` | `(): SystemApi & { command(command: 'openActivityMonitor' \| 'musicPlayPause' \| 'musicNext' \| 'musicPrevious'): Promise<string> }` | Requires widget visible and `!preview`. Max `4` concurrent device requests (`BUSY` if exceeded). `openActivityMonitor` (3 s cooldown) and `musicPlayPause`/`musicNext`/`musicPrevious` (250 ms cooldown) are viewer-only and require a direct user click. Music commands also require `'nowPlaying'` in `permissions.system`. Never call `read()` inside `setInterval` in `viewer.tsx`. |
| `useFiles` | `(): FilesApi` (`list`, `readText`, `readImage`, `createText`) | Requires widget visible, `!preview`, and user file/directory grant in Settings. `readImage(id, path?)` returns a `data:<mime>;base64,...` URI (JPEG/PNG/GIF/WebP/BMP/AVIF, `<= 8 MB`). Never poll `readText`/`list` inside `setInterval` in `viewer.tsx`. |
| `useAI` | `(): { complete(options: AiCallOptions): Promise<AiCompleteResult>; stream(options: AiCallOptions): Promise<AiStreamSession> }` | Requires `permissions.ai: true`, `!preview`, user AI enablement in Settings, and a signed-in Kepo account. Active streams cancel automatically on unmount. |

### Viewer HTML Shell, Links & Drag Behavior

- **Viewport shell**: `html, body, #root` are `100% × 100%`, `margin: 0`, `overflow: hidden`, `background: transparent`; `#root` has `position: relative; container-type: size` (CSS container queries work directly).
- **Links**: Clicking `<a href="https://...">` in an installed widget is intercepted by the host. The target origin **must** be declared in `permissions.network` (otherwise rejected with `REQUEST_DENIED`). Modifier-click (`Cmd`/`Ctrl`/`Alt`/`Shift`) forces opening in the system browser.
- **Card drag**: Dragging anywhere on the card moves/repositions the widget. Native inputs (`input`, `textarea`, `select`, `option`, `[role="slider"]`, `contentEditable`, `draggable="true"`) keep pointer gestures automatically. Add `data-panel-widget-no-drag=""` **only** on custom internal drag surfaces (e.g., a custom scrubber or drawing canvas), never on the card root.

---

## 3. Provider Runtime & `@kepoai/provider/api` Reference

Omit `provider.ts` (or leave it empty) for viewer-only widgets. Use `provider.ts` for background fetching, scheduled updates, remote API calls, browser page snapshots, or privileged provider actions.

### Module Contract

```ts
import { Storage, Config, $fetch, getPage, System, Files, AI } from '@kepoai/provider/api'
import type { EventProps, PopupLayerOpenedEventProps, PopupLayerClosedEventProps } from '@kepoai/provider/api'

async function sync() {
  // Shared refresh routine used by onCreated, onScheduled, and actions.retry
}

export default {
  actions: {
    async retry() {
      return sync()
    }
  },
  events: {
    async onCreated(_ctx: EventProps) {
      await sync()
    },
    async onScheduled(_ctx: EventProps) {
      await sync()
    }
  }
}
```

### Lifecycle Events

Kepo supports exactly **6** provider lifecycle events on `export default { events: { ... } }`:

| Event | Trigger Timing | Props Passed |
| --- | --- | --- |
| `onCreated` | Runs once during initial widget instance creation (when `created` is `false`). | `{ name: string; size: Size }` |
| `onScheduled` | Runs on each native schedule tick (`defaultSchedule` or user schedule), when the user clicks **Run now** in Widget Settings, after a successful `refreshAfterSave` request, or automatically after a user changes a device/file permission grant. A configured import may also request an initial run. Required whenever scheduling is used. | `ScheduledEventProps` with `name`, `size` and `trigger` (`timer`, `manual`, `afterSave`, `permission` or `import`) |
| `onShow` | Runs when an installed widget transitions from hidden/offscreen to visible in the viewport (card only, not popups). | `{ name: string; size: Size }` |
| `onHide` | Runs when an installed widget transitions from visible to hidden/offscreen or unmounts. | `{ name: string; size: Size }` |
| `onPopupLayerOpened` | Runs after a widget's `'custom'` or `'browser'` popup finishes opening. | `{ name: string; size: Size; event: 'popupLayer:opened'; popupLayerId: string; type: 'browser' \| 'custom'; source: 'widget'; context?: Record<string, unknown>; widgetId: string }` |
| `onPopupLayerClosed` | Runs when a widget's popup closes with reason `'user-close'`, `'completed'`, or `'cancelled'` (not fired on `'host-reset'`). Ideal for re-syncing after a `'browser'` login popup closes with `reason === 'completed'`. | `{ name: string; size: Size; event: 'popupLayer:closed'; popupLayerId: string; type: 'browser' \| 'custom'; source: 'widget'; reason: 'user-close' \| 'completed' \| 'cancelled'; context?: Record<string, unknown>; widgetId: string }` |

### Execution Model & Budgets

- Tasks for the same widget instance execute **serially** (one task at a time).
- Every invocation runs in a **fresh VM context** — module-level variables do not persist across runs. Always store state in `Storage`.
- Any lingering `setTimeout` / `setInterval` / `setImmediate` handles are cleared as soon as the task promise settles.
- **Task timeout**: `50 seconds` default; `180 seconds` if per-instance AI access is granted.
- **Host RPC cap**: Maximum `48` host calls (`http`, `device`, `page`, or starting an `ai` call) per task.
- **Console logging**: `console.log`/`info`/`warn`/`error`/`debug`/`trace` capture up to `40` entries per task (`300` chars each).

### Complete `@kepoai/provider/api` Exports

All 7 runtime exports from `@kepoai/provider/api`:

#### 1. `Storage`

```ts
Storage.get<T>(key: string): Promise<T | null>
Storage.get<T>(key: string, defaultValue: T): Promise<T>
Storage.set(key: string, value: any): Promise<void>
Storage.getLocal<T>(key: string): Promise<T | null>
Storage.setLocal(key: string, value: unknown): Promise<void>
Storage.del(key: string): Promise<void>
Storage.clear(): Promise<boolean>
```

Writes commit atomically when the task completes. Unrelated keys modified concurrently by the viewer are merged; conflicting writes to the same key reject with `PLUGIN_CHANGED`.

Use `Storage.setLocal` for provider results that must stay out of use-case sync. Read them in the viewer with `useLocalData`. Passing `null` removes one cache item. `Storage.clear()` and resetting the instance clear both stores. This cache shares the instance size limit and is readable by the widget. Keep credentials out of both stores.

#### 2. `Config`

```ts
Config.get<T extends Options>(key: string): Promise<ExcludeUndefined<T['value']> | null>
Config.get<T extends Options>(key: string, defaultValue: T['value']): Promise<ExcludeUndefined<T['value']>>
Config.set<T extends Options>(key: string, value: T['value']): Promise<boolean>
Config.getStruct<T extends Options>(key: string): Promise<ConfigField<T>>
Config.updateStruct<T extends Options>(key: string, patch: Partial<...>): Promise<boolean>
Config.setError(key: string, error: string): Promise<void>
```

- `Config.get(key, fallback)` resolves `field.value ?? field.defaultValue ?? fallback`. Passing an undeclared `key` throws `INVALID_OPTION`. Because `T` extends `Options` (`InputOption | SwitchOption | SelectOption | ButtonOption`), pass the option interface rather than a primitive type parameter — e.g. `await Config.get<InputOption>('repo', 'vercel/next.js')`, `await Config.get<SwitchOption>('includePrerelease', false)`, or `await Config.get<SelectOption>('range', ['7d'])`.
- `Config.updateStruct` patches any of the TypeScript-valid mutable properties: `title`, `options`, `placeholder`, `description`, `disabled`, `disable`, `error`, `value`, `defaultValue` and `multiple`.
- `Config.setError(key, message)` marks the field with an error state when `message` is non-empty and clears it when `""`.

#### 3. `$fetch`, `$fetch.raw` & Global `fetch`

```ts
interface SimpleFetchOptions {
  method?: 'GET' | 'POST' | 'HEAD'
  query?: Record<string, string | number | boolean | null | undefined>
  params?: Record<string, string | number | boolean | null | undefined>
  headers?: Record<string, string>
  body?: string | Record<string, unknown> | ArrayBuffer | Uint8Array
  responseType?: 'json' | 'text'
  timeout?: number
  minIntervalMs?: number
  cacheSearchDirectory?: boolean
}

interface SimpleFetchRawResponse<T> {
  status: number
  ok: boolean
  url: string
  headers: Record<string, string>
  data: T
}

$fetch<T = unknown>(url: string, options?: SimpleFetchOptions): Promise<T>
$fetch.raw<T = unknown>(url: string, options?: SimpleFetchOptions): Promise<SimpleFetchRawResponse<T>>
```

- Always pass a full `https://` URL whose origin is listed in `permissions.network`.
- `$fetch` throws `Error('REQUEST_FAILED')` on non-2xx responses; use `$fetch.raw` to inspect status codes and headers without throwing.
- **Allowed HTTP methods**: `GET`, `POST`, `HEAD` only (other methods reject with `REQUEST_DENIED`).
- Use `minIntervalMs` (1–5000 milliseconds) for a source with a shared request budget. Requests opting in share a queue across instances of the same plugin and origin. The queue rejects waits over ten seconds. A positive `timeout` in milliseconds can shorten the normal 15-second HTTP timeout.
- For localized search rows, put English text in `label`, `description` and `disabledReason` and Chinese text in `labelZh`, `descriptionZh` and `disabledReasonZh`. Keep the same `value` in every language. The selected row retains its text fields. The Chinese interface uses a static `zh.options[value]` first, then `labelZh`, then the default label. In the viewer, use `useWidgetLocale()` to show the corresponding selected name.
- Set `cacheSearchDirectory: true` only in `onSearch` for a public directory that returns a non-empty JSON array. Use a fixed HTTPS GET with no query, body, credentials or custom headers. The worker may reuse one successful response up to 2 MiB for five minutes within the same field and settings session. Redirects and responses with caching directives are excluded. Opening another session or losing the worker requires a new request. Always revalidate the chosen ID during refresh. Keep quote requests uncached.
- In `onSearch`, start independent GETs with `minIntervalMs` together and use `Promise.allSettled` to keep useful results if one source fails. The host can run up to three together. Each request still counts toward the job limit of 48 and uses its own permissions, pacing and timeout.
- With `minIntervalMs`, a 418, 429 or 503 response with `Retry-After` pauses paced requests from all cards of this plugin to the same origin. A withheld request throws an error with `code: 'REQUEST_THROTTLED'` and `retryAfterMs`. Wait for that interval before retrying.
- **Auto-parsing**: Plain object `body` is JSON-serialized with `content-type: application/json` (if unset). For form-encoded bodies in `$fetch`, pass `new URLSearchParams(...).toString()` with `'content-type': 'application/x-www-form-urlencoded'` (or use global `fetch`). Response is parsed as JSON when `responseType === 'json'` or when response `content-type` includes `json`; otherwise returned as `string`. For binary payloads or responses, use global `fetch(url, init)` (e.g. `await res.arrayBuffer()`).
- **Redirects & security**: Follows up to `4` `GET` redirect hops; **every hop's origin must be declared in `permissions.network`**. Non-`GET` redirects and HTTPS-to-HTTP downgrades are rejected. `authorization` headers are stripped on redirect hops; `set-cookie` is stripped from responses.
- **Forbidden request headers** (`REQUEST_DENIED`): `connection`, `host`, `cookie`, `proxy-authorization`, `content-length`, `transfer-encoding`, `upgrade`, `forwarded`, `x-forwarded-for`.
- **Limits**: URL `<= 8192` chars (no credentials, no custom port, no loopback/private IPs); request body `<= 512 KB`; response body `<= 4 MB` (`DATA_LIMIT`).

#### 4. `getPage()` (Browser Page Snapshot & Lazy-List Capture)

Reads rendered pages through the user's paired browser session (including signed-in pages). Requires `permissions.browser: true`, target origin in `permissions.network`, and user browser grant.

```ts
type ReadPlan = { waitFor?: string } & (
  | { rows?: never; key?: never; target?: never; scrolls?: never; end?: never }
  | { rows: string; key: string; target: number; scrolls?: number; end?: string }
)

interface Page {
  goto(url: string): Promise<{ url(): string }>
  url(): string | undefined
  content(plan?: ReadPlan): Promise<string>
  capture(plan?: ReadPlan): Promise<{
    url: string
    html: string
    stats: {
      first: number
      added: number[]
      rows: number
      bytes: number
      stop: 'current-page' | 'target' | 'end'
    }
  }>
}

const getPage: () => Promise<Page>
```

- **Call `await page.goto(url)` first** before calling `content()` or `capture()` (otherwise `INVALID_OPTION`).
- **Single-page snapshot**: `const html = await page.content({ waitFor })` returns a filtered HTML fragment (`<main>` including siblings, `<= 512 KB`).
- **Lazy-loaded list capture**: `const { url, html, stats } = await page.capture({ rows, key, target, scrolls, waitFor, end })`:
  - `rows`: CSS selector matching each whole record element. Only matched rows are returned in `html`.
  - `key`: CSS selector within each row pointing to a unique link or text used to deduplicate rows across scroll passes.
  - `target`: Desired number of unique rows (`1` to `200`).
  - `scrolls`: Max scroll passes (`0` to `10`, default `6`).
  - `waitFor`: Optional CSS selector to wait for before collecting.
  - `end`: Optional CSS selector indicating the end of the list (allows stopping cleanly with `stop: 'end'` when fewer than `target` rows exist).
  - Every selector string must be trimmed non-empty, `<= 512` UTF-8 bytes, with no control characters.
- **Capture failures** — Log `stats.first`, `stats.added`, `stats.rows` and `stats.stop` when available. `INCOMPLETE` covers a stalled, short or oversized capture. `PAGE_CHANGED` means the page navigated. Stop on `TAB_RELEASED` or `CANCELLED`. A timeout or incomplete capture cannot establish an empty list or a signed-out session.
- **Browser access** — Kepo handles pairing, browser availability and widget browser grants (`NOT_PAIRED`, `BROWSER_OFFLINE`, `BROWSER_DENIED`). Leave these prompts to the host. `ACCESS_REQUIRED` indicates restricted extension access to the target site. Ask for website sign-in only when confirmed by the site's own authentication state. On sign-out, remove the account's private content.
- **HTML parsing**: `provider.ts` has no `DOMParser`. Parse tags and attributes directly from the returned HTML string, preserving record boundaries and order.

#### 5. `System`

```ts
System.capabilities(): Promise<SystemCapabilities>
System.read(metrics: readonly ['system', ...Metric[]]): Promise<SystemSnapshot>
System.read(metrics: readonly Metric[]): Promise<Partial<SystemSnapshot>>
System.command(command: 'uptime' | 'systemVersion'): Promise<string>
```

`openActivityMonitor` and music playback commands are viewer-only (`useSystem().command(...)`) and fail with `LOCAL_ACCESS` in `provider.ts`.

#### 6. `Files`

```ts
Files.list(id: string, path?: string): Promise<{ name: string; kind: 'file' | 'directory' }[]>
Files.readText(id: string, path?: string): Promise<string>
Files.createText(id: string, path: string, text: string): Promise<void>
```

`readImage` is available only on `useFiles()` in `viewer.tsx`, not on `Files` in `provider.ts`.

#### 7. `AI`

```ts
interface AiMessage {
  role: 'system' | 'user' | 'assistant'
  content: string
}

interface AiCallOptions {
  prompt?: string
  messages?: AiMessage[]
  system?: string
  temperature?: number
  maxOutputTokens?: number
  metadata?: Record<string, unknown>
}

interface AiUsage {
  input: number
  output: number
  cacheInput: number
  reasoning: number
}

interface AiQuotaSnapshot {
  total: number
  remaining: number
  cycle: {
    startAt: string | null
    endAt: string | null
    nextRefreshAt: string | null
    overdrawn: boolean
  }
}

interface AiCompleteResult {
  text: string
  usage: AiUsage
  quota: AiQuotaSnapshot
  source: string
  requestId: string
}

interface AiStreamSession {
  textStream: AsyncIterable<string>
  done: Promise<AiCompleteResult>
  cancel(): void
}

AI.complete(options: AiCallOptions): Promise<AiCompleteResult>
AI.stream(options: AiCallOptions): Promise<AiStreamSession>
```

- Requires `permissions.ai: true`, per-instance user enablement in Settings, and a signed-in Kepo account.
- Input payload `<= 256 KB`; max `8` concurrent streams host-wide; stream lifetime `180 s`; max stream buffer `4 MB`.
- Common error codes on `error.code`: `'AI_ACCESS'`, `'SIGN_IN_REQUIRED'`, `'BILLING_POINTS_EXHAUSTED'`, `'BILLING_PRO_REQUIRED'`, `'BUSY'`, `'TIMEOUT'`, `'CANCELLED'`.

---

## 4. Permissions Reference

Declare the smallest set of permissions required in `widget.json`. Unknown keys inside `permissions` are rejected.

```json
{
  "permissions": {
    "system": ["cpu", "memory", "nowPlaying"],
    "commands": ["musicPlayPause", "musicNext", "musicPrevious"],
    "files": [
      { "id": "notes", "kind": "directory", "access": "readCreate", "extensions": ["md", "txt"] }
    ],
    "network": ["https://api.example.com", "https://cdn.example.com"],
    "ai": false,
    "browser": false
  }
}
```

Use `"permissions": {}` when no external network, system metrics, files, commands, browser, or AI capabilities are needed.

### `permissions.system` (15 Metrics)

Must be unique strings from this exact list:

| Metric | User Grant Needed? | Returned Snapshot Fields |
| --- | --- | --- |
| `"system"` | No (declaration suffices) | `platform` (`'macos' \| 'windows'`), `uptime`, `boot?`, `thermal?`, `lowPower?`, `ram`, `cores`, `os`, `chip?`, `model?` |
| `"cpu"` | No | `uptime`, `ticks?: [number, number, number][]`, `load?: number[]`, `cores` |
| `"memory"` | No | `ram`, `apps?`, `compressed?`, `wired?`, `files?`, `pressure?`, `swap?`, `usedPhysical?` |
| `"network"` | No | `uptime`, `network?: { interface: string; index: number; rx: number; tx: number }` |
| `"disk"` | No | `uptime`, `volume?: { capacity: number; available: number }`, `devices?: Record<string, [number, number]>` |
| `"gpu"` | No | `gpu?: { usage: number; renderer?: number; tiler?: number }` |
| `"battery"` | No | `battery?: { present: boolean; percent?: number; cycles?: number; ac?: boolean; charging?: boolean; charged?: boolean; minutes?: number; capacityRatio?: number }`, `lowPower?` |
| `"audio"` | No | `audio?: { volume?: number; muted?: boolean }` |
| `"brightness"` | No | `brightness?: { percent: number }[]` |
| `"processes"` | **Yes** (Settings toggle) | `processes?: { count: number; memory: ProcessRow[]; cpu: ProcessRow[] }` where `ProcessRow = { name: string; pid: number; rss: number; cpu?: number }` |
| `"accessories"` | **Yes** (Settings toggle) | `accessories?: { name: string; type: 'keyboard' \| 'mouse' \| 'trackpad' \| 'headphones' \| 'other'; battery?: number; charging?: boolean }[]` (connected devices only; `[]` is valid) |
| `"nowPlaying"` | **Yes** (Settings + OS consent) | `nowPlaying?: { title: string; artist?: string; album?: string; playing: boolean; duration?: number; position?: number; artwork?: string; source?: 'apple-music' \| 'spotify' } \| null` (`null` when idle) |
| `"calendar"` | **Yes** (Settings + OS consent) | `calendar?: { title: string; start: number; end: number; allDay: boolean }[]` (up to `12` upcoming/ongoing events within 24 h; Unix ms) |
| `"reminders"` | **Yes** (Settings + OS consent) | `reminders?: { title: string; due?: number }[]` (up to `12` incomplete tasks; `due` in Unix ms) |
| `"location"` | **Yes** (Settings + OS consent) | `location?: { latitude: number; longitude: number; city?: string }` (coarse, rounded to `0.1°`; read on demand without storing location) |

- **Per-metric issue reporting**: For device metrics (`accessories`, `audio`, `brightness`, `nowPlaying`, `calendar`, `reminders`, `location`), a failed read omits that field and sets `snapshot.issues?.[metric]` to `'unsupported' | 'denied' | 'unavailable'` without failing other requested metrics. Distinguish missing/issue states from empty arrays (`[]`) and zero (`0`).
- **Reading rules**: `read(metrics)` requires a non-empty array of unique metrics, all declared in `permissions.system` (otherwise throws `LOCAL_ACCESS`).

### `permissions.commands` (6 Allowlisted Commands)

Must be unique strings from this exact list (all require a user grant in Settings):

| Command | Context | Grant Binding | Result / Limits |
| --- | --- | --- | --- |
| `"uptime"` | Viewer & Provider | Command grant | Trimmed stdout string (`<= 4096` bytes, 4 s timeout). |
| `"systemVersion"` | Viewer & Provider | Command grant | Trimmed OS version string (`<= 4096` bytes, 4 s timeout). |
| `"openActivityMonitor"` | **Viewer only** (click, 3 s cooldown) | Command grant | Launches Activity Monitor. |
| `"musicPlayPause"` | **Viewer only** (click, 250 ms cooldown) | Shares `"nowPlaying"` grant (must also declare `"nowPlaying"` in `permissions.system`) | Toggles playback (macOS); returns `"ok"`. |
| `"musicNext"` | **Viewer only** (click, 250 ms cooldown) | Shares `"nowPlaying"` grant (must also declare `"nowPlaying"` in `permissions.system`) | Next track (macOS); returns `"ok"`. |
| `"musicPrevious"` | **Viewer only** (click, 250 ms cooldown) | Shares `"nowPlaying"` grant (must also declare `"nowPlaying"` in `permissions.system`) | Previous track (macOS); returns `"ok"`. |

### `permissions.files`

Maximum `16` file rules. Each rule defines a logical handle that the user binds to a real file or directory in Widget Settings:

```json
{
  "id": "workspace_notes",
  "kind": "directory",
  "access": "readCreate",
  "extensions": ["md", "txt", "json"]
}
```

| Field | Rules |
| --- | --- |
| `id` | Unique across `files`, `1–64` chars, `[A-Za-z0-9_-]` only, not `__proto__`/`constructor`/`prototype`. |
| `kind` | `"file"` or `"directory"`. |
| `access` | `"read"`, `"create"`, or `"readCreate"`. |
| `extensions` | Optional array of up to `32` unique extensions, each `1–16` ASCII alphanumeric chars (no leading dot, matched case-insensitively). |

**Write/Create Restrictions**:
- `"file"` rules only allow `access: "read"`.
- `"create"` and `"readCreate"` rules **must** use `kind: "directory"` AND declare a non-empty `extensions` list containing **only**: `"txt"`, `"md"`, `"json"`, `"jsonl"`, `"csv"`, `"log"`.

**Runtime File Limits**:
- Paths are relative to the user-selected handle (for `kind: "file"`, omit `path` or pass `""`). Max `1024` UTF-8 bytes, max `16` `/` segments, no `\`, `.`, `..`, empty segments, or control chars. Symlinks and multi-hard-link files are rejected.
- `readText`: UTF-8 only, `<= 1 MB`.
- `readImage` (`useFiles()` in viewer only): JPEG/PNG/GIF/WebP/BMP/AVIF, `<= 8 MB`, returns `data:<mime>;base64,...`.
- `list`: directories with `"read"` or `"readCreate"`, returns up to `1000` entries matching `extensions`.
- `createText`: directories with `"create"` or `"readCreate"`, `<= 1 MB`, filename cannot start with `.`, **never overwrites** existing files (`FILE_EXISTS`).

### `permissions.network`

- Array of up to `32` unique **exact public HTTPS origins**: `https://<hostname>` (no path, no trailing slash, no custom port, no wildcards, no credentials, no IP literals, no `http://`).
- Applies to **all** network access:
  1. Provider `$fetch` / `fetch` URLs and every `GET` redirect target.
  2. Browser `getPage().goto(url)` and `openPopupLayer('browser', { url })` targets.
  3. Remote HTTPS `<img>` hosts rendered in `viewer.tsx` (enforced by viewer CSP; note that Studio preview blocks all remote HTTPS images).
  4. Clickable `<a href="https://...">` links in `viewer.tsx`.

### `permissions.ai` & `permissions.browser`

- `ai` (`boolean`, default `false`): Enables per-instance AI opt-in in Widget Settings for `useAI()` and `AI`.
- `browser` (`boolean`, default `false`): Enables browser access for `getPage()` and `openPopupLayer('browser', ...)`. Always pair with the exact target origins in `permissions.network`.

### Runtime Grant Handling (`capabilities()`)

Permissions in `widget.json` declare what the widget can request. Kepo checks the actual grant on each protected operation. Read required metrics directly, for example `await system.read(['calendar'])`. Use `capabilities()` to choose optional metrics. It reports only declared system metrics and never probes hardware or opens permission dialogs. A rejected check gives no grant decision.

| Result | Widget behavior |
| --- | --- |
| A valid value, including `0`, `[]` or `nowPlaying: null` | Replace the earlier value. Show a stopped player when the current track is null. |
| `issues[metric] === 'unavailable'` or a temporary host interruption | Apply successful fields. Retain the affected field only for the same authorized input. Let Kepo handle recovery and any persistent interruption notice. |
| `issues[metric] === 'unsupported'` | Mark that feature unsupported or omit it. Keep the remaining features usable. |
| `caps[metric] === false` or `issues[metric] === 'denied'` | Stop using that capability and discard its private values, including late replies. Keep independent content available. Leave permission prompts to Kepo. |
| `LOCAL_ACCESS` | Stop the affected operation and withhold its private data. Undeclared requests and invalid paths can also produce this code. Leave the permission diagnosis to Kepo. |

- In `viewer.tsx`, read only while visible and outside read-only preview. Discard cancelled or outdated results. Do not poll grants, check before every read, or automatically repeat a command or file write.
- Kepo refreshes affected widgets on grant changes and triggers `onScheduled` when applicable. Keep manual and scheduled refresh paths intact.
- Existing local grants are preserved across widget updates only if the updated `permissions` do not expand beyond the previous policy.

---

## 5. Native Scheduling (`defaultSchedule`)

Only provider widgets may set `defaultSchedule` (viewer-only widgets must omit it or use `""`).

Kepo's scheduler supports exactly **3 built-in modes** and canonicalizes input into these formats:

| Mode | Canonical Format | Range & Accepted Shorthands |
| --- | --- | --- |
| **Manual only** | Omit or `""` | Runs only on `onCreated`, manual **Run now**, actions, or other events. |
| **Interval — Seconds** | `@every Ns`<br>`@every Ns DAYS` | `N` in `1..59` (no leading zero). Omit `DAYS` for every day; otherwise comma-separated uppercase weekdays (e.g. `@every 10s MON,TUE,WED,THU,FRI`). Accepts `MON-FRI`, `1-5`, `*`. Session timer (in-memory; skips off-days and resumes at local midnight). |
| **Interval — Minutes** | `*/N * * * DAYS` | `N` in `1..59`. Example: `*/15 * * * MON,TUE,WED,THU,FRI,SAT,SUN`. Accepts `* * * * *` (`*/1`) and `*/15 * * * *` (all 7 days). Staggered per instance across the period. |
| **Interval — Hours** | `0 */N * * DAYS` | `N` in `1..23`. Example: `0 */2 * * MON,TUE,WED,THU,FRI,SAT,SUN`. Accepts `0 * * * *` (`0 */1`) and `0 */4 * * *`. Staggered per instance across the period. |
| **Fixed Local Time** | `M H * * DAYS` | `M` in `0..59`, `H` in `0..23` (device local time). Example: `0 8 * * MON,TUE,WED,THU,FRI` (08:00 weekdays), `30 21 * * MON,TUE,WED,THU,FRI,SAT,SUN` (21:30 daily). Accepts `0 8 * * *` and `0 9 * * 1-5`. |

**Weekday tokens** (canonicalized to uppercase `MON,TUE,WED,THU,FRI,SAT,SUN`): `MON`/`1`, `TUE`/`2`, `WED`/`3`, `THU`/`4`, `FRI`/`5`, `SAT`/`6`, `SUN`/`0`/`7`, ranges (`MON-FRI`), or `*`.

**Validation & runtime rules**:
- Custom cron features outside the 3 modes are rejected: no 6-field crons, no day-of-month or month values other than `*` (e.g. `15 0 1 * *`), no hour windows (e.g. `*/10 8-21 * * MON`), no `@every 60s` or `@every 1m`, and no `0 */24 * * *`.
- `events.onScheduled` must be implemented in `provider.ts` when a schedule is set.
- Missed schedule ticks during sleep or restart collapse into at most one `onScheduled` run.

---

## 6. Compile, Sandbox & Bundle Constraints

### Compilation & Type Checking

- **Compiler**: TypeScript + automatic JSX transform (`react-jsx`) for `viewer.tsx`, TypeScript for `provider.ts`, target `ES2022` with `strictNullChecks: true`.
- **Zero unresolved identifiers**: Every React hook (`useState`, `useEffect`, etc.), Kepo hook, and provider API must be explicitly imported.
- **Static checks enforced by Studio**:
  - `viewer.tsx` and `provider.ts` (when non-empty) must each have a `default` export.
  - `viewer.tsx` must never reference browser network APIs (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `WebTransport`, `navigator.sendBeacon`) or `$fetch` — doing so blocks installation.
  - `viewer.tsx` must not call `useAction()`, `useSystem().read()`, or `useFiles().readText()`/`list()` inside `setInterval`.
  - `viewer.tsx` and `style.css` must not use pulsing/breathing status animations (`animate-pulse`, `animate-ping`, or `@keyframes`/`animation` names containing `pulse`, `ping`, `breathe`, or `blink`).
  - `configEvents` keys must exist in `configs` with callbacks supported by that field. A button needs `onClick`, search filters need `onSearch` and an initially empty select needs `onSearch` or `onLoad`.
  - String-literal keys passed to `useConfig` / `useConfigRaw` / `Config.*` must exist in `widget.json` `configs`; action names passed to `useAction()` must exist on `provider.ts` `actions`; `page.content()` / `page.capture()` require `permissions.browser: true` and non-empty `permissions.network`.

### Import Allowlists

- **`viewer.tsx` runtime imports**: `react`, `react-dom`, `react/jsx-runtime`, `@kepoai/ui/hooks`. Any other runtime import throws `UNSUPPORTED_MODULE`.
- **`provider.ts` runtime imports**: `@kepoai/provider/api` and these 20 Node built-in modules only (with or without `node:` prefix):
  `assert`, `assert/strict`, `buffer`, `crypto`, `events`, `path`, `path/posix`, `punycode`, `querystring`, `stream`, `stream/consumers`, `stream/promises`, `stream/web`, `string_decoder`, `timers`, `timers/promises`, `url`, `util`, `util/types`, `zlib`.
  All other Node built-ins (`fs`, `net`, `http`, `https`, `child_process`, `os`, `worker_threads`, etc.) and third-party packages throw `UNSUPPORTED_FEATURE`.

### Sandbox Restrictions

- **Viewer iframe**: `default-src 'none'; connect-src 'none'; frame-src 'none'; form-action 'none'; object-src 'none'; base-uri 'none'`. In Studio preview, remote HTTPS images are blocked (`img-src` allows only `data:`, `blob:`, and packaged assets); once installed, `img-src` allows origins declared in `permissions.network`.
- **Provider worker**: OS-sandboxed Node process with no direct network or filesystem access, `96 MB` heap limit, and dynamic code generation disabled (`eval`, `new Function`, and WebAssembly fail).
- **Provider globals**: `console`, `ASSETS_PATH`, `Buffer`, `TextEncoder`, `TextDecoder`, `URL`, `URLSearchParams`, `DOMException`, `AbortController`, `AbortSignal`, `Headers`, `Response`, `Request`, `Blob`, `FormData`, `crypto`, `atob`, `btoa`, `structuredClone`, `setTimeout`, `clearTimeout`, `setInterval`, `clearInterval`, `queueMicrotask`, `fetch`.
- **No DOM in provider**: `DOMParser`, `window`, and `document` are unavailable in `provider.ts`. Parse HTML/XML strings in pure JavaScript/TypeScript.

### Folder Layout ↔ Single-File `studio.json` Mapping

A multi-file widget folder maps directly to a single `studio.json` object (no unknown fields allowed):

| Folder File | `studio.json` Field(s) | Notes |
| --- | --- | --- |
| `widget.json` | `name`, `description`, `sizes`, `configs`, `permissions?`, `defaultSchedule?`, `siteIcon?` | Merged at top level of `studio.json`. |
| `viewer.tsx` | `viewer` (`string`) | Required, non-empty TSX source. |
| `style.css` | `css` (`string`) | Complete CSS string (`""` if inline styles only). |
| `provider.ts` | `provider` (`string`) | Full TS source, or `""` for viewer-only widgets. |

```json
{
  "name": "Example Widget",
  "description": "Compact summary.",
  "sizes": ["small", "wide"],
  "configs": [],
  "permissions": {},
  "viewer": "import { useSizeType } from '@kepoai/ui/hooks'\nexport default function Widget() { ... }",
  "css": "* { box-sizing: border-box; }",
  "provider": ""
}
```
