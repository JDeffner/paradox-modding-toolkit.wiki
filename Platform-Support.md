# Platform support

The game files, language server and Steam client must be available where the extension runs. A remote editor changes that location.

| Environment | Current support and setup |
|---|---|
| Local Windows VS Code | The primary development and manual-test environment. Steam paths and Documents folders are detected where possible. Run Setup and check the displayed paths. |
| Local Linux or macOS VS Code | The language tooling uses Node and platform paths, but the complete desktop workflow is not covered by the current manual verification. Set `px.gamePath` and `px.logsPath` if detection fails. Treat game launching and Workshop publishing as unverified until tested on your installation. |
| WSL, SSH or containers | Not an end-to-end verified workflow. Paths must exist in the extension host's filesystem. A Windows drive path is not a Linux path. A remote language server cannot use your local logged-in Steam client for Workshop uploads. Use a local VS Code window for publishing. |
| Non-Steam game installation | Set `px.gamePath` to the game's data folder and `px.logsPath` to its dump folder. Language features read those files. Steam auto-detection, game launching and Workshop upload are separate features and are not promised for this setup. |
| Bare LSP client | Follow [[Outside VS Code]]. Set `settings.gameId` explicitly; game auto-detection belongs to the VS Code client. |
| Browser application | Use `@px-lsp/server/browser`. It reads an in-memory script document and supplied data, with no filesystem, game process or Steam client. See [[Embedding]]. |

The standalone server currently advertises Node.js 18 or newer; the bundled Windows zip includes its own Node runtime. Developing the toolkit requires the newer version in the repository's `engines.node` field. Do not use the development requirements as the standalone installation instructions.

For all games, [[Supported Games]] lists data sources and feature limits. For missing paths, start with [[Troubleshooting]]. Workshop uploads require a running Steam client signed into an account that owns the game, as explained on [[Steam Workshop]].
