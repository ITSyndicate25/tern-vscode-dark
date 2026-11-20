# VS Code Dark Modern for Tern

A [Tern](https://stencil.so/tern) plugin that paints Tern with VS Code's
**Dark Modern** theme: window chrome, terminal grid and ANSI palette, the file
editor's syntax colors, and the editor's own line numbers, guides, cursor,
selection, find matches and git gutter.

Tern 0.8 or later. Only the dark appearance is styled; the light appearance
stays Tern's.

## Install

    tern plugin install github.com/ITSyndicate25/tern-vscode-dark

Or from a clone, where it runs in place:

    git clone https://github.com/ITSyndicate25/tern-vscode-dark.git
    tern plugin link tern-vscode-dark

Check it loaded:

    tern plugin list
    # vscode-dark 1.0.0 VS Code Dark Modern — 0 blocks, 0 lenses, window  ready

Remove it with `tern plugin remove vscode-dark`, or `tern plugin unlink
vscode-dark` after a link. A window that was already open when the plugin
appeared picks it up after `tern plugin reload` or a restart; new windows get
it at once.

## What it sets

| Area | Variables |
| --- | --- |
| Chrome | page and popover material, cards, raised controls, code blocks, text steps, accent, status colors |
| Terminal | background, foreground, cursor, selection, ANSI 0–15 |
| Syntax | `--tk-*`, the file editor's token colors, including the inserted and deleted diff text |
| Editor | `--ed-fg`, `--ed-dim`, `--ed-num`, `--ed-num-cur`, `--ed-caret`, `--ed-ghost`, `--ed-bad`, `--ed-sel`, `--ed-guide`, `--ed-bracket`, `--ed-link`, `--ed-thumb`, `--ed-flash`, `--ed-occur`, `--ed-tick`, `--ed-fold`, `--ed-diag-error`, `--ed-diag-warn`, `--ed-diag-info`, `--ed-git-add`, `--ed-git-mod`, `--ed-git-del`, `--ed-mark`, `--ed-hit` |

Every value carries the VS Code key it came from in `vscode.css`, so a color
can be traced back to `dark_modern.json`, the `dark_plus.json` and
`dark_vs.json` it includes, or the color-registry default in VS Code's
workbench bundle. Nothing else is styled: Tern derives its own surfaces,
radii, motion and light appearance.

Five editor variables stay at Tern's derivation because VS Code sets no key
for the thing they paint: `--ed-line` (the current line: Dark Modern leaves
the fill null), `--ed-copied` (a copy flash), `--ed-drop` (a drop caret),
`--ed-fold-bg` (a folded-region fill), `--ed-occur-tick` (an occurrence
ruler tick), and the git line and word backgrounds `--ed-git-add-bg`,
`--ed-git-mod-bg`, `--ed-git-del-bg`, `--ed-git-mod-word` and
`--ed-git-del-word`.

## Notes

- **Liquid Glass.** The sheet sets the theme's page and popover colors, not
  the values Tern derives from them, so a glass window keeps its translucency
  and its opacity setting. Measured in a window on Liquid Glass, the panel
  composites to about `#1d1d1d` instead of `#1f1f1f`; the exact value depends
  on the material, its opacity and the backdrop, so use a solid material when
  you want `#1f1f1f` on screen.
- **One keyword color.** Tern's highlighter has a single keyword token, so
  `if`, `return` and `foreach` render `#569cd6` like `public` and `static`,
  instead of VS Code's `#c586c0` for control flow.
- **Current line.** Tern fills the current line with `--ed-line`; Dark Modern
  sets `editor.lineHighlightBackground` to `null` and draws only a `#282828`
  outline, so the sheet leaves `--ed-line` at Tern's faint fill rather than
  painting that border color as a band.
- **Blade.** Tern 0.9.27 and later highlight Blade templates, so `{{ … }}`,
  `{{-- … --}}`, `@php … @endphp` and the directives (`@if`, `@foreach`,
  `@include`) all carry tokens and take the file editor's colors. Before
  0.9.27 Tern gave `.blade.php` the HTML tokenizer alone: those spans carried
  no token and rendered as plain text, which no CSS variable could color.

## License

MIT.
