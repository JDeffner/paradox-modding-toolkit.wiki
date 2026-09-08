# Getting Started

This page gets the extension installed and pointed at your game in about five minutes.

New to modding? Follow [[First Mod]] after setup. If a step fails, use [[Troubleshooting]]. For non-default installations and remote editors, read [[Platform Support]] first.

## 1. Install the extension

The extension is **Paradox Modding Toolkit**, id `JDeffner.px-toolkit`. The Marketplace listing is live and carries the current beta.

- **From the Marketplace:** search for "Paradox Modding Toolkit" in the Extensions view (Ctrl+Shift+X) and install it, or run `ext install JDeffner.px-toolkit` from Quick Open (Ctrl+P).
- **From a `.vsix` file:** open the Extensions view, open the `...` menu at the top of the view, choose **Install from VSIX...**, and pick the downloaded file. Releases are attached to the [GitHub releases page](https://github.com/JDeffner/paradox-modding-toolkit/releases).

> Already using the old **CK3 Modding Toolkit** (`JDeffner.ck3-modding-toolkit`)? That is a different Marketplace listing and it will not update into this one. See [[Upgrading]] for the (short) migration.

Not a VS Code user? The language server runs standalone from any LSP client. See [[Outside VS Code]].

## 2. Create a mod, or open the one you have

### Starting fresh

Run **Paradox: New Mod** from the command palette (Ctrl+Shift+P), or click the **New Mod...** row in the Create section of the Project panel. It asks for a display name (three characters minimum, which is Steam's rule) and where the mod should live. Two layouts, and the first is offered first.

**Game mod folder (the default).** The mod is created directly under the game's own mod folder, with `.px-toolkit/workshop/` for the Workshop listing and a `.pxignore` file inside it. Nothing has to be configured, and the `.pxignore` keeps git, editor and toolkit files out of toolkit uploads. The Paradox launcher still ships the whole folder, which is why the listing folder lives under `.px-toolkit/`: that one never uploads either way.

**Mod projects folder.** Pick this and the toolkit asks once for a folder to keep your mod projects in, and remembers it as `px.modProjectsDir`. Each mod then gets its own subfolder there, with the mod content one level down:

```
Mods/                     <- px.modProjectsDir
  My Great Mod/           <- the project: git repo, notes, whatever else
    mod/                  <- the mod itself: descriptor, common/, events/, ...
    workshop/             <- the Steam Workshop listing as files
```

The point of the extra level: the Paradox launcher ships everything inside the mod folder, so a `.git` folder, design notes and the listing text are safest outside it. New Mod writes the `mod` folder; `workshop` appears the first time you save a listing in the Workshop panel. See [[Steam Workshop]].

The game still has to find the mod, so New Mod writes a link into the game's own mod folder under `Documents/Paradox Interactive/<game>/mod`. On CK3 that is a small `<name>.mod` file whose `path=` line points at your project's `mod` folder. On Victoria 3 and EU5, which use `.metadata/metadata.json` instead of a descriptor, it is a folder link (a junction on Windows, so no admin rights are needed). If the Documents folder cannot be found, the toolkit says so rather than pretending the launcher will see the mod.

Either way you are offered **Open in New Window** or **Add to Workspace** when the mod is ready, and **Paradox: Move Mod (between game folder and project folder)** converts a mod from one layout to the other later, carrying the Workshop listing with it. The folder is copied and verified before the original goes, the launcher link is rewritten, and the window switches to the moved folder. A move to the game folder leaves the project folder behind when it still holds git history or notes, and a later move back puts the mod into that same project folder again.

### Opening an existing mod

Open the folder that contains your mod's descriptor (`File → Open Folder...`). For CK3 that is the folder with `descriptor.mod`, `common/`, `events/` and `localization/` inside it; for Victoria 3 and EU5 it is the folder with `.metadata/`. In the projects layout above, open the *project* folder: the toolkit finds the mod in the `mod` subfolder.

If you keep several mods, open a parent directory that holds all of them, or add each mod as a folder in a multi-root workspace. All of them are treated as first-class mods, indexed together. There is no "primary mod" to pick. See [[Multi Mod and Translation]].

VS Code newcomers: the folder you open is your "workspace". Most of what this extension does is scoped to the mods it finds inside that workspace. Outside a mod workspace, the toolkit stays quiet: no status bar entry, no views, no commands cluttering the palette.

## 3. Run Setup

Open the command palette (Ctrl+Shift+P) and run **Paradox: Run Setup & Health Check**. It:

- detects which game this workspace mods (see [[Supported Games]]),
- finds that game's install via Steam and saves the path,
- lists the mods it will index, and any read-only parent mods,
- recommends a mod projects folder while `px.modProjectsDir` is unset,
- checks the dump folder (where the game writes `error.log` and the `script_docs` dumps),
- offers to download **tiger**, the validator the diagnostics integration wraps, where one exists for the game.

On a detected Steam installation, Setup fills in the paths. Check that it names the intended game and mod, finds the game data folder, and reports a usable data source. Open a script file: its language mode should say Paradox Script for that game, completion should offer engine words, and hovering one should show documentation. If any of those checks fail, use [[Troubleshooting]] before creating content.

The walkthrough (`Get started with the Paradox Modding Toolkit`, in VS Code's Welcome page) covers the same ground step by step if you prefer that.

## 4. Dump your own game data

Recommended on CK3, **essential on Victoria 3 and EU5**.

CK3 and Vic3 ship bundled dump snapshots, so completion works out of the box; CK3 additionally has bundled wiki tables. EU5 ships neither yet. Your own dump always wins outright, because it matches your exact game version.

1. Launch the game with the `-debug_mode` launch option, or run **Paradox: Launch Game (debug mode)** from the palette. See [[Running the Game]] for the Run button and the launch presets.
2. In game, open the console with the backtick key (`` ` ``, above Tab).
3. Type `script_docs` and press Enter. The game writes the dumps to its dump folder (`logs/` on CK3, `docs/` on Vic3 and EU5, see [[Supported Games]]).
4. Back in VS Code, run **Paradox: Reload Game Data (script_docs)**.

This gives you the exact effect, trigger, scope, event-target and modifier data for your installed version, including the scope-transition data the scope engine relies on. Do it again after a game patch to stay current. The status bar tells you which source is active ("bundled script_docs snapshot" versus "script_docs + wiki").

While you are in the console, the data-types dump does the same for the GUI and localization data-binding API (the `[Character.GetFather...]` chains). The command is `DumpDataTypes` on CK3 and `dump_data_types` on Vic3 and EU5; Setup names the right one for your game.

## 5. Find your way around

- The **Paradox icon in the activity bar** opens the Project panel and the mod views. The panel is the one place every tool has a row: View, Share, Create and Test & Troubleshoot, plus the switches and the paths in use. See [[Sidebar Views]].
- The **status bar** carries the toolkit item (click it to re-run Setup) and, in a game with a tiger, a tiger item (click it to validate).
- Keybindings ship for the busiest commands, and everything else is on the command palette under **Paradox**, **Paradox Tiger** and **Paradox Localization**. See [[Configuration]].

## Next

- **[[Feature Overview]]** for the visual tour.
- **[[Editor Features]]** for the day-to-day tour of what you get while editing.
- **[[Configuration]]** if auto-detection missed something, or you want to tune diagnostics.

Working in a workspace with a total conversion or a dozen mods? [[Multi Mod and Translation]] has the three indexing tiers and the command that stops VS Code itself from crawling the game's textures, and [`docs/PERFORMANCE.md`](https://github.com/JDeffner/paradox-modding-toolkit/blob/main/docs/PERFORMANCE.md) has the measured costs behind them.
