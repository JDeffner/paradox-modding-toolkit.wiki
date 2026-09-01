# Steam Workshop

Publish and maintain your mod's Workshop item from VS Code, without opening the Paradox launcher. One panel holds the item's description, tags, preview image, translations and live statistics, and it is the only place in the toolkit that uploads anything.

The upload goes through the Steam client's own UGC API, the same API the launcher uses. That means no credentials: your running, logged-in Steam session is the authorization. Steam must be running and logged into an account that owns the game. While an upload runs, Steam shows you as in-game (the API initializes under the game's app id). That lasts as long as the upload and ends with it.

The native Steam binding runs in a separate child process, so a wedged Steam client or a native crash cannot take the extension host down with it. If the process goes silent for five minutes the toolkit closes it and tells you to restart Steam.

Works for all three games. Crusader Kings III keeps the item id in `descriptor.mod`; Victoria 3 and Europa Universalis V keep it in a small toolkit file, because their `metadata.json` has no field for it. See [[Supported Games]].

## Open the panel

**Paradox: Open Steam Workshop Panel** opens it, and so does the **Steam Workshop Panel** row in the Project panel's Share group ([[Sidebar Views]]). The panel opens on the focused mod; when the workspace holds more than one mod, a dropdown in the toolbar switches between them. If no mod folder is open, the command says so instead.

**Paradox: Open Steam Workshop Page** opens the item in your browser. Both commands sit in the Share group.

The panel queries Steam once per mod, not on every keystroke, so editing fields costs nothing. The circular arrow button in the toolbar re-queries on demand. The word next to it reads `live`, `asking Steam…` or `Steam unreachable`, and the unreachable state carries the reason as a tooltip.

## What the panel shows

The **Item** section puts what your mod says next to what Steam says:

- the **preview image** (from the mod, or the item's current preview when the mod has none), with a Change button,
- **Title**, **Mod version** and **Game version**, all editable,
- **Visibility**, **Tags** as chips, and the **Files** row telling you where the listing text is stored,
- the item id, or a **Link existing item…** button when the mod has never been published,
- the created and last-updated dates, and a `BANNED by Steam` note if that ever applies.

**Statistics** appears once Steam answers: subscribers, favorites, page visits, votes up, votes down and comments. Steam does not return every counter for every item, so a tile that has no number is left out rather than shown as zero.

## Publish and update

Upload opens a confirmation dialog before anything reaches Steam. It re-offers the three parts of an upload as switches, so dropping the mod files while keeping a description fix is one click:

- **Mod files**: every file of the mod, replacing what subscribers have.
- **Details**: title, description, visibility, tags, preview image.
- **Translations**: the languages you have drafted text for, listed by name.

The dialog also repeats the changenote and the visibility that ride along, and it says plainly what Steam does not: an update reaches subscribers within minutes, there is no rollback, Steam keeps no previous version, and the toolkit cannot recover anything an upload overwrote. Read the switches before you confirm. If you uncheck everything, the upload is skipped with a notice.

A new item is created **private**. Nothing is visible to anyone else until you set the visibility yourself, in the panel or on the Workshop page. The visibility dropdown offers Private, Friends only, Unlisted and Public.

What gets uploaded as content is a staging copy of the mod, not the folder in place. Entries starting with a dot are left out at every level (`.git`, `.vscode`, the toolkit's own config folder), except `.metadata`, which is the descriptor for Victoria 3 and EU5. The workshop listing folder is excluded too, even when it sits inside the mod. The staging copy is deleted when the upload ends.

If Steam reports that you have not accepted the Workshop legal agreement, the toolkit warns you and offers to open it. The item stays hidden until you do.

### Where the item id lands

On first publish the toolkit creates the item, writes the id down, and only then uploads. A failed upload therefore leaves you with an item you can retry into, never an orphan.

- **Crusader Kings III**: `remote_file_id` in `descriptor.mod`, which is where the game's own tooling looks. Because the id is written before the upload, the uploaded descriptor carries it.
- **Victoria 3 and EU5**: `publishedFileId` in `<mod>/.vic3modding/workshop.json` or `<mod>/.eu5modding/workshop.json`.

### Link an existing item

Mods first uploaded through the launcher already have an item. Click **Link existing item…**, and the panel lists your published items for this game with their ids and last update dates. Pick one and its id is written down exactly as a fresh publish would write it. The next upload updates that item instead of creating a second one.

## The listing as files

The description and its translations are text you will edit, review and regret changing at some point, so the panel can keep them as files next to the mod instead of inside it:

```
<project>/
  mod/                          the mod content, the part that uploads
  workshop/
    item.json                   {"title": "...", "publishedfileid": "..."}
    description.bbcode          the default-language description
    german/title.txt
    german/description.bbcode   one folder per translated language
    changelog/                  changenote sources (see below)
```

This is the layout **Paradox: New Mod** creates (`px.modProjectsDir`, see [[Getting Started]]), and the same layout the shared Workshop CI expects. The listing versions and diffs like code, and the upload never ships it.

`px.workshop.dir` sets the location, resolved against the mod's content folder. The default is `../workshop`, the sibling folder above. Absolute paths work.

While the folder exists it is the canonical store: the panel reads from it and writes back to it as you type. Without it, drafts go to `<mod>/.ck3modding/workshop.json` (`.vic3modding`, `.eu5modding` for the other games) instead. One exception makes the mod projects layout behave from the very first save: when the mod root is a folder literally named `mod` and the workshop folder is its sibling, the panel creates the folder rather than dropping a `workshop.json` inside the content. The Files row in the panel always names which store is in use, with the resolved path beside it and a shortcut to the two settings.

### Download the listing from Steam

The download button in the toolbar pulls the live listing into those files: `description.bbcode`, one folder per language whose text differs from the default, and `item.json`. It asks Steam about every Workshop language in one query, so translations you added on the website come down too.

This overwrites. The confirmation dialog lists the exact folder, the exact files, and the fact that local text never uploaded to Steam is lost. Commit or copy first if it matters.

The button is also how you set the folder up in the first place, which is why it warns before creating one **inside the game's Documents mod folder**. Every installed mod lives there, and every one of them resolves the default `px.workshop.dir` to the same `mod/workshop` path, so their listings would overwrite each other. The dialog recommends the mod projects layout, or pointing `px.workshop.dir` somewhere outside that folder.

## Changenotes from the changelog

The changenote box is prefilled for you. It prefers the changelog entry matching the mod version in the descriptor, and falls back to the subject of the mod's last git commit.

`px.workshop.changelog` says where to look, resolved against the workshop folder. The default is `changelog`. It can point at either shape:

- **A folder**: the file named after the version, so `1.2.md`, `v1.2.bbcode`, `1_2.txt`. No match means no entry, deliberately. Picking "the newest file" would ship the wrong note after a forgotten version bump.
- **A single file with headlines**: the section under the first headline containing the version, in Markdown (`## 1.2.0`) or BBCode (`[h2]1.2.0[/h2]`). The section runs to the next headline at the same level or shallower, so a `### Fixed` subsection stays inside its version.
- **A single file without headlines**: the whole file.

Markdown is converted to Steam BBCode on the way: headings, bold, italic, strikethrough, links, images, bullet and numbered lists, rules and fenced code blocks. Inline backticks are dropped, since Steam's `[code]` is a block.

The dropdown under the box names the source, `From changelog: 1.2.md`, `From last git commit` or `Manual changenote`, and switches between them. When no entry was found it says which path and which version it looked for. Typing in the box switches it to Manual: whatever stands in the box is what uploads, nothing else. The `?` button next to it documents the whole system.

Translation submits carry no changenote of their own. One upload should read as one entry on the item's Change Notes tab, not one per language.

## Edit the listing in the panel

**Title, Mod version, Game version.** These write straight into `descriptor.mod` (`name`, `version`, `supported_version`) or into `metadata.json` (`name`, `version`, `supported_game_version`). Lowering either version asks first, because a downgrade is usually a typo: subscribers never see one as an update, and the changelog lookup follows the mod version. A wildcard game version like `1.16.*` survives hotfixes.

**Tags** are chips. The add button offers the launcher's own tag list (Alternative History, Balance, Bookmarks, and so on through Warfare) with a search box, plus a Custom tag entry. Every change rewrites the descriptor's `tags` block. The launcher list is a `.mod` descriptor concept, so on Victoria 3 and EU5 the add button goes straight to free text.

**Preview image.** Change copies the file you pick into the mod as `thumbnail.<ext>` and, for CK3, points `picture=` at it. The mark on the thumbnail states what Steam wants: a square image (the Workshop renders it 1:1), 512x512 or larger, PNG or JPG, under 1 MB. Steam rejects anything 1 MB or larger, so an oversized image is announced and the upload keeps the item's current preview instead of failing.

**Description.** Type in Steam's BBCode. An Edit | Preview toggle renders the draft the way the Workshop page will, headings, lists, links, quotes, code, tables, spoilers and images included. Everything is escaped and only `http` and `https` links render, so the preview is safe whatever the text holds. Fetch from Steam replaces the draft with the live text (it asks first when your draft differs). Open file opens `description.bbcode` in a real editor. Reload discards the panel's unsaved edits and re-reads the local files.

**Translations.** Add a language and you get a title and a description for it, shown to Workshop visitors browsing Steam in that language. The languages your mod already has localization folders for are offered first, marked `in this mod's localization`. Each row has its own Edit | Preview toggle and its own open-file button, and an empty row says `empty - will not upload`. When Steam has answered, an `on Steam:` line under each row shows what the Workshop currently serves for that language, with a button that pulls it into the draft. Uploading translations is one Steam submit per language, done in the same session as the main submit.

Drafts save as you type, to the workshop folder when it exists and to `workshop.json` otherwise. Nothing reaches Steam until you press Upload.

## BBCode is a language

`.bbcode` files are a first-class language in the editor, so the listing edits like source.

- Syntax highlighting for tags and their parameters, headings, bold, italic, underline and strikethrough content, `[code]` and `[noparse]` blocks, and bare links. Bracket matching and auto-closing come with it.
- Tag completion on `[` with snippets that place the closing tag and put the cursor inside, and a plain closer list after `[/`. The set is what Steam actually renders: `h1` to `h3`, `b`, `i`, `u`, `strike`, `spoiler`, `url`, `img`, `list`, `olist`, `*`, `quote`, `code`, `noparse`, `hr`, tables and `previewyoutube`.
- A live preview, exactly like Markdown's. Two buttons in the editor title bar open it to the side (`Ctrl+K V`) or in place (`Ctrl+Shift+V`). The preview tab has its own eye icon, and its title button (**Paradox: Show BBCode Source**) jumps back to the file. It follows whichever `.bbcode` file you are editing, and it uses the same renderer as the panel.
- A blue `BB` file icon in the Explorer.

## When something goes wrong

Every result arrives as a normal VS Code notification and a line in the **Paradox Modding Toolkit** output channel: upload done, upload failed, listing pulled, preview skipped. The notification survives switching away from the Workshop tab, and the output channel keeps the raw error next to the readable one.

Steam's own error phrases are accurate but bare, so the toolkit adds what each usually means for a Workshop upload:

| Steam says | What it usually is |
|---|---|
| limit exceeded | The description passed Steam's 8000-character cap (titles cap at 128) |
| access denied, insufficient privilege | The logged-in account does not own this item. A linked item id must belong to the account Steam is signed into |
| user not logged on | Steam is not signed in |
| file was not found | A path Steam was given does not exist. Re-check the preview image and the mod's content |
| parameter is invalid | Often a malformed tag or visibility value. Check the descriptor's `tags` block |
| request is a duplicate | Steam already processed an identical update. Refresh the panel before retrying |
| operation timed out, no connection | Steam did not answer. Usually transient, retry |
| generic failure | Steam's catch-all. Retry once, then check the item on its Workshop page |

`Steam init failed` means the client is not reachable at all: start Steam and sign into an account that owns the game.

## One rule about `picture=`

The descriptor's `picture=` must be a **bare file name in the mod root**, which is all the launcher accepts anyway. The toolkit refuses anything else when choosing what to upload as the preview: a value with a path separator, a `..`, or an absolute path is dropped rather than joined, because that value decides which file leaves your machine. When it is dropped, the search falls back to `thumbnail.png`, `thumbnail.jpg` and `thumbnail.jpeg` in the mod root.

## Related

- [[Getting Started]] for the mod projects layout that puts `workshop/` next to `mod/`.
- [[Configuration]] for `px.workshop.dir`, `px.workshop.changelog` and `px.modProjectsDir` in the full settings list.
- [[Multi Mod and Translation]] for the localization work that feeds the suggested translation languages.
- [[Running the Game]] for testing the build before you upload it.
