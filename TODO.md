# TODO

Maintenance notes for this wiki. Not user documentation. Nothing here blocks a
reader, so it is deliberately kept out of `_Sidebar.md`.

## Screenshots to take for the 0.4.0 pages

The 0.4.0 documentation pass (2026-09-01) added four pages and reworked five,
all text-only for now. Worth capturing, in rough value order:

- **[[Content Creators]]** (new page, 2026-09-05): the Trait Creator with its
  tooltip preview; the Dynasty Legacy Creator's track row with five perk
  tiles; the Dynasty Tree; the Coat of Arms Designer's two panels with a
  frame picked.
- **[[Steam Workshop]]**: the panel with a published item (Item card plus the
  Statistics tiles); the Publish card with its part switches and Not uploaded
  chips; the Changenote card on the Changelog source; the Requirements DLC
  grid; the upload confirmation dialog with the no-rollback note.
- **[[Examples Wiki]]**: a scope article with its "Effects in faith scope"
  chip wall; an example site block with the highlighted match line; a
  variable article with its SET/READ sites; the Wiki hub with a diagnostic
  page open.
- **[[Custom Calendars]]**: inlay hints on a dated history block; the Insert
  Date box mid-validation ("1000 BC March 15" showing `3000.3.15`).
- **[[Running the Game]]**: the Run button dropdown on a CK3 script file; the
  Run and Debug dropdown listing the five CK3 presets.
- **[[Sidebar Views]]**: the Paths section with its origin badges; the New
  Mod location quick pick.
- **Stale**: `project-view.png` predates the top-level launcher sections and
  the Paths section; `mod-report.png` shows the old markdown preview instead
  of the styled panel page; `wiki-hub.png` predates the Steam Error Codes,
  Steam BBCode and Modding Tools cards and the game switch; the Create-group
  and View-group shots predate the creator rows.

## Screenshots to retake

The 0.3.0 pass replaced seven screenshots and stopped linking the rest. The
eleven files below still sit in `images/`, but no page references them, because
they were all captured in one session on **2026-07-15**, before the rebrand.
Five pages lost their visuals that way: [[Getting Started]], [[Configuration]],
[[DDS and Images]], [[Multi Mod and Translation]], and most of
[[Editor Features]].

Re-linking them as they are would be worse than having no picture, so they need
a retake first.

### What is wrong with all eleven

Every one of them shows the pre-rebrand window chrome:

- The activity bar carries the old **CK 3T** mark. It is now the PX mark, and
  the container is titled **Paradox Modding Toolkit**, not **CK3**.
- The sidebar shows the old **TOOLS** tree, including two rows that no longer
  exist: **GUI Layout Preview** (retired, replaced by the [[GUI Editor]]) and
  the **Learn** group (the bundled tutorial moved out of the extension). The
  whole tree is now the **Project** webview dashboard.
- The status bar reads **CK3**. It now reads **PX Toolkit**, and the tiger item
  is capitalized **Tiger**.
- The language mode reads **CK3 Script**. It is now **Paradox Script**.
- Webview panel titles are prefixed **CK3** (`CK3 GUI Tree`, `CK3 Event Graph`,
  `CK3 Mod Report`). They are prefixed **Paradox** now, and the mod report's own
  heading is plain `Mod Report`.
- Command labels sit under the old **CK3** / **CK3 Tiger** / **CK3
  Localization** palette categories, now **Paradox** / **Paradox Tiger** /
  **Paradox Localization**.

### The list

| File | What it shows | Also out of date | Page it should go back into |
|---|---|---|---|
| `completion.png` | Scope-aware completion in an event file, with the detail pane open | | [[Editor Features]], "At the cursor" |
| `hover-scripted-effect.png` | Hover card on a scripted effect: doc comment, definition link, reference count, scope | Hovers gained grouped multi-site cards in 0.3.0 | [[Editor Features]], "Hover docs, merged" |
| `find-references.png` | Find all references across mod and vanilla | | [[Editor Features]], "Navigation" |
| `tiger-problems.png` | tiger reports in the Problems panel, with the `ck3-tiger(...)` keys | Problems now also carry confidence, and the status item says "Tiger" | [[Editor Features]], "tiger integration" |
| `gui-widget-tree.png` | The widget tree of `hud.gui` | Predates the **Focus subtree** button and the source-line flash | [[Sidebar Views]], "GUI Widget Tree" |
| `localization-coverage.png` | The Localization Coverage tree expanded per language | Missing rows now carry an inline **Add Localization...** action | [[Sidebar Views]], "Localization Coverage" |
| `mod-report.png` | The mod report rendered as markdown | Heading is now `Mod Report`, and counts are per focused mod | [[Sidebar Views]], "The mod report" |
| `sidebar-views.png` | The whole activity-bar container, every view at once | Superseded in substance by `project-view.png`. Retake as the container with the five mod views expanded, or drop it | [[Sidebar Views]], intro |
| `dds-viewer.png` | The full `.dds` preview panel with format, size and alpha checkerboard | | [[DDS and Images]], "Open a texture in a full preview" |
| `hover-dds-preview.png` | An inline `.dds` texture preview in a hover card | | [[DDS and Images]], "Preview a texture inline" |
| `workspace-overview.png` | A mod file beside its vanilla `_activity_type.info` doc, with the mod folder tree | The `.info` half is already covered by `info-docs-side-by-side.png`. Retake it for the **multi-mod workspace** it is named after, or drop it | [[Multi Mod and Translation]], "Working on many mods at once" |

### Nice to have, not a retake

[[Getting Started]] and [[Configuration]] have never had a screenshot. A shot of
the Setup & Health Check report, and one of the Settings UI showing the four
`px.` groups, would help both.

## Screenshots that are current

Taken on 2026-08-11 for 0.3.0, or 2026-08-25 for the tool pages. Leave them
alone.

`project-view.png`, `event-simulator.png`, `dds-viewer.png`,
`sticky-scroll-outline.png`, `gui-tree-focus-subtree.png`,
`info-docs-side-by-side.png`, `vanilla-examples-picker.png`,
`gui-editor-overview.png`, `gui-editor-inspector.png`,
`gui-editor-library.png`, `gui-editor-layers.png`, `gui-editor-nudge.png`,
`gui-editor-datafunction-tooltip.png`, `flag-editor.png`,
`flag-editor-instances.png`, `flag-editor-canvas-drag.png`,
`flag-editor-mod-picker.png`, `event-graph.png`, `event-graph-chain.png`,
`event-graph-chain-depth.png` (unused spare: the depth-slider crop).

`event-graph-focus.png` (pre-sequencing layout) is retired; the README now
embeds `event-graph.png`.

## How to retake

Match the current set so the wiki reads as one session:

- Same mod: *Cultivation: The Path to Immortality*, opened as a CK3 workspace.
- Same dark theme and window size as the 0.3.0 shots.
- Full window, not a cropped panel, except where the current set crops.
- PNG, written over the existing filename, so no page link has to change.
