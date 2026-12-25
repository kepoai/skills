# Kepo AI Skills

Official AI agent skills for building desktop widgets for [Kepo](https://kepo.ai).

## Install

```bash
npx skills add kepoai/skills
```

To install globally across projects (or target a specific agent such as `claude-code`, `cursor`, or `codex`):

```bash
npx skills add kepoai/skills -g
npx skills add kepoai/skills --skill kepo-studio-widget -g -a codex -y
```

## Check & Update

```bash
npx skills check
npx skills update kepo-studio-widget
```

## Included Skills

### `kepo-studio-widget`

Author, iterate on, and debug **Kepo Studio** desktop widgets from external AI coding editors while keeping the Kepo Studio window open for live preview and desktop installation.

- **4-file widget contract**:
  - `widget.json` — metadata, declared sizes (`short`, `small`, `wide`, `large`, `giant`), settings (`configs`), minimal `permissions`, and optional `defaultSchedule`.
  - `viewer.tsx` — React/TypeScript widget UI using `@kepoai/ui/hooks` (plus optional `Popup` export).
  - `style.css` — optional stylesheet supporting light mode and `:root.dark` dark mode.
  - `provider.ts` — optional background TypeScript module using `@kepoai/provider/api` for remote requests, browser page capture, scheduled sync, and actions.
- **Zero-config auto-sync & local Studio API**: Agents write each widget into the fixed Kepo Studio directory (`~/.kepo/studio-widgets/<widget-slug>/`, Windows: `%USERPROFILE%\.kepo\studio-widgets\<widget-slug>\`)—no folder configuration needed—and can use Kepo's loopback-only local API (`~/.kepo/studio-api.json`, Windows: `%USERPROFILE%\.kepo\studio-api.json`) to list installed widgets, export existing Studio widget source, trigger instant live previews, and read Studio compile/check diagnostics before asking you to review permissions and install.
- **Included references**: Full SDK, hook, provider, permission, and scheduling reference (`references/sdk-and-permissions.md`) plus copy-ready viewer-only and provider-backed examples (`references/examples.md`).

Learn more at [kepo.ai](https://kepo.ai).
