# Troubleshooting

Start with **Paradox: Run Setup & Health Check**. Check the active game, mod folder, game data path and dump source. Then use the symptom below.

| Symptom | Check and next action |
|---|---|
| No Project panel or mod detected | Open the mod folder with `descriptor.mod` (CK3) or `.metadata/metadata.json` (Vic3/EU5), or its supported project parent. See [[Getting Started]]. |
| Wrong game | Click the game row in Project or set `px.gameId`. One game is supported per window. |
| Syntax colors but no completion or hover | Check the file's language mode. Open the **Paradox Modding Toolkit** output channel for startup or `FATAL` errors. Run Setup again. |
| Thin completion list on EU5 | Generate the game's `script_docs` dump and point `px.logsPath` at `docs/`. EU5 has no bundled engine dump fallback. See [[Supported Games]]. |
| Data looks old after a game patch | Regenerate `script_docs` and the game's data-types dump, then run **Reload Game Data (script_docs)**. Bundled snapshots may lag the installed game. |
| A parent mod's names do not resolve | Add it with **Add Dependency Mod (parent mod)**. If a tiger conf already exists, regenerate it or update its `load_mod` entries. See [[Multi Mod and Translation]]. |
| Duplicate or conflicting diagnostics | Check the diagnostic source in Problems and disable overlapping language/validator extensions for this workspace to isolate the cause. Keep the source, message and triggering file in a bug report. |
| A texture is missing | Check the path and filename against the game's file, then open it with the DDS viewer. The visual editor does not evaluate all runtime bindings. See [[DDS and Images]] and [[GUI Editor]]. |
| A bare client misses edits made in another program | It needs dynamic file-watcher registration or its own watcher. Otherwise restart the server. Document changes made through the client still use normal LSP sync. |
| Indexing is slow or uses too much memory | Use the indexing tiers and **Reduce VS Code Indexing Load** in [[Multi Mod and Translation]]. Each VS Code window has its own server. |
| Workshop upload fails | Read the reported Steam result code, then use [[Steam Workshop Error Codes]]. Check that Steam runs on the extension host's machine. |

## Report a problem

Include the toolkit version, game and game version, operating system, local or remote workspace, steps to reproduce, expected result and actual result. Add a small script sample and relevant lines from the **Paradox Modding Toolkit** output channel. Remove personal paths or unrelated mod content before posting logs.

For performance problems, enable `px.trace.perf`, reproduce once and include the relevant timings. Turn it off afterward. `px.trace.server` records the LSP traffic and can include document text, so inspect it before sharing. Report issues on the [project issue tracker](https://github.com/JDeffner/paradox-modding-toolkit/issues).
