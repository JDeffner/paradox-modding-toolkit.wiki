# Contributing

The toolkit is GPL and built to be extended. The canonical contributor docs live in the repo and travel with the code:

- [`CONTRIBUTING.md`](https://github.com/JDeffner/paradox-modding-toolkit/blob/main/CONTRIBUTING.md) - setup, tests, the rules that get PRs merged, the PR flow.
- [`docs/webviews.md`](https://github.com/JDeffner/paradox-modding-toolkit/blob/main/docs/webviews.md) - how the visual tools (GUI editor, event graph, Flag Builder, Workshop panel, Examples Wiki) are built, and the checklist for adding a new one.
- [`AGENTS.md`](https://github.com/JDeffner/paradox-modding-toolkit/blob/main/AGENTS.md) - the full architecture and conventions reference.

This page is the short version, with the development loops spelled out.

## What helps most

Concrete examples from real mods: a script snippet the toolkit handles wrongly, with the file it came from. Wrong or missing folder mappings (especially EU5) have their own **Schema gap** issue form, and the per-game schema tables (`packages/server/src/games/<game>/schema.ts`) are deliberately small and community-editable, so fixing one is a good first PR.

## Setup

You need Node 22 or newer and [pnpm](https://pnpm.io). A game install is not required for most work.

```
git clone https://github.com/JDeffner/paradox-modding-toolkit.git
cd paradox-modding-toolkit
pnpm install
pnpm run compile
```

## The three development loops

Pick by what you are iterating on, fastest first.

### 1. Browser preview, for UI work

```
pnpm run preview:webviews
pnpm run preview:webviews -- path/to/some_window.gui
```

This starts a dev server on `http://localhost:5317` with two pages:

- **`/gallery`** renders every px-ui component (buttons, menus, dialogs, toasts, color picker, sortable lists) from the live stylesheet. Edit anything under `packages/vscode/src/webviews/shared/` and the page reloads on save.
- **`/gui`** boots the real GUI editor over a stub host, laying out the `.gui` file you passed. Nothing is written to disk.

Buttons at the bottom right switch between a Dark and a Light stand-in for the VS Code theme. You get real browser devtools here, which webviews inside VS Code never give you.

### 2. Live panels, for feature work

Run the bundle watcher in the checkout:

```
pnpm run watch:webviews
```

Then either:

- **Press F5** in VS Code. The tracked launch configuration builds everything and opens an Extension Development Host with the toolkit loaded. Panels in that window reload themselves whenever a bundle is rebuilt, and come back exactly where you were.
- **Use an installed test build.** Run `pnpm run package:test` once (it builds a .vsix and installs it into your own VS Code), then set the `px.dev.webviewSource` setting to the checkout's `packages/vscode/dist/webview` folder, for example:

  ```
  "px.dev.webviewSource": "C:/dev/paradox-modding-toolkit/packages/vscode/dist/webview"
  ```

  The installed extension now loads its webview bundles from your checkout and reloads open panels on every rebuild. Leave the setting empty when you are not developing; it does nothing for normal use.

A reload loses no state: the host side of each panel owns the state and pushes it back to the rebooted app. Extension-host code itself (`panel.ts`, `extension.ts`, the language server) cannot hot-swap; rebuild with `pnpm run compile` and run `Developer: Reload Window`.

### 3. The packaged artifact

```
pnpm run package:test
```

builds the real .vsix and installs it. Do this before calling a change done; it is the only loop that runs exactly what ships.

## Verify before you push

```
pnpm run typecheck
pnpm run lint
pnpm test
```

Some test suites need paths to a game install or a mod corpus, read from a gitignored `dev-paths.json` (copy `dev-paths.example.json`). Without it they skip, loudly, and that is fine. If you touched `packages/server/src`, also run `node scripts/check-game-boundary.mjs`.

## Sending a PR

Branch from `main` (`feat/`, `fix/`, `docs/`, `chore/`), add one changelog bullet under "Unreleased" in `packages/vscode/CHANGELOG.md`, and open the PR. CI and an automated review run on every PR; the maintainer squash-merges. The full rules, including the ones that will get a PR bounced (hand-written game knowledge, `vscode` imports in the server, per-game `if` checks), are in [`CONTRIBUTING.md`](https://github.com/JDeffner/paradox-modding-toolkit/blob/main/CONTRIBUTING.md).
