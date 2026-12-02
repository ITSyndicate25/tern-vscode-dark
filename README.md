# VS Code Dark Modern for Tern

A [Tern](https://stencil.so/tern) CSS theme that paints Tern with VS Code's
**Dark Modern** palette: window chrome, the terminal grid and ANSI palette,
the terminal's search marks, the file editor's syntax colors and editor
colors, and omp's chat, Markdown, diff and status-line colors.

Built and checked against Tern 0.9.41. The theme is dark-only; the light
appearance stays Tern's. It runs no Lua and adds no plugin or window VM.

## Install

The theme is one file, `themes/vscode-dark.css`. Copy it into Tern's themes
folder, beside `settings.json`.

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\Tern\themes" | Out-Null
Copy-Item themes/vscode-dark.css "$env:APPDATA\Tern\themes\"
```

macOS:

```sh
mkdir -p "$HOME/Library/Application Support/Tern/themes"
cp themes/vscode-dark.css "$HOME/Library/Application Support/Tern/themes/"
```

Linux:

```sh
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/tern/themes"
cp themes/vscode-dark.css "${XDG_CONFIG_HOME:-$HOME/.config}/tern/themes/"
```

Then choose it: Settings › Appearance › Theme, or Ctrl+Shift+M (⌃⌘T on
macOS), and pick `vscode-dark`.

Tern watches the themes folder. Editing the file updates the window within
about a second. Remove the theme by deleting the file.

## Moving from the 1.0 plugin

Version 1.0 was a Tern plugin. Remove it before installing the theme:

```sh
tern plugin unlink vscode-dark   # after `tern plugin link`
tern plugin remove vscode-dark   # after `tern plugin install`
```

Then install the theme as above. The plugin's always-on behavior is gone;
the theme is selected in the picker.

## What it sets

| Area | Variables |
| --- | --- |
| Chrome | `--tn-page`, `--tn-pop`, `--card`, `--raise`, `--code-bg`, `--tbl-head`, `--ink`, `--t1`–`--t4`, `--accent`, `--accent-ink`, `--accent-fill`, `--a1`, `--a2`, `--grad-ink`, `--tn-grad-face`, `--ok`, `--ok-fill`, `--warn`, `--bad`, `--bad-fill`, `--live`, `--live-fill` |
| Terminal | `--tv-bg`, `--tv-fg`, `--tv-cur`, `--tv-cur-ink`, `--tn-sel`, `--tv-sel`, `--tv-sel-a`, `--tv-sel-b`, `--tv-m1`–`--tv-m3`, `--tv-hit`, `--ansi0`–`--ansi15` |
| Syntax | `--tk-*`, the file editor's token colors |
| Editor | `--ed-fg`, `--ed-dim`, `--ed-num`, `--ed-num-cur`, `--ed-caret`, `--ed-ghost`, `--ed-bad`, `--ed-sel`, `--ed-guide`, `--ed-bracket`, `--ed-link`, `--ed-thumb`, `--ed-flash`, `--ed-occur`, `--ed-tick`, `--ed-fold`, `--ed-diag-error`, `--ed-diag-warn`, `--ed-diag-info`, `--ed-git-add`, `--ed-git-mod`, `--ed-git-del`, `--ed-mark`, `--ed-hit` |
| omp | `--omp-*`, the chat, Markdown, diff and status-line text tokens |
| Files sidebar | `nav.ft` background from `--page`, rows and text from `--ink` |
| Surface tones | `--sf-info`, `--sf-c-info`, `--sf-muted` |

Every value carries the VS Code key it came from in
`themes/vscode-dark.css`.

## Notes

- **Liquid Glass.** The theme sets `--tn-page` and `--tn-pop`, so Tern's
  derived page and popover keep the theme's alpha. Measured in a window on
  Liquid Glass, the panel composites to about `#1d1d1d` instead of `#1f1f1f`;
  the exact value depends on the material, its opacity and the backdrop, so
  use a solid material when you want `#1f1f1f` on screen.
- **Files sidebar.** Tern paints the sidebar with `--panel`, which follows
  the terminal background; VS Code paints it `#181818` with `#cccccc` text.
  The theme paints the sidebar with `--page` (so a Glass window keeps its
  alpha) and sets the sidebar text color to `--ink`; rows inherit it, and
  Tern's ignored, dimmed, current and git-status rows keep their own colors.
- **Info spans.** Tern's `--sf-c-info` falls back to `--omp-syntaxType` (the
  type color) before `--sf-info`; the theme sets it to the info blue so an
  info span matches `editorInfo.foreground`, not a type name.
- **Flat accent.** VS Code paints a flat `#0078d4`, not a gradient: both
  gradient stops and the gradient face are that color, so primary buttons are
  solid blue.
- **One keyword color.** Tern's highlighter has a single keyword token, so
  `if`, `return` and `foreach` render `#569cd6` like `public` and `static`,
  instead of VS Code's `#c586c0` for control flow.
- **Current line.** Tern fills the current line with `--ed-line`; Dark Modern
  sets `editor.lineHighlightBackground` to `null` and draws only a `#282828`
  outline, so the theme leaves `--ed-line` at Tern's faint fill.
- **Nine editor variables stay at Tern's derivation:** `--ed-line`,
  `--ed-copied`, `--ed-drop`, `--ed-fold-bg`, `--ed-git-add-bg`,
  `--ed-git-mod-bg`, `--ed-git-del-bg`, `--ed-git-mod-word` and
  `--ed-git-del-word`. VS Code sets no key for the thing each paints.
- **omp colors.** Headings take `#569cd6`, links `#4daafc`, inline code
  `#d0d0d0`, added and removed diff lines `#2ea043` and `#f85149`, and the
  status line follows VS Code's text and git colors.
- **Blade.** Tern 0.9.27 and later highlight Blade templates, so `{{ … }}`,
  `{{-- … --}}`, `@php … @endphp` and the directives (`@if`, `@foreach`,
  `@include`) all carry tokens and take the file editor's colors.

## License

MIT.
