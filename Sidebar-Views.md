# Sidebar Views

The toolkit adds a **Paradox activity-bar container** (its icon appears in the far-left strip of VS Code) holding the Project panel and a set of views that give you a live picture of your mod. This page covers each one.

## The views are mod-scoped

With multiple mods open, these views show **one mod at a time**. By default they follow the active editor: the mod that owns the file you are editing. To pin a specific mod instead, use the focus dot in the Project panel or run **Paradox: Pick Focus Mod** (there is a button in the view headers). Switching is instant, because all mods are indexed once at launch and the views just re-filter in memory. See [[Multi Mod and Translation]].

## Project

The panel at the top of the container, and the first thing to look at. Everything below the game header is a collapsible section, and each one remembers whether you left it open.

![The Project view: active game, workspace mods with focus and index switches, toggles, and the grouped tools](images/project-view.png)

**Header.** Names the active game with an "auto-detected" or "set manually" badge. Click it to open the extension's settings with the Workspace scope selected, which is where `px.gameId` lives when detection guessed wrong.

**Workspace Mods.** Every mod in the workspace as a row with two controls: a **focus dot** (pin the sidebar views to this mod, or leave "Follow active editor" selected) and an **index switch** (turn indexing off for a mod you are not working on, backed by `px.excludedMods`). The focus dots only appear once two or more mods are indexed, since with one mod there is nothing to choose. If the folder has no mod descriptor, the empty state offers **Create descriptor.mod** rather than a dead end.

Then four launcher sections, in this order:

- **View** - Event Graph, Examples Wiki, Wiki, Mod Report, Simulate Event, GUI Widget Tree, GUI Editor, Convert Image to DDS, and on the games that have coats of arms the Flag Builder. The **Wiki** row is the toolkit's own reference shelf: the image guidelines and every diagnostic code's explanation as pages, searchable by title and body, with the Format Docs and the [[Examples Wiki]] linked from it.
- **Share** - the Steam Workshop panel and a shortcut to the mod's Workshop page in the browser. See [[Steam Workshop]].
- **Create** - **New Mod...** (a mod with its descriptor, recommended into the mod projects layout, see [[Getting Started]]) and **New Content...** (an event, decision, trait and so on, scaffolded into the right folder with its localization keys).
- **Test & Troubleshoot** - the tiger commands you reach for occasionally: Create Tiger Baseline, Find Unused Definitions, Generate the tiger config (`ck3-tiger.conf`, `vic3-tiger.conf`), Update the binary. A **Clear Game Problems (N)** row joins them while the error.log watcher has left something to clear. Running tiger itself is the status-bar item, not a row here, and on EU5, which has no tiger, the section holds nothing but that Clear row.

Rows you never use go away with **Paradox: Customize Project Panel Rows**, and every row explains itself in a hover tooltip.

**Toggles.** Live switches for the tiger new-problems-only filter (hidden for games with no tiger), the game error.log watcher (greyed out until the logs folder is known), vanilla diagnostics and scope inlay hints.

**Paths.** What the extension is *actually* using, which is the question the settings UI cannot answer: an auto-detected value looks exactly like an empty setting there. Each row names a folder or binary, the value in use, and where it came from.

| Row | Setting | Badges |
|---|---|---|
| Game | `px.gamePath` | set, detected, not found |
| script_docs logs | `px.logsPath` | set, detected, not found |
| Mod | `px.modPath` | set, detected, not found |
| Mod projects | `px.modProjectsDir` | set, not set |
| Workshop listing | `px.workshop.dir` | set, default, not found |
| Tiger | `px.tigerPath` | set, downloaded, not found |

"detected" means Steam, your Documents folder or the workspace answered; "downloaded" is the tiger copy the extension manages; "default" is `../workshop` resolved against the mod. The Tiger row only appears for games a tiger exists for. Click any row to browse for a new value (a file picker for the tiger binary, a folder picker otherwise), and the setting is written for you.

**Footer.** A quiet **Join the Discord** button. The view's own title bar has a button for this extension's keyboard shortcuts, and its `...` menu holds **Extension Settings** (Workspace scope) and **Customize Project Panel Rows**.

## Mod Overview

**What it shows:** your mod's content inventory, grouped by kind (events, decisions, traits, cultures, and so on) with counts.

**Why you care:** a quick census of what is actually in the mod, and a fast way to jump to any definition.

**How to use it:** click any item to open its definition. The title bar carries two buttons: **Show Event Graph** and **Show Mod Report**.

## Problems by Type

**What it shows:** every diagnostic, sliced severity → source·code → file. The toolkit's structural checks, tiger reports and the game's own error.log entries all feed it.

**Why you care:** it groups problems by *what kind* they are, so you can knock out a whole class at once instead of walking a flat list.

**How to use it:** expand a severity, then a source and code, then click a file to jump to the problem.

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

**How to use it:** run **Paradox: Show Dependencies of Definition at Cursor**, then click any entry to jump to the site.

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
