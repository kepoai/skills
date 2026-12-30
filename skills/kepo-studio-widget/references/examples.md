# Kepo Studio Widget Examples

Three complete, copy-ready Kepo Studio widget projects following the 4-file folder layout (`widget.json`, `viewer.tsx`, `style.css`, and optional `provider.ts`). Each example targets its declared sizes and supports light and dark themes with `:root.dark`.

For the authoring workflow, see [SKILL.md](../SKILL.md). For full hook, provider API, permission, and schedule contracts, see [sdk-and-permissions.md](./sdk-and-permissions.md). If importing a single-file `studio.json` bundle instead of separate files, place `viewer.tsx`, `style.css`, and `provider.ts` contents in the `viewer`, `css`, and `provider` string fields alongside the `widget.json` metadata (`""` for `provider` on viewer-only widgets).

---

## Example 1: Focus Sprint (Viewer-Only Interactive Multi-Size Widget)

Demonstrates a self-contained viewer widget with no background runtime:

- **Viewer-only contract**: `provider.ts` is omitted, `permissions` is `{}`, `configs` is `[]`, and `defaultSchedule` is omitted.
- **Responsive layout**: `useSizeType()` genuinely reflows between `small` (`174×174`) and `wide` (`356×174`).
- **Local persistence**: `useStorage()` stores timer state and daily sprint completions interactively in Studio preview and persistently after desktop installation.
- **Visibility-aware timer**: `useWidgetVisible()` stops the UI countdown interval whenever the widget is hidden or unmounted and catches up accurately from `endsAt` when shown again.
- **Visual hygiene**: `:root.dark` tokens, `box-sizing: border-box`, tabular numerals, no pulsing/breathing status dots, and no sheen/sweep animations.

### `widget.json`

```json
{
  "name": "Focus Sprint",
  "description": "Compact focus and break countdown timer with daily sprint tracking across small and wide sizes.",
  "sizes": ["small", "wide"],
  "configs": [],
  "permissions": {}
}
```

### `viewer.tsx`

```tsx
import { useEffect, useState } from 'react'
import { useSizeType, useStorage, useWidgetVisible } from '@kepoai/ui/hooks'

type PresetId = 'focus25' | 'focus50' | 'break5'

interface Preset {
  id: PresetId
  shortLabel: string
  phase: 'Focus' | 'Break'
  durationSec: number
}

interface FocusState {
  preset: PresetId
  remainingSec: number
  running: boolean
  endsAt: number | null
  completedToday: number
  completedDate: string
}

const PRESETS: readonly Preset[] = [
  { id: 'focus25', shortLabel: '25m', phase: 'Focus', durationSec: 25 * 60 },
  { id: 'focus50', shortLabel: '50m', phase: 'Focus', durationSec: 50 * 60 },
  { id: 'break5', shortLabel: '5m', phase: 'Break', durationSec: 5 * 60 }
]

const DAILY_GOAL = 4
const STORAGE_KEY = 'focus_sprint_state_v1'

const INITIAL_STATE: FocusState = {
  preset: 'focus25',
  remainingSec: PRESETS[0].durationSec,
  running: false,
  endsAt: null,
  completedToday: 0,
  completedDate: ''
}

function todayKey(now = new Date()): string {
  const year = now.getFullYear()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const day = String(now.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

function getPreset(id: PresetId): Preset {
  return PRESETS.find((item) => item.id === id) ?? PRESETS[0]
}

function formatClock(totalSec: number): string {
  const clamped = Math.max(0, Math.ceil(totalSec))
  const minutes = Math.floor(clamped / 60)
  const seconds = clamped % 60
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
}

export default function FocusSprintWidget() {
  const size = useSizeType()
  const visible = useWidgetVisible()
  const [state, setState] = useStorage<FocusState>(STORAGE_KEY, INITIAL_STATE)
  const [nowMs, setNowMs] = useState<number>(() => Date.now())

  useEffect(() => {
    if (!visible || !state.running || state.endsAt === null) return

    let cancelled = false
    const targetEnd = state.endsAt

    const syncTick = () => {
      if (cancelled) return
      const now = Date.now()
      setNowMs(now)
      if (now >= targetEnd) {
        setState((prev) => {
          if (!prev.running || prev.endsAt === null || Date.now() < prev.endsAt) {
            return prev
          }
          const date = todayKey()
          const priorDone = prev.completedDate === date ? prev.completedToday : 0
          const finishedFocus = prev.preset !== 'break5'
          const nextPreset: PresetId = finishedFocus ? 'break5' : 'focus25'
          return {
            preset: nextPreset,
            remainingSec: getPreset(nextPreset).durationSec,
            running: false,
            endsAt: null,
            completedToday: finishedFocus ? priorDone + 1 : priorDone,
            completedDate: date
          }
        })
      }
    }

    syncTick()
    const timer = setInterval(syncTick, 250)
    return () => {
      cancelled = true
      clearInterval(timer)
    }
  }, [visible, state.running, state.endsAt, setState])

  const activePreset = getPreset(state.preset)
  const currentDate = todayKey(new Date(nowMs))
  const completedToday = state.completedDate === currentDate ? state.completedToday : 0
  const liveRemainingSec =
    state.running && state.endsAt !== null
      ? Math.max(0, Math.ceil((state.endsAt - nowMs) / 1000))
      : state.remainingSec

  const progress =
    activePreset.durationSec > 0
      ? Math.min(1, Math.max(0, 1 - liveRemainingSec / activePreset.durationSec))
      : 0
  const isBreak = activePreset.phase === 'Break'
  const clockText = formatClock(liveRemainingSec)
  const canReset = state.running || liveRemainingSec !== activePreset.durationSec

  const handleToggle = () => {
    const now = Date.now()
    setNowMs(now)
    setState((prev) => {
      const preset = getPreset(prev.preset)
      if (prev.running && prev.endsAt !== null) {
        const left = Math.max(1, Math.ceil((prev.endsAt - now) / 1000))
        return { ...prev, remainingSec: left, running: false, endsAt: null }
      }
      const duration = prev.remainingSec > 0 ? prev.remainingSec : preset.durationSec
      return {
        ...prev,
        remainingSec: duration,
        running: true,
        endsAt: now + duration * 1000
      }
    })
  }

  const handleReset = () => {
    setState((prev) => ({
      ...prev,
      remainingSec: getPreset(prev.preset).durationSec,
      running: false,
      endsAt: null
    }))
  }

  const handleSelectPreset = (nextId: PresetId) => {
    const nextPreset = getPreset(nextId)
    setState((prev) => ({
      ...prev,
      preset: nextPreset.id,
      remainingSec: nextPreset.durationSec,
      running: false,
      endsAt: null
    }))
  }

  const handleCyclePreset = () => {
    const index = PRESETS.findIndex((item) => item.id === activePreset.id)
    const next = PRESETS[(index + 1) % PRESETS.length]
    handleSelectPreset(next.id)
  }

  const toneClass = isBreak ? 'fs-tone-break' : 'fs-tone-focus'

  if (size === 'wide') {
    const radius = 50
    const circumference = 2 * Math.PI * radius
    const strokeOffset = circumference * (1 - progress)

    return (
      <div className={`fs-card fs-card--wide ${toneClass}`}>
        <div className="fs-ring-col">
          <div className="fs-ring-wrap">
            <svg
              className="fs-ring-svg"
              viewBox="0 0 120 120"
              aria-hidden="true"
            >
              <circle className="fs-ring-track" cx="60" cy="60" r={radius} />
              <circle
                className="fs-ring-fill"
                cx="60"
                cy="60"
                r={radius}
                strokeDasharray={circumference}
                strokeDashoffset={strokeOffset}
              />
            </svg>
            <div className="fs-ring-center">
              <span className="fs-ring-phase">{activePreset.phase}</span>
              <span className="fs-ring-clock">{clockText}</span>
              <span className="fs-ring-state">
                {state.running ? 'Running' : 'Ready'}
              </span>
            </div>
          </div>
        </div>

        <div className="fs-controls-col">
          <div className="fs-goal-block">
            <div className="fs-goal-row">
              <span className="fs-goal-label">Today</span>
              <span className="fs-goal-count">
                {completedToday} / {DAILY_GOAL}
              </span>
            </div>
            <div className="fs-goal-bars" aria-hidden="true">
              {Array.from({ length: DAILY_GOAL }, (_, index) => (
                <span
                  key={index}
                  className={
                    index < completedToday
                      ? 'fs-goal-bar fs-goal-bar--done'
                      : 'fs-goal-bar'
                  }
                />
              ))}
            </div>
          </div>

          <div className="fs-presets" role="group" aria-label="Timer preset">
            {PRESETS.map((preset) => (
              <button
                key={preset.id}
                type="button"
                className={
                  preset.id === activePreset.id
                    ? 'fs-preset-btn fs-preset-btn--active'
                    : 'fs-preset-btn'
                }
                onClick={() => handleSelectPreset(preset.id)}
              >
                {preset.shortLabel}
              </button>
            ))}
          </div>

          <div className="fs-actions">
            <button
              type="button"
              className="fs-btn fs-btn--primary"
              onClick={handleToggle}
            >
              {state.running ? 'Pause' : 'Start'}
            </button>
            <button
              type="button"
              className="fs-btn fs-btn--secondary"
              disabled={!canReset}
              onClick={handleReset}
            >
              Reset
            </button>
          </div>
        </div>
      </div>
    )
  }

  return (
    <div className={`fs-card fs-card--small ${toneClass}`}>
      <div className="fs-header">
        <button
          type="button"
          className="fs-phase-btn"
          onClick={handleCyclePreset}
          title="Switch timer preset"
        >
          {activePreset.phase} · {activePreset.shortLabel}
        </button>
        <span className="fs-count-chip">
          {completedToday}/{DAILY_GOAL}
        </span>
      </div>

      <div className="fs-small-center">
        <div className="fs-clock">{clockText}</div>
        <div className="fs-bar-track" aria-hidden="true">
          <div
            className="fs-bar-fill"
            style={{ width: `${Math.round(progress * 100)}%` }}
          />
        </div>
      </div>

      <div className="fs-actions">
        <button
          type="button"
          className="fs-btn fs-btn--primary"
          onClick={handleToggle}
        >
          {state.running ? 'Pause' : 'Start'}
        </button>
        <button
          type="button"
          className="fs-btn fs-btn--secondary"
          disabled={!canReset}
          onClick={handleReset}
        >
          Reset
        </button>
      </div>
    </div>
  )
}
```

### `style.css`

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --fs-bg: #f8f7f4;
  --fs-surface: #eceae4;
  --fs-surface-hover: #e2dfd7;
  --fs-border: rgba(24, 24, 27, 0.08);
  --fs-ink: #18181b;
  --fs-muted: #66645e;
  --fs-accent: #d9532f;
  --fs-accent-ink: #ffffff;
  --fs-accent-soft: rgba(217, 83, 47, 0.12);
  --fs-break: #1f7a63;
  --fs-break-soft: rgba(31, 122, 99, 0.13);
}

:root.dark {
  --fs-bg: #17171a;
  --fs-surface: #232329;
  --fs-surface-hover: #2c2c34;
  --fs-border: rgba(255, 255, 255, 0.09);
  --fs-ink: #f4f4f6;
  --fs-muted: #a1a1aa;
  --fs-accent: #f06a44;
  --fs-accent-ink: #141210;
  --fs-accent-soft: rgba(240, 106, 68, 0.18);
  --fs-break: #34b391;
  --fs-break-soft: rgba(52, 179, 145, 0.18);
}

.fs-tone-focus {
  --fs-active: var(--fs-accent);
  --fs-active-soft: var(--fs-accent-soft);
}

.fs-tone-break {
  --fs-active: var(--fs-break);
  --fs-active-soft: var(--fs-break-soft);
}

.fs-card {
  width: 100%;
  height: 100%;
  background: var(--fs-bg);
  color: var(--fs-ink);
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', sans-serif;
  user-select: none;
  overflow: hidden;
}

.fs-card--small {
  padding: 12px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 8px;
}

.fs-card--wide {
  padding: 14px;
  display: grid;
  grid-template-columns: 122px minmax(0, 1fr);
  gap: 14px;
  align-items: center;
}

.fs-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  min-width: 0;
}

.fs-phase-btn {
  appearance: none;
  border: none;
  border-radius: 6px;
  background: var(--fs-active-soft);
  color: var(--fs-active);
  font-size: 11px;
  font-weight: 600;
  line-height: 1;
  padding: 5px 7px;
  cursor: pointer;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  min-width: 0;
}

.fs-phase-btn:hover {
  filter: brightness(0.96);
}

.fs-count-chip {
  font-size: 11px;
  font-weight: 600;
  color: var(--fs-muted);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
  flex-shrink: 0;
}

.fs-small-center {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-width: 0;
}

.fs-clock {
  font-size: 32px;
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.03em;
  font-variant-numeric: tabular-nums;
}

.fs-bar-track {
  width: 100%;
  height: 4px;
  border-radius: 999px;
  background: var(--fs-surface);
  overflow: hidden;
}

.fs-bar-fill {
  height: 100%;
  border-radius: 999px;
  background: var(--fs-active);
  transition: width 180ms ease;
}

.fs-ring-col {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
}

.fs-ring-wrap {
  position: relative;
  width: 116px;
  height: 116px;
}

.fs-ring-svg {
  width: 116px;
  height: 116px;
  display: block;
  transform: rotate(-90deg);
}

.fs-ring-track {
  fill: none;
  stroke: var(--fs-surface);
  stroke-width: 7;
}

.fs-ring-fill {
  fill: none;
  stroke: var(--fs-active);
  stroke-width: 7;
  stroke-linecap: round;
  transition: stroke-dashoffset 200ms ease;
}

.fs-ring-center {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  text-align: center;
}

.fs-ring-phase {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--fs-active);
}

.fs-ring-clock {
  font-size: 24px;
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.02em;
  font-variant-numeric: tabular-nums;
}

.fs-ring-state {
  font-size: 10px;
  color: var(--fs-muted);
}

.fs-controls-col {
  height: 100%;
  min-width: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 10px;
}

.fs-goal-block {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}

.fs-goal-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
}

.fs-goal-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--fs-ink);
}

.fs-goal-count {
  font-size: 12px;
  font-weight: 600;
  color: var(--fs-muted);
  font-variant-numeric: tabular-nums;
}

.fs-goal-bars {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 5px;
}

.fs-goal-bar {
  height: 5px;
  border-radius: 999px;
  background: var(--fs-surface);
}

.fs-goal-bar--done {
  background: var(--fs-active);
}

.fs-presets {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 4px;
  padding: 3px;
  border-radius: 9px;
  background: var(--fs-surface);
}

.fs-preset-btn {
  appearance: none;
  border: none;
  border-radius: 6px;
  height: 24px;
  background: transparent;
  color: var(--fs-muted);
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  padding: 0 4px;
  min-width: 0;
}

.fs-preset-btn:hover {
  color: var(--fs-ink);
}

.fs-preset-btn--active {
  background: var(--fs-bg);
  color: var(--fs-ink);
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.08);
}

.fs-actions {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}

.fs-btn {
  appearance: none;
  border: none;
  border-radius: 8px;
  height: 30px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  padding: 0 10px;
  transition: background-color 140ms ease, opacity 140ms ease;
}

.fs-btn--primary {
  flex: 1;
  min-width: 0;
  background: var(--fs-active);
  color: var(--fs-accent-ink);
}

.fs-btn--primary:hover {
  filter: brightness(0.95);
}

.fs-btn--secondary {
  flex-shrink: 0;
  background: var(--fs-surface);
  color: var(--fs-ink);
  border: 1px solid var(--fs-border);
}

.fs-btn--secondary:hover:not(:disabled) {
  background: var(--fs-surface-hover);
}

.fs-btn:disabled {
  opacity: 0.45;
  cursor: default;
}
```

> `provider.ts` is omitted for this widget because it runs entirely in the viewer.

---

## Example 2: GitHub Releases (Provider-Backed Remote Data Widget)

Demonstrates a remote-data widget with typed settings, minimal network permissions, native scheduling, error preservation, and preview fallback:

- **Typed settings**: `input` (`repo`), `switch` (`includePrerelease`), and `select` (`limit`, `string[]` value).
- **Minimal permissions & native schedule**: Declares only `"https://api.github.com"` in `permissions.network` and uses a canonical `defaultSchedule` (`"*/30 * * * MON,TUE,WED,THU,FRI,SAT,SUN"`).
- **Shared provider sync** — Creation, scheduled refresh and a user retry share one `sync()`. A timeout keeps the same query's last valid result, including an empty list. The widget handles its public API's errors. It needs no browser connection or permission checks.
- **Preview-safe viewer**: `viewer.tsx` uses `useWidgetPreview()` to render labeled local sample data in preview (`preview ? sampleState : saved`), guards every `run(...)` and `openSettings()` call with `if (!preview)`, handles loading, invalid-config, empty, error-with-retry, and ready states without a normal-state refresh button or unrequested timestamp, and reflows across `wide` (`356×174`) and `large` (`356×356`).

### `widget.json`

```json
{
  "name": "GitHub Releases",
  "description": "Tracks recent releases for any public GitHub repository with prerelease filtering and scheduled background sync.",
  "sizes": ["wide", "large"],
  "configs": [
    {
      "type": "input",
      "key": "repo",
      "title": "Repository",
      "description": "Public GitHub repository in owner/name format.",
      "placeholder": "vitejs/vite",
      "defaultValue": "vitejs/vite"
    },
    {
      "type": "switch",
      "key": "includePrerelease",
      "title": "Include prereleases",
      "description": "Include alpha, beta, and release candidate tags alongside stable releases.",
      "defaultValue": false
    },
    {
      "type": "select",
      "key": "limit",
      "title": "Releases to show",
      "description": "Maximum number of releases kept in the list.",
      "multiple": false,
      "defaultValue": ["5"],
      "options": [
        { "label": "3 releases", "value": "3" },
        { "label": "5 releases", "value": "5" },
        { "label": "8 releases", "value": "8" }
      ]
    }
  ],
  "permissions": {
    "network": ["https://api.github.com"]
  },
  "defaultSchedule": "*/30 * * * MON,TUE,WED,THU,FRI,SAT,SUN"
}
```

### `provider.ts`

```ts
import { Config, Storage, $fetch } from '@kepoai/provider/api'
import type { InputOption, SelectOption, SwitchOption } from '@kepoai/provider/api'

const STORAGE_KEY = 'github_releases_v1'
const DEFAULT_REPO = 'vitejs/vite'
const DEFAULT_LIMIT = 5
const REPO_PATTERN = /^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/

interface ReleaseItem {
  tag: string
  title: string
  publishedAt: string | null
  prerelease: boolean
  downloads: number | null
}

interface ReleaseState {
  status: 'loading' | 'ready' | 'empty' | 'error' | 'invalid-config'
  queryKey: string
  repo: string
  releases: ReleaseItem[]
  error: string | null
}

function normalizeRepo(raw: string | null): string {
  return (raw ?? '')
    .trim()
    .replace(/^https?:\/\/github\.com\//i, '')
    .replace(/\/+$/, '')
}

function parseLimit(raw: string[] | string | null): number {
  const first = Array.isArray(raw) ? raw[0] : raw
  const parsed = Number.parseInt(first ?? '', 10)
  if (!Number.isFinite(parsed)) return DEFAULT_LIMIT
  return Math.min(8, Math.max(1, parsed))
}

function parseRelease(entry: unknown): ReleaseItem | null {
  if (!entry || typeof entry !== 'object') return null
  const record = entry as Record<string, unknown>
  if (record.draft === true) return null

  const tag = typeof record.tag_name === 'string' ? record.tag_name.trim() : ''
  if (!tag) return null

  const rawName = typeof record.name === 'string' ? record.name.trim() : ''
  const title = rawName || tag

  const publishedAt =
    typeof record.published_at === 'string' && !Number.isNaN(Date.parse(record.published_at))
      ? record.published_at
      : null

  const prerelease = record.prerelease === true

  let downloads: number | null = null
  if (Array.isArray(record.assets) && record.assets.length > 0) {
    let total = 0
    let hasCount = false
    for (const asset of record.assets) {
      if (!asset || typeof asset !== 'object') continue
      const count = (asset as Record<string, unknown>).download_count
      if (typeof count === 'number' && Number.isFinite(count) && count >= 0) {
        total += count
        hasCount = true
      }
    }
    if (hasCount) downloads = total
  }

  return { tag, title, publishedAt, prerelease, downloads }
}

async function sync(): Promise<void> {
  const rawRepo = await Config.get<InputOption>('repo', DEFAULT_REPO)
  const includePrerelease =
    (await Config.get<SwitchOption>('includePrerelease', false)) === true
  const rawLimit = await Config.get<SelectOption>('limit', [String(DEFAULT_LIMIT)])

  const repo = normalizeRepo(rawRepo)
  const limit = parseLimit(rawLimit)
  const queryKey = `${repo.toLowerCase()}|${includePrerelease ? 'all' : 'stable'}|${limit}`

  if (!REPO_PATTERN.test(repo)) {
    const invalid: ReleaseState = {
      status: 'invalid-config',
      queryKey,
      repo,
      releases: [],
      error: 'Enter a public repository in owner/name format in widget settings.'
    }
    await Storage.set(STORAGE_KEY, invalid)
    return
  }

  const prev = await Storage.get<ReleaseState>(STORAGE_KEY)
  const [owner, name] = repo.split('/')
  const url = `https://api.github.com/repos/${encodeURIComponent(owner)}/${encodeURIComponent(name)}/releases`

  try {
    const payload = await $fetch<unknown>(url, {
      query: { per_page: 20 },
      headers: {
        Accept: 'application/vnd.github+json',
        'User-Agent': 'Kepo-GitHub-Releases-Widget'
      }
    })

    if (!Array.isArray(payload)) {
      throw new Error('Unexpected releases response shape')
    }

    const releases = payload
      .map((entry) => {
        const item = parseRelease(entry)
        if (!item && entry?.draft !== true) throw new Error('Invalid release')
        return item
      })
      .filter((item): item is ReleaseItem => item !== null)
      .filter((item) => includePrerelease || !item.prerelease)
      .slice(0, limit)

    const next: ReleaseState = {
      status: releases.length > 0 ? 'ready' : 'empty',
      queryKey,
      repo,
      releases,
      error: null
    }
    await Storage.set(STORAGE_KEY, next)
  } catch (err) {
    const code = (err as { code?: string })?.code
    if (code === 'CANCELLED') return
    console.warn('[github-releases] refresh failed', { code })
    if (prev?.queryKey === queryKey && (prev.status === 'ready' || prev.status === 'empty')) {
      if (code === 'TIMEOUT' || code === 'BUSY') return
      await Storage.set(STORAGE_KEY, {
        ...prev,
        error: 'Could not refresh releases. Showing the previous result.'
      })
      return
    }
    await Storage.set(STORAGE_KEY, {
      status: 'error',
      queryKey,
      repo,
      releases: [],
      error: 'Could not load releases. Check the repository name or try again.'
    })
  }
}

export default {
  actions: {
    async retry() {
      await sync()
    }
  },
  events: {
    async onCreated() {
      await sync()
    },
    async onScheduled() {
      await sync()
    }
  }
}
```

### `viewer.tsx`

```tsx
import { useEffect, useRef, useState } from 'react'
import {
  useAction,
  useConfig,
  useOpenSettings,
  useSizeType,
  useStorage,
  useWidgetPreview,
  useWidgetVisible
} from '@kepoai/ui/hooks'

const STORAGE_KEY = 'github_releases_v1'
const DEFAULT_REPO = 'vitejs/vite'
const DEFAULT_LIMIT = 5

interface ReleaseItem {
  tag: string
  title: string
  publishedAt: string | null
  prerelease: boolean
  downloads: number | null
}

interface ReleaseState {
  status: 'loading' | 'ready' | 'empty' | 'error' | 'invalid-config'
  queryKey: string
  repo: string
  releases: ReleaseItem[]
  error: string | null
}

const INITIAL_STATE: ReleaseState = {
  status: 'loading',
  queryKey: '',
  repo: DEFAULT_REPO,
  releases: [],
  error: null
}

const SAMPLE_RELEASES: readonly ReleaseItem[] = [
  {
    tag: 'v6.2.0',
    title: 'Faster CSS module graph invalidation and watch mode fixes',
    publishedAt: '2026-11-18T14:20:00Z',
    prerelease: false,
    downloads: 48200
  },
  {
    tag: 'v6.2.0-beta.1',
    title: 'Beta release for Environment API build hooks',
    publishedAt: '2026-11-12T09:15:00Z',
    prerelease: true,
    downloads: 4120
  },
  {
    tag: 'v6.1.1',
    title: 'Fix dev server proxy header forwarding on reconnect',
    publishedAt: '2026-10-29T16:40:00Z',
    prerelease: false,
    downloads: 63900
  },
  {
    tag: 'v6.1.0',
    title: 'Improved HMR error overlays and asset preloading',
    publishedAt: '2026-10-14T11:05:00Z',
    prerelease: false,
    downloads: 71500
  },
  {
    tag: 'v6.0.11',
    title: 'Patch CSS sourcemap paths for nested workspaces',
    publishedAt: '2026-09-25T18:30:00Z',
    prerelease: false,
    downloads: 54800
  },
  {
    tag: 'v6.0.10',
    title: 'Resolve relative worker imports during library builds',
    publishedAt: '2026-09-10T12:00:00Z',
    prerelease: false,
    downloads: 49100
  }
]

const MONTHS = [
  'Jan',
  'Feb',
  'Mar',
  'Apr',
  'May',
  'Jun',
  'Jul',
  'Aug',
  'Sep',
  'Oct',
  'Nov',
  'Dec'
] as const

function normalizeRepo(raw: string | null): string {
  return (raw ?? '')
    .trim()
    .replace(/^https?:\/\/github\.com\//i, '')
    .replace(/\/+$/, '')
}

function parseLimit(raw: string[] | string | null): number {
  const first = Array.isArray(raw) ? raw[0] : raw
  const parsed = Number.parseInt(first ?? '', 10)
  if (!Number.isFinite(parsed)) return DEFAULT_LIMIT
  return Math.min(8, Math.max(1, parsed))
}

function formatShortDate(iso: string | null): string | null {
  if (!iso) return null
  const timestamp = Date.parse(iso)
  if (Number.isNaN(timestamp)) return null
  const date = new Date(timestamp)
  return `${MONTHS[date.getUTCMonth()]} ${date.getUTCDate()}`
}

function formatDownloads(count: number | null): string | null {
  if (count === null) return null
  if (count >= 1000000) return `${(count / 1000000).toFixed(1)}M downloads`
  if (count >= 1000) return `${(count / 1000).toFixed(1)}k downloads`
  return `${count} downloads`
}

export default function GitHubReleasesWidget() {
  const preview = useWidgetPreview()
  const visible = useWidgetVisible()
  const size = useSizeType()
  const run = useAction()
  const openSettings = useOpenSettings()
  const [saved] = useStorage<ReleaseState>(STORAGE_KEY, INITIAL_STATE)
  const rawRepo = useConfig<string>('repo', DEFAULT_REPO)
  const includePrerelease = useConfig<boolean>('includePrerelease', false) === true
  const rawLimit = useConfig<string[]>('limit', [String(DEFAULT_LIMIT)])
  const [retrying, setRetrying] = useState(false)
  const [syncError, setSyncError] = useState<{
    key: string
    message: string
  } | null>(null)
  const requestedKeyRef = useRef<string>('')
  const requestSeqRef = useRef(0)
  const mountedRef = useRef(true)

  const repo = normalizeRepo(rawRepo)
  const limit = parseLimit(rawLimit)
  const currentKey = `${repo.toLowerCase()}|${includePrerelease ? 'all' : 'stable'}|${limit}`

  useEffect(() => {
    mountedRef.current = true
    return () => {
      mountedRef.current = false
    }
  }, [])

  useEffect(() => {
    if (preview || !visible) return
    if (saved.queryKey === currentKey) {
      if (requestedKeyRef.current !== '') {
        requestedKeyRef.current = ''
        requestSeqRef.current += 1
        setSyncError(null)
        setRetrying(false)
      }
      return
    }
    if (!saved.queryKey || requestedKeyRef.current === currentKey) return

    requestedKeyRef.current = currentKey
    const seq = ++requestSeqRef.current
    setSyncError(null)
    setRetrying(true)
    void run('retry')
      .catch(() => {
        if (mountedRef.current && requestSeqRef.current === seq) {
          setSyncError({
            key: currentKey,
            message: 'Could not load releases. Please try again.'
          })
        }
      })
      .finally(() => {
        if (mountedRef.current && requestSeqRef.current === seq) {
          setRetrying(false)
        }
      })
  }, [preview, visible, saved.queryKey, currentKey, run])

  const sampleReleases = SAMPLE_RELEASES.filter(
    (item) => includePrerelease || !item.prerelease
  ).slice(0, limit)

  const sampleState: ReleaseState = {
    status: sampleReleases.length > 0 ? 'ready' : 'empty',
    queryKey: currentKey,
    repo: repo || DEFAULT_REPO,
    releases: sampleReleases,
    error: null
  }

  const isConfigPending =
    !preview && saved.queryKey !== '' && saved.queryKey !== currentKey
  const syncErrorMessage =
    syncError?.key === currentKey ? syncError.message : null

  const state: ReleaseState = preview
    ? sampleState
    : isConfigPending
      ? syncErrorMessage
        ? {
            status: 'error',
            queryKey: currentKey,
            repo,
            releases: [],
            error: syncErrorMessage
          }
        : {
            status: 'loading',
            queryKey: currentKey,
            repo,
            releases: [],
            error: null
          }
      : saved

  const handleRetry = () => {
    if (preview || retrying) return
    if (isConfigPending) {
      requestedKeyRef.current = currentKey
    }
    const seq = ++requestSeqRef.current
    setSyncError(null)
    setRetrying(true)
    void run('retry')
      .catch(() => {
        if (mountedRef.current && requestSeqRef.current === seq) {
          setSyncError({
            key: currentKey,
            message: 'Could not load releases. Please try again.'
          })
        }
      })
      .finally(() => {
        if (mountedRef.current && requestSeqRef.current === seq) {
          setRetrying(false)
        }
      })
  }

  const handleOpenSettings = () => {
    if (preview) return
    void openSettings().catch(() => {})
  }

  const isLarge = size === 'large'
  const headerRepo = state.repo || repo || 'GitHub Releases'
  const scopeLabel = includePrerelease ? 'All tags' : 'Stable'

  return (
    <div className={isLarge ? 'gh-card gh-card--large' : 'gh-card gh-card--wide'}>
      <header className="gh-header">
        <span className="gh-repo" title={headerRepo}>
          {headerRepo}
        </span>
        <div className="gh-header-badges">
          {isLarge && <span className="gh-pill gh-pill--muted">{scopeLabel}</span>}
          {preview && <span className="gh-pill gh-pill--sample">Sample</span>}
        </div>
      </header>

      {state.status === 'loading' && (
        <div className="gh-skeleton" aria-label="Loading releases">
          <div className="gh-skel-hero" />
          <div className="gh-skel-row" />
          <div className="gh-skel-row" />
          {isLarge && <div className="gh-skel-row" />}
          {isLarge && <div className="gh-skel-row" />}
        </div>
      )}

      {state.status === 'invalid-config' && (
        <div className="gh-state-box">
          <p className="gh-state-title">Repository needed</p>
          <p className="gh-state-text">
            {state.error ?? 'Set a public repository in owner/name format.'}
          </p>
          <button
            type="button"
            className="gh-action-btn"
            onClick={handleOpenSettings}
          >
            Open settings
          </button>
        </div>
      )}

      {state.status === 'error' && (
        <div className="gh-state-box">
          <p className="gh-state-title">Unable to load releases</p>
          <p className="gh-state-text">
            {state.error ?? 'Check the repository name and try again.'}
          </p>
          <button
            type="button"
            className="gh-action-btn"
            disabled={retrying}
            onClick={handleRetry}
          >
            {retrying ? 'Retrying…' : 'Retry'}
          </button>
        </div>
      )}

      {(state.status === 'ready' || state.status === 'empty') && state.error && (
        <div className="gh-stale-bar" role="status">
          <span className="gh-stale-text">{state.error}</span>
          <button
            type="button"
            className="gh-stale-retry"
            disabled={retrying}
            onClick={handleRetry}
          >
            {retrying ? 'Retrying…' : 'Retry'}
          </button>
        </div>
      )}

      {state.status === 'empty' && (
        <div className="gh-state-box">
          <p className="gh-state-title">No matching releases</p>
          <p className="gh-state-text">
            No {includePrerelease ? 'published' : 'stable'} releases found for{' '}
            {headerRepo}.
          </p>
        </div>
      )}

      {state.status === 'ready' && state.releases.length > 0 && (() => {
        const [latest, ...rest] = state.releases
        const latestDate = formatShortDate(latest.publishedAt)
        const latestDownloads = formatDownloads(latest.downloads)

        return (
          <div className="gh-content">
            <section className={isLarge ? 'gh-hero gh-hero--large' : 'gh-hero'}>
              <div className="gh-hero-top">
                <div className="gh-hero-tags">
                  <span className="gh-hero-tag">{latest.tag}</span>
                  <span
                    className={
                      latest.prerelease
                        ? 'gh-pill gh-pill--pre'
                        : 'gh-pill gh-pill--latest'
                    }
                  >
                    {latest.prerelease ? 'Pre' : 'Latest'}
                  </span>
                </div>
                {latestDate && <span className="gh-date">{latestDate}</span>}
              </div>
              <p className={isLarge ? 'gh-hero-title gh-hero-title--large' : 'gh-hero-title'}>
                {latest.title}
              </p>
              {isLarge && latestDownloads && (
                <span className="gh-hero-meta">{latestDownloads}</span>
              )}
            </section>

            {rest.length > 0 && (
              <div className="gh-list-wrap">
                {isLarge && (
                  <div className="gh-section-label">Previous releases</div>
                )}
                <ul className="gh-list">
                  {rest.map((item) => {
                    const itemDate = formatShortDate(item.publishedAt)
                    const itemDownloads = isLarge
                      ? formatDownloads(item.downloads)
                      : null
                    return (
                      <li key={item.tag} className="gh-row">
                        <span className="gh-row-tag">{item.tag}</span>
                        <span className="gh-row-title" title={item.title}>
                          {item.prerelease ? `[Pre] ${item.title}` : item.title}
                        </span>
                        <span className="gh-row-aside">
                          {itemDownloads ? itemDownloads.replace(' downloads', '') : itemDate ?? ''}
                        </span>
                      </li>
                    )
                  })}
                </ul>
              </div>
            )}
          </div>
        )
      })()}
    </div>
  )
}
```

### `style.css`

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --gh-bg: #ffffff;
  --gh-surface: #f5f6f8;
  --gh-surface-strong: #ebedf0;
  --gh-border: rgba(31, 35, 40, 0.1);
  --gh-ink: #1f2328;
  --gh-muted: #59636e;
  --gh-accent: #0969da;
  --gh-accent-soft: rgba(9, 105, 218, 0.11);
  --gh-latest: #1a7f37;
  --gh-latest-soft: rgba(26, 127, 55, 0.12);
  --gh-pre: #9a6700;
  --gh-pre-soft: rgba(154, 103, 0, 0.13);
  --gh-warn-bg: #fff8e6;
  --gh-warn-ink: #7d4e00;
  --gh-warn-border: rgba(154, 103, 0, 0.25);
}

:root.dark {
  --gh-bg: #0d1117;
  --gh-surface: #161b22;
  --gh-surface-strong: #21262d;
  --gh-border: rgba(240, 246, 252, 0.12);
  --gh-ink: #e6edf3;
  --gh-muted: #8b949e;
  --gh-accent: #58a6ff;
  --gh-accent-soft: rgba(88, 166, 255, 0.16);
  --gh-latest: #3fb950;
  --gh-latest-soft: rgba(63, 185, 80, 0.16);
  --gh-pre: #d29922;
  --gh-pre-soft: rgba(210, 153, 34, 0.18);
  --gh-warn-bg: rgba(187, 128, 9, 0.16);
  --gh-warn-ink: #e3b341;
  --gh-warn-border: rgba(210, 153, 34, 0.35);
}

.gh-card {
  width: 100%;
  height: 100%;
  background: var(--gh-bg);
  color: var(--gh-ink);
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', sans-serif;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  user-select: none;
}

.gh-card--wide {
  padding: 12px 14px;
  gap: 8px;
}

.gh-card--large {
  padding: 14px;
  gap: 10px;
}

.gh-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  min-width: 0;
  flex-shrink: 0;
}

.gh-repo {
  font-size: 12px;
  font-weight: 600;
  color: var(--gh-muted);
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.gh-header-badges {
  display: flex;
  align-items: center;
  gap: 5px;
  flex-shrink: 0;
}

.gh-pill {
  font-size: 10px;
  font-weight: 600;
  line-height: 1;
  padding: 4px 6px;
  border-radius: 999px;
  white-space: nowrap;
}

.gh-pill--muted {
  background: var(--gh-surface);
  color: var(--gh-muted);
}

.gh-pill--sample {
  background: var(--gh-accent-soft);
  color: var(--gh-accent);
}

.gh-pill--latest {
  background: var(--gh-latest-soft);
  color: var(--gh-latest);
}

.gh-pill--pre {
  background: var(--gh-pre-soft);
  color: var(--gh-pre);
}

.gh-content {
  flex: 1;
  min-height: 0;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.gh-stale-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 6px 8px;
  border-radius: 8px;
  background: var(--gh-warn-bg);
  border: 1px solid var(--gh-warn-border);
  flex-shrink: 0;
  min-width: 0;
}

.gh-stale-text {
  font-size: 11px;
  color: var(--gh-warn-ink);
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.gh-stale-retry {
  appearance: none;
  border: none;
  border-radius: 6px;
  background: var(--gh-bg);
  color: var(--gh-ink);
  font-size: 11px;
  font-weight: 600;
  padding: 3px 8px;
  cursor: pointer;
  flex-shrink: 0;
}

.gh-stale-retry:disabled {
  opacity: 0.5;
  cursor: default;
}

.gh-hero {
  background: var(--gh-surface);
  border: 1px solid var(--gh-border);
  border-radius: 10px;
  padding: 8px 10px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  flex-shrink: 0;
  min-width: 0;
}

.gh-hero--large {
  padding: 11px 12px;
  gap: 6px;
}

.gh-hero-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  min-width: 0;
}

.gh-hero-tags {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}

.gh-hero-tag {
  font-size: 15px;
  font-weight: 700;
  letter-spacing: -0.02em;
  font-variant-numeric: tabular-nums;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.gh-date {
  font-size: 11px;
  color: var(--gh-muted);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
  flex-shrink: 0;
}

.gh-hero-title {
  margin: 0;
  font-size: 12px;
  line-height: 1.3;
  color: var(--gh-ink);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.gh-hero-title--large {
  white-space: normal;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}

.gh-hero-meta {
  font-size: 11px;
  color: var(--gh-muted);
  font-variant-numeric: tabular-nums;
}

.gh-list-wrap {
  flex: 1;
  min-height: 0;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.gh-section-label {
  font-size: 11px;
  font-weight: 600;
  color: var(--gh-muted);
  flex-shrink: 0;
}

.gh-list {
  list-style: none;
  margin: 0;
  padding: 0;
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.gh-row {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  align-items: center;
  gap: 8px;
  padding: 5px 2px;
  border-bottom: 1px solid var(--gh-border);
  min-width: 0;
}

.gh-row:last-child {
  border-bottom: none;
}

.gh-row-tag {
  font-size: 12px;
  font-weight: 600;
  color: var(--gh-ink);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.gh-row-title {
  font-size: 12px;
  color: var(--gh-muted);
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.gh-row-aside {
  font-size: 11px;
  color: var(--gh-muted);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.gh-state-box {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 6px;
  padding: 4px 2px;
}

.gh-state-title {
  margin: 0;
  font-size: 13px;
  font-weight: 600;
  color: var(--gh-ink);
}

.gh-state-text {
  margin: 0;
  font-size: 12px;
  line-height: 1.4;
  color: var(--gh-muted);
}

.gh-action-btn {
  appearance: none;
  border: 1px solid var(--gh-border);
  border-radius: 8px;
  background: var(--gh-surface);
  color: var(--gh-ink);
  font-size: 12px;
  font-weight: 600;
  height: 28px;
  padding: 0 12px;
  margin-top: 2px;
  cursor: pointer;
}

.gh-action-btn:hover:not(:disabled) {
  background: var(--gh-surface-strong);
}

.gh-action-btn:disabled {
  opacity: 0.5;
  cursor: default;
}

.gh-skeleton {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.gh-skel-hero {
  height: 52px;
  border-radius: 10px;
  background: var(--gh-surface);
}

.gh-skel-row {
  height: 24px;
  border-radius: 6px;
  background: var(--gh-surface);
}
```

---

## Example 3: Searchable settings

Search the runtime's time zone directory, save an explicit choice and show its local date. The caption switch controls a second field. No account, network or schedule is needed. In the installed settings try “Tokyo”, toggle the caption, apply blank text and then restore the default. Blurring alone must leave the saved caption intact.

### `widget.json`

```json
{
  "name": "Local Date",
  "description": "See the date in a chosen time zone.",
  "sizes": ["small"],
  "permissions": {},
  "configs": [
    { "key": "zone", "type": "select", "title": "Time zone", "options": [], "defaultValue": [] },
    { "key": "show", "type": "switch", "title": "Show caption", "defaultValue": true },
    { "key": "caption", "type": "input", "title": "Caption", "defaultValue": "Today" },
    { "key": "reset", "type": "button", "title": "Restore caption" }
  ]
}
```

### `provider.ts`

```ts
import { Config } from '@kepoai/provider/api'
import type { InputOption, SelectOption, SwitchOption, SearchResult } from '@kepoai/provider/api'

const zone = {
  onSearch({ currentTarget, context }): SearchResult {
    const term = currentTarget.search.toLowerCase()
    const results = Intl.supportedValuesOf('timeZone').filter(id => id.toLowerCase().includes(term))
    const start = Number(context.cursor ?? 0)
    const options = results.slice(start, start + 12).map(id => ({ label: id, value: id }))
    const next = start + options.length
    return { success: true, data: { options, nextCursor: next < results.length ? String(next) : undefined } }
  }
} satisfies NonNullable<SelectOption['event']>

const show = {
  async onLoad() {
    const enabled = await Config.get<SwitchOption>('show', true)
    await Config.updateStruct<InputOption>('caption', { disabled: !enabled })
  },
  async onChange({ currentTarget }) {
    await Config.updateStruct<InputOption>('caption', { disabled: !currentTarget.value })
  }
} satisfies NonNullable<SwitchOption['event']>

const caption = {
  async onFocus() {
    await Config.setError('caption', '')
  },
  async onBlur({ draftValue }) {
    await Config.setError('caption', draftValue?.trim() ? '' : 'Enter a caption.')
  },
  async onChange({ currentTarget }) {
    if (!currentTarget.value.trim()) {
      return { success: false, code: 'EMPTY_CAPTION', error: 'Enter a caption.', errorZh: '请填写标题。' }
    }
    await Config.setError('caption', '')
  }
} satisfies NonNullable<InputOption['event']>

export default {
  configEvents: {
    zone, show, caption,
    reset: {
      async onClick() {
        await Config.set<InputOption>('caption', 'Today')
        await Config.setError('caption', '')
      }
    }
  }
}
```

### `viewer.tsx`

```tsx
import { useEffect, useState } from 'react'
import { useConfig, useWidgetVisible } from '@kepoai/ui/hooks'

export default function LocalDate() {
  const visible = useWidgetVisible()
  const [now, setNow] = useState(() => new Date())
  const [timeZone] = useConfig<string[]>('zone', [])
  const show = useConfig('show', true)
  const caption = useConfig('caption', 'Today')
  useEffect(() => {
    if (!visible) return
    setNow(new Date())
    const timer = setInterval(() => setNow(new Date()), 60000)
    return () => clearInterval(timer)
  }, [visible])
  if (!timeZone) return <main>Choose a time zone in Settings.</main>
  return <main>
    {show && <small>{caption}</small>}
    <strong>{now.toLocaleDateString(undefined, { timeZone, month: 'short', day: 'numeric' })}</strong>
    <small>{timeZone}</small>
  </main>
}
```

### `style.css`

```css
main { height: 100%; box-sizing: border-box; display: grid; align-content: center; gap: 8px; padding: 14px; color: #152c36; background: #f3faf9; font: 14px system-ui; }
:root.dark main { color: #effffc; background: #163035; }
small { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
strong { font-size: 26px; }
```
