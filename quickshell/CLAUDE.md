# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **illogical-impulse (ii)** — a feature-rich desktop shell configuration for [QuickShell](https://quickshell.outfoxxed.me/), a Qt6/QML-based Wayland shell framework. It targets Hyprland on Wayland/Linux. The entire UI lives under `ii/`.

## Running

```bash
qs -c ii              # Launch the shell configuration
qs -p welcome.qml     # Preview a single QML file
```

There is no traditional build system — QuickShell handles QML compilation at runtime.

## Code Formatting

Use `qmlformat` with the settings in `ii/.qmlformat.ini`:
- 4-space indentation, no tabs
- 110-character max line width
- Unix newlines

## Architecture

**Entry point:** `ii/shell.qml` — creates a `ShellRoot` that loads one of two **panel families** via `LazyLoader`:
- **ii** (`modules/ii/`) — the primary modern desktop UI (20 panel groups)
- **waffle** (`modules/waffle/`) — a Windows 11-inspired recreation (WIP)

Panel families are switchable at runtime via `Config.options.panelFamily`.

### Layer structure

```
shell.qml (ShellRoot)
├── panelFamilies/        # Family loaders (ii vs waffle)
├── services/             # 42 singleton services (system state providers)
├── modules/
│   ├── common/           # Shared utilities, widgets, functions
│   │   ├── functions/    # Pure utility modules (ColorUtils, StringUtils, DateUtils, etc.)
│   │   ├── widgets/      # 107+ reusable UI components (Material Design 3 styled)
│   │   └── models/       # Data models and quick toggles
│   ├── ii/               # illogical-impulse panels (bar, dock, sidebars, overlay, lock, etc.)
│   └── waffle/           # Windows 11-style panels
└── GlobalStates.qml      # Reactive UI state (sidebar open, lock screen, OSD, etc.)
```

### Key singletons

- **`Config`** (`modules/common/Config.qml`) — JSON-backed configuration persisted to `~/.config/illogical-impulse/config.json`. Accessed everywhere as `Config.options.*`. Uses debounced file writes.
- **`Appearance`** (`modules/common/Appearance.qml`) — Material Design 3 theme colors, rounding, fonts, animation curves. Derives transparency values from wallpaper vibrancy analysis.
- **`GlobalStates`** (`GlobalStates.qml`) — boolean flags for panel visibility (sidebar open, lock screen, OSD, etc.)
- **Services** (`services/*.qml`) — 42 singletons: `Audio`, `Battery`, `Brightness`, `Network`, `Notifications`, `HyprlandData`, `Weather`, `Ai`, `MaterialThemeLoader`, `Wallpapers`, etc.

### Supporting directories

- `scripts/` — Python (color scheme generation, image analysis), shell scripts (wallpaper switching, Gemini API, credential management)
- `translations/` — i18n JSON files for 13 languages
- `defaults/ai/prompts/` — System prompts for the AI assistant feature
- `assets/` — Fluent Design icons (SVGs), images

## QML Conventions

- All services and shared state use `pragma Singleton` + `Singleton {}` root
- Use `pragma ComponentBehavior: Bound` for component scope safety
- `LazyLoader` is used extensively for conditional/deferred rendering
- `PanelWindow` is the base for floating panel components
- `Variants` handles multi-screen support
- Environment pragmas are set in `shell.qml` (`QT_QUICK_CONTROLS_STYLE=Basic`, etc.)

## IPC

QuickShell's `IpcHandler` enables external control. For example, `shell.qml` exposes a `panelFamily` IPC target with a `cycle()` function. Panels expose similar handlers.
