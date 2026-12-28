<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme/hero-light.svg">
    <img alt="avio-app-template — Starter template for native Avio Flutter Linux apps" src="docs/assets/readme/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#window-anatomy">Window Anatomy</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#design-rules-enforced-in-tests">Design Rules</a> ·
  <a href="#whats-in-the-template">Template Map</a> ·
  <a href="#visual-verification">Visual Checks</a>
</p>

<br>

**`avio-app-template`** is the GitHub starter template for standalone Avio Linux applications. It starts you with a working Flutter desktop app already wired to [`avio-sdk`](https://github.com/avio-os/avio-sdk)—real compositor chrome glass, `DESIGN_LANGUAGE.md` tokens, light/dark portal appearance sync, automated design-rule tests, and golden window captures.

---

## Window anatomy

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/window-anatomy-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme/window-anatomy-light.svg">
    <img alt="Avio shared window anatomy showing 232 lp AvioSidebar, AvioToolbar, WindowControlsInset, 24 lp gutter, and AvioUndoOffer" src="docs/assets/readme/window-anatomy-light.svg" width="100%">
  </picture>
</p>

Under Avio, `linux/runner/my_application.cc` opens an undecorated, transparent Wayland window and the compositor renders chrome glass and window controls in the same frame as your app. Off Avio, it falls back cleanly to Flutter's standard Linux runner.

---

## Quick start

### 1. Create and clone your app

Click **Use this template → Create a new repository**, name it `avio-<your-app>` (e.g. `avio-calculator`), and clone it beside `avio` and `avio-sdk`:

```text
workspace/
├── avio/              ← compositor, shell, and engine-fork test harness
├── avio-sdk/          ← design system (optional local override)
└── avio-calculator/   ← your new app
```

### 2. Build the engine-fork test harness (once)

`avio_ui` uses Avio's `dart:ui` compositor material extensions, so analyze and test with the engine-fork harness built by `avio`:

```sh
(cd ../avio && scripts/flutter-test-harness.sh build)
export FLUTTER_ROOT="$(cd ../avio && scripts/flutter-test-harness.sh root)"
```

### 3. Generate the Linux scaffold and run tests

```sh
cd avio-calculator

# Fill in Flutter's Linux scaffold while keeping lib/, test/, and my_application.cc intact
"$FLUTTER_ROOT/bin/flutter" create --empty --platforms=linux \
  --org=dev.avio --project-name=avio_calculator .

# Rename AvioTemplateApp / kWindowTitle / APPLICATION_ID (dev.avio.calculator), then:
"$FLUTTER_ROOT/bin/flutter" pub get
"$FLUTTER_ROOT/bin/flutter" analyze --fatal-infos
"$FLUTTER_ROOT/bin/flutter" test
```

---

## Design rules (enforced in tests)

[`DESIGN_LANGUAGE.md`](https://github.com/avio-os/avio-sdk/blob/main/DESIGN_LANGUAGE.md) is the single source of truth, and [`test/design_rules_test.dart`](test/design_rules_test.dart) enforces it on every commit under `lib/`:

| Rule | Do | Never |
|---|---|---|
| **Frame** | Build from `AvioWindowScaffold` (`AvioSidebar`, `AvioToolbar`, `AvioPaneHeader`, `AvioWindowControlsInset`) | Hard-code header heights, sidebar widths, or draw beside window controls |
| **Actions** | Declare `AvioAction`s once in `AvioActionHost` (`app`, `page`, `AvioListRow.actions`) | Fill `AvioToolbar.actions` or hand-place duplicate action buttons |
| **Confirmations** | Act and offer `AvioUndoHost` (`Ctrl+Z`), arm inline (`AvioArmedButton`), or use `AvioPopoverAsk` / `AvioInspector` | Open `showAvioDialog`, `showDialog`, or modal popups for routine choices |
| **Color & type** | Use `context.ink`, `context.tokens.colors`, and `context.type.*` (Figtree) | Raw `Color(0x…)`, `Colors.*`, `Opacity()`, or hand-rolled `TextStyle` |
| **Icons & lines** | `AvioIcon(AvioSymbol.*)` at 12/16/20/24 lp; `AvioHairline` for 1 dpx borders | Material `Icons.*`, Cupertino/MDI icons, or custom `Border` hairlines |
| **Images** | Set `cacheWidth`/`cacheHeight` to `round(logical × dpr)` (or `ResizeImage`) | Decode full-size assets and let the GPU resample them |

---

## Visual verification

Render every screen in both light and dark appearances at 1× and 2× device pixel ratios with real fonts over the Cumulus sky:

```sh
AVIO_UI_CAPTURE_DIR=/tmp/captures "$FLUTTER_ROOT/bin/flutter" test test/features/home
```

[`test/features/home/home_window_test.dart`](test/features/home/home_window_test.dart) writes review PNGs to `/tmp/captures` and verifies the 232 lp sidebar, controls row, 24 lp gutter, Figtree font, and Avio Symbols on every run.

---

## What's in the template

| Path | Purpose |
|---|---|
| `pubspec.yaml` | Pins `avio_ui`, `avio_system`, and `avio_materials` to one `avio-sdk` commit |
| `pubspec_overrides.yaml.example` | Copy to `pubspec_overrides.yaml` (gitignored) to hack against a sibling `../avio-sdk` checkout |
| `analysis_options.yaml` | Strict analyzer rules; deprecated SDK APIs are compile errors |
| `lib/main.dart` & `lib/app.dart` | Composition root: compositor materials, `AvioTheme.data`, `AvioRoot`, portal appearance sync, `AvioDesktopApplicationSurface` |
| `lib/features/home/home_screen.dart` | Sample multi-pane screen ready to replace |
| `linux/runner/my_application.cc` | Transparent Wayland runner with compositor framing under Avio and stock fallback elsewhere |
| `test/helpers/` | `pumpAvio` desktop widget harness and `window_capture.dart` glass renderer |
| `test/design_rules_test.dart` | Static enforcement of Avio design rules across `lib/` |

### Naming conventions

- **App ID / desktop file:** `dev.avio.<app>` / `dev.avio.<app>.desktop` (matches Flatpak)
- **Dart package:** `avio_<app>` · **GitHub repo:** `avio-<app>`
- **Compositor & portal IPC:** Standard Wayland surface + compositor materials + public D-Bus (`io.avio.Settings1`, XDG portals). Apps never access private shell/compositor D-Bus interfaces.

---

## References & License

- Design language: [`avio-sdk/DESIGN_LANGUAGE.md`](https://github.com/avio-os/avio-sdk/blob/main/DESIGN_LANGUAGE.md)
- OS architecture: [`avio/docs/philosophy.md`](https://github.com/avio-os/avio/blob/main/docs/philosophy.md) · [`avio/docs/agent-native-architecture.md`](https://github.com/avio-os/avio/blob/main/docs/agent-native-architecture.md)
- License: Set your preferred SPDX license in [LICENSE](LICENSE) before publishing your app.
