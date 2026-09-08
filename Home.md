# Paradox Modding Toolkit

Mod development for **Crusader Kings III**, **Victoria 3** and **Europa Universalis V**, in VS Code, end to end.

The extension bundles a language server with a real Paradox-script parser, so you get completion that knows what scope you are in, hover docs merged from the game's own `script_docs` dumps, instant diagnostics for the silent-failure class of bugs (unbalanced braces, missing BOM, folder-name traps), deep [tiger](https://github.com/amtep/tiger) integration, an event simulator, an interactive event graph, a pixel-accurate visual GUI editor, visual creators for CK3 content (traits, cultures, traditions, dynasty legacies, dynasties, coats of arms), DDS texture tooling, a searchable Examples Wiki built from vanilla usage, Steam Workshop publishing straight from the editor, and a set of activity-bar views (mod inventory, localization coverage, overrides and conflicts).

Everything the toolkit "knows" is derived from the game itself: your `script_docs` dumps, the vanilla files, Paradox's own `_*.info` format docs, a small verified schema table. After a game patch, regenerate your dumps to update the engine vocabulary. Bundled snapshots, schemas and visual layout rules may still need a toolkit update.

**Build with the language server:** [[Editor setup|Outside VS Code]] · [[Install packages|npm Packages]] · [[Embed in an application|Embedding]] · [[Wire protocol|Protocol Reference]]

Two more things worth knowing up front:

- **Other editors and applications:** the language server uses standard LSP over `--stdio`. The Neovim setup is tested; Zed and Helix integrations are unverified. See [[Outside VS Code]] and [[npm Packages]].
- **Modding with an AI agent** is a sibling project, not part of the extension: [paradox-ai-modding](https://github.com/JDeffner/paradox-ai-modding) holds the agent skills for Crusader Kings III and Victoria 3, for any agent that reads `SKILL.md` files.

## Beta notice

The current release is **0.4.1 (beta)**: the visual content creators, the reworked Steam Workshop panel, the wiki hub with its Modding Tools pages, and one `.px-toolkit/` config folder per mod. It is already useful day to day, but it is a young project: features, commands, settings and defaults will still move, and you will hit rough edges. That also means your feedback lands directly on the roadmap.

- **GitHub issues:** <https://github.com/JDeffner/paradox-modding-toolkit/issues>
- Wrong or missing folder mappings, especially for EU5, have their own **Schema gap** issue form.

Concrete bug reports (what you did, what happened, what you expected) are the most useful thing you can send.

Want to work on the toolkit itself? [[Contributing]] covers setup, the development loops and the PR flow.

**Coming from the old CK3 Modding Toolkit?** The extension changed its identity in 0.3.0 and the old listing does not update into this one. Read [[Upgrading]] first, it is a five-minute migration.

## Start with your task

- **[[Create my first mod|First Mod]]**: make a CK3 decision, edit its text, validate it and find it in the game.
- **[[Open an existing mod|Getting Started]]**: choose the right folder and run Setup.
- **[[Build a submod or translate a mod|Multi Mod and Translation]]**: choose parent mods, load order and the files to edit.
- **[[Use another editor|Outside VS Code]]**: tested Neovim setup and the status of other clients.
- **[[Troubleshooting]]**: start from the symptom.

## Where to go next

**Getting the extension running**

- **[[Feature Overview]]** - the visual tour: every major feature with a screenshot.
- **[[Getting Started]]** - install the extension, open your mod folder, run Setup, and dump your own game data.
- **[[Supported Games]]** - what CK3, Victoria 3 and EU5 each get, how the game is detected, and where each one writes its dumps.
- **[[Editor Features]]** - the day-to-day guided tour: completion, hover, navigation, diagnostics, tiger, and the workflow commands.
- **[[Examples Wiki]]** - the searchable browser over every trigger, effect, target, modifier, datafunction and variable your game knows, with real vanilla examples and per-scope listings.
- **[[Sidebar Views]]** - the Project dashboard and the activity-bar views (mod overview, problems, localization coverage, overrides, event graph, GUI widget tree).
- **[[Content Creators]]** - the CK3 forms that write a trait, a culture, a tradition, a legacy track, a dynasty or a coat of arms into your mod.
- **[[GUI Editor]]** - the visual `.gui` designer: select, drag, inspect, and write your file surgically.
- **[[Event Graph]]** - the event workbench: chains laid out left to right in firing order, with an inspector that edits events as words, not script.
- **[[Flag Builder]]** - the coat-of-arms editor for Victoria 3 and EU5: compose, drag, recolor and save flags as script. CK3 gets the Coat of Arms Designer instead, on [[Content Creators]].
- **[[DDS and Images]]** - preview `.dds` textures inline, convert PNG/JPEG/WebP to DDS, and the measured image-size guidelines.
- **[[Steam Workshop]]** - publish and update your mod's Workshop item from the editor: description, tags, translations, changenotes and live statistics.
- **[[Running the Game]]** - the Run button and F5: debug mode, the per-game launch presets, and permanent option sets in `launch.json`.
- **[[Custom Calendars]]** - show a total conversion's own eras on every script date, and generate the in-game date localization.

**Reference**

- **[[Configuration]]** - every setting, grouped, plus the default keybindings, the full `# px:ignore` inline-suppression documentation and the diagnostic-code list.
- **[[Steam Workshop Error Codes]]** - every Steam result code a Workshop upload can fail with, what each one means, and the ones you meet uploading without the toolkit.
- **[[Multi Mod and Translation]]** - working on many mods at once, submods and compatibility patches, translating another mod, and the optional per-mod workspace files.
- **[[Outside VS Code]]** - running the language server standalone from neovim, Zed, Helix, or embedding it in your own application.
- **[[npm Packages]]** - `@px-lsp/server` and `@px-lsp/protocol`: install, package layout, and a tested embedding quickstart.
- **[[Embedding]]** - the process contract, initialization options and document-sync conventions for hosting the server in an application.
- **[[Protocol Reference]]** - the method-by-method wire reference for the custom `paradox/*` requests.
- **[[Upgrading]]** - migrating from the old `JDeffner.ck3-modding-toolkit` listing.
- **[[Credits]]** - the upstream projects, data sets and communities this stands on.
