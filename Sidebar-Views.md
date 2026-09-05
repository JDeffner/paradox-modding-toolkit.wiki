# Sidebar Views

The toolkit adds a **Paradox activity-bar container** (its icon appears in the far-left strip of VS Code) holding the Project panel and a set of views that give you a live picture of your mod. This page covers each one.

## The views are mod-scoped

With multiple mods open, these views show **one mod at a time**. By default they follow the active editor: the mod that owns the file you are editing. To pin a specific mod instead, use the focus dot in the Project panel or run **Paradox: Pick Focus Mod** (there is a button in the view headers). Switching is instant, because all mods are indexed once at launch and the views just re-filter in memory. See [[Multi Mod and Translation]].

## Project

The panel at the top of the container, and the first thing to look at. Everything below the game header is a collapsible section, and each one remembers whether you left it open.

![The Project view: active game, workspace mods with focus and index switches, toggles, and the grouped tools](images/project-view.png)

**Header.** Names the active game with an "auto-detected" or "set manually" badge. Click it to open the extension's settings with the Workspace scope selected, which is where `px.gameId` lives when detection guessed wrong.

![The panel header naming Crusader Kings III with an "auto-detected" chip, and the tooltip saying it is the game this workspace mods](images/project-detected-game.png)

**Workspace Mods.** Every mod in the workspace as a row with two controls: a **focus dot** (pin the sidebar views to this mod, or leave "Follow active editor" selected) and an **index switch** (turn indexing off for a mod you are not working on, backed by `px.excludedMods`). The focus dots only appear once two or more mods are indexed, since with one mod there is nothing to choose. The row the views are on is lit with its name in bold, and carries a `showing` tag while the views follow the editor or a `pinned` tag once you pin it. If the folder has no mod descriptor, the empty state offers **Create descriptor.mod** rather than a dead end.

![Four workspace mods under a "Follow active editor" row, each with a focus radio and an index switch, one dimmed because its indexing is switched off](images/project-workspace-mods.png)

Then five launcher sections, in this order:

- **View** - Event Graph, Simulate Event, GUI Widget Tree, GUI Editor, Convert Image to DDS.
- **Share** - the Steam Workshop panel and a shortcut to the mod's Workshop page. See [[Steam Workshop]].
- **Info** - Join the Discord, the **Wiki** hub (image guidelines, every diagnostic code's explanation, the mod report, the Steam error-code and BBCode tables, and the Modding Tools cards for the game you pick), Credits, and the [[Examples Wiki]]. The reference links sit before the creators, so they are reached without scrolling past the list of creators.
- **Create** - **New Mod...** (a mod with its descriptor, in the game's mod folder or in the mod projects layout, see [[Getting Started]]), **New Content...** (an event, decision, trait and so on, scaffolded into the right folder with its localization keys), then the visual creators the active game has, and one row for the coat-of-arms panel: **Coat of Arms Designer** on CK3, **Flag Builder** on Victoria 3 and EU5. On CK3 the creator rows are the Trait Creator, the Dynasty Legacy Creator, the Culture Creator, the Tradition Creator and the Dynasty Tree. See [[Content Creators]].
- **Test & Troubleshoot** - the tiger commands you reach for occasionally: Create Tiger Baseline, Find Unused Definitions, Generate the tiger config (written to `<mod>/.px-toolkit/ck3-tiger.conf` or `vic3-tiger.conf`, so an upload never ships it), Update the binary. A **Clear Game Problems (N)** row joins them while the error.log watcher has left something to clear. Running tiger itself is the status-bar item, not a row here, and on EU5, which has no tiger, the section holds nothing but that Clear row.

![The View group: Event Graph, Simulate Event, GUI Widget Tree and GUI Editor](images/project-view-group.png)

![The Info group: Join the Discord, Wiki, Credits and Examples Wiki](images/project-info-group.png)

![The Create group on CK3: New Mod, New Content, the five creators and the Coat of Arms Designer](images/project-create-group.png)

![The Test & Troubleshoot group: Create Tiger Baseline, Find Unused Definitions, Generate ck3-tiger.conf and Update ck3-tiger](images/project-test-troubleshoot-group.png)

Rows you never use go away with **Paradox: Customize Project Panel Rows**, and every row explains itself in a hover tooltip.

![The "Customize the Project panel rows" quick pick, opened from the panel's ... menu, with a checkbox and a command id per row](images/project-panel-customize-rows.png)

**Toggles.** Live switches for the tiger new-problems-only filter (hidden for games with no tiger), the game error.log watcher (greyed out until the logs folder is known), vanilla diagnostics and scope inlay hints.

![The Toggles group: tiger new problems only, watch game error.log, diagnose vanilla files, and scope inlay hints](images/project-toggles.png)

**Paths.** What the extension is *actually* using, which is the question the settings UI cannot answer: an auto-detected value looks exactly like an empty setting there. Each row names a folder or binary, the value in use, and where it came from.

| Row | Setting | Badges |
|---|---|---|
| Game | `px.gamePath` | set, detected, not found |
| script_docs logs | `px.logsPath` | set, detected, not found |
| Mod | `px.modPath` | set, detected, not found |
| Mod projects | `px.modProjectsDir` | set, not set |
| Workshop listing | `px.workshop.dir` | set, default, not found |
| Tiger | `px.tigerPath` | set, downloaded, not found |

"detected" means Steam, your Documents folder or the workspace answered; "downloaded" is the tiger copy the extension manages; "default" is what an empty `px.workshop.dir` resolves to, `.px-toolkit/workshop` inside the mod or an existing `workshop` folder beside it. The Tiger row only appears for games a tiger exists for. Click any row to browse for a new value (a file picker for the tiger binary, a folder picker otherwise), and the setting is written for you.

![The Paths group listing the game, script_docs logs, mod, mod projects, Workshop listing and tiger paths, each with a detected, set, default or downloaded chip and its path](images/project-paths.png)

**Footer.** A quiet **Join the Discord** button. The view's own title bar has a button for this extension's keyboard shortcuts (the Keyboard Shortcuts editor filtered to the extension, see [[Configuration]]), and its `...` menu holds **Extension Settings** (Workspace scope) and **Customize Project Panel Rows**.

## Mod Overview

**What it shows:** your mod's content inventory, grouped by kind (events, decisions, traits, cultures, and so on) with counts.

**Why you care:** a quick census of what is actually in the mod, and a fast way to jump to any definition.

**How to use it:** click any item to open its definition. The title bar carries two buttons: **Show Event Graph** and **Show Mod Report**.

## Problems by Type

**What it shows:** every diagnostic, sliced severity → source·code → file. The toolkit's structural checks, tiger reports and the game's own error.log entries all feed it.

**Why you care:** it groups problems by *what kind* they are, so you can knock out a whole class at once instead of walking a flat list.

**How to use it:** expand a severity, then a source and code, then click a file to jump to the problem. The title bar carries **Open the Problems Panel** and **Clear Game Problems**. A code row offers **Explain Code**, which opens that code's page in the Wiki hub, and **Suppress Code**, which adds it to `px.diagnostics.ignore` after a confirm. A file row offers **Reveal in Explorer** and **Next Problem in File**.

## Localization Coverage

**What it shows:** per language, which keys are **missing** (referenced but never defined), **orphaned** (defined but unused), and **untranslated** (present but blank).

**Why you care:** missing loc is the most common reason a mod shows raw keys in game, and this makes the gaps visible per language.

**How to use it:** missing entries carry an inline **Add Localization...** action that writes the entry for you. Blank values count as untranslated, so the view doubles as a translation progress tracker.

The translation launchers sit in this view's title bar, next to the numbers they act on: **Add Language (scaffold files)** and **Translate Missing Keys (one by one)**, with **New Translation Mod** in the `...` menu. See [[Multi Mod and Translation]].

## Overrides & Conflicts

**What it shows:** what your mod shadows in vanilla, with the resolved winner marked (script overrides are LIOS, last wins; GUI is FIOS, first-in-only-served, which is a common trap). It also flags definitions that **two of your workspace mods** both declare, noting that launcher load order decides those.

**Why you care:** overrides are invisible until they bite. This surfaces every one, including the GUI first-in-only case where a later definition is silently ignored, and mod-vs-mod collisions between the mods you have open.

## Dependencies

**What it shows:** for the definition at your cursor, what references it and what it references, grouped by kind.

**How to use it:** run **Paradox: Show Dependencies of Definition at Cursor**, then click any entry to jump to the site. The title bar has **Show for Cursor**, **Clear the Dependencies View** and an info note saying what the view answers; each row offers **Show Dependencies of This**, **Find All References** and **Copy Name**.

## Event Graph

**What it shows:** your events, on_actions and decisions wired to each other, laid out so left to right means "happens after", with an inspector that edits events as words rather than script. Open it with **Paradox: Show Event Graph** (`Ctrl+Alt+G`), the Mod Overview title bar, or the button on the editor title of an events / on_action / decisions file.

**Why you care:** event chains get tangled fast, and a picture of who triggers whom (plus a place to edit the events themselves) beats scrolling files.

It is a full workbench with its own page: **[[Event Graph]]** covers the time-axis layout, step rows, chain focus, the structured inspector and the pending-edit save model.

## GUI Widget Tree

**What it shows:** the PdxGui widget hierarchy of a `.gui` file as a collapsible tree, with type badges, names, `using` refs and animation states.

**Why you care:** GUI files nest deeply and reuse templates; a structural tree is far easier to navigate than raw text.

**How to use it:** open a `.gui` file and run **Paradox: Show GUI Widget Tree** (`Ctrl+Alt+W`, or the tree icon on the editor title). Click a node to jump to its source; the widget's line also flashes in the editor with a range highlight and an overview-ruler mark. Filter by name, and it refreshes on save.

![Focus subtree pins one branch of the widget tree](images/gui-tree-focus-subtree.png)

**Focus subtree** (`Ctrl+Alt+H`) pins one branch: clicking around *inside* it navigates without re-narrowing, `h` on a deeper node re-focuses there, and Esc zooms back out. The button says what it does in each mode.

To work on the file visually rather than structurally, see [[GUI Editor]].

## The Mod Report

**Paradox: Show Mod Report** (`Ctrl+Alt+R`) renders the whole dashboard as one page in the toolkit's own panel style: content counts by kind, problems by source and severity, localization coverage per language, and the override map. Reach it from the Mod Overview title bar, the View section of the Project panel, or the palette.

It counts only the focused mod's diagnostics, and it reuses its panel instead of leaving dirty tabs behind.
