# Steam Workshop

Publish and maintain your mod's Workshop item from VS Code, without opening the Paradox launcher. One panel holds the item's description, tags, previews, required DLC and items, translations, changenote and live statistics, and it is the only place in the toolkit that uploads anything.

The upload goes through the Steam client's own UGC API, the same API the launcher uses. That means no credentials: your running, logged-in Steam session is the authorization. Steam must be running and logged into an account that owns the game. While an upload runs, Steam shows you as in-game (the API initializes under the game's app id). That lasts as long as the upload and ends with it.

The native Steam binding runs in a separate child process, so a wedged Steam client or a native crash cannot take the extension host down with it. If the process goes silent for five minutes the toolkit closes it and tells you to restart Steam.

Works for all three games. Crusader Kings III keeps the item id in `descriptor.mod`; Victoria 3 and Europa Universalis V keep it in a small toolkit file, because their `metadata.json` has no field for it. See [[Supported Games]].

## Open the panel

**Paradox: Open Steam Workshop Panel** opens it, and so does the **Steam Workshop Panel** row in the Project panel's Share group ([[Sidebar Views]]). The panel opens on the focused mod; when the workspace holds more than one mod, a dropdown in the toolbar switches between them. If no mod folder is open, the command says so instead.

**Paradox: Open Steam Workshop Page** opens the item, in the Steam client when Steam is installed and in the browser otherwise. Both commands sit in the Share group, and the panel's own external-link button follows the same rule.

The panel queries Steam once per mod, not on every keystroke, so editing fields costs nothing. The circular arrow button in the toolbar re-queries on demand. The line next to it reads `asking Steam…` or `Steam unreachable`, and the unreachable state carries the reason as a tooltip.

The panel lays out as one column of cards until there is real room for two, from about 1160px, with a centered cap on very wide panes. On a wide pane the cards stack in two independent columns that each pack their own: **Details**, **Description** and **Previews** on the left, **Publish**, **Mod files**, **Changenote** and **Requirements** on the right, **Translations** across the bottom. A narrow pane reads them top to bottom in that order. Labels sit above their fields, so a narrow sidebar-open window still reads.

![The Workshop panel on a published item: Details, Description and Previews on the left, Publish with its six part rows, Mod files, Changenote and Requirements on the right](images/workshop-panel.png)

## What the panel shows

The **Details** card puts what your mod says next to what Steam says:

- the **preview image** (from the mod, or the item's current preview when the mod has none), with a Change button, and the image rules on a chip in its corner that turns red when the image is too large,
- **Title**, **Mod version** and **Game version**, all editable,
- **Visibility**, **Tags** as chips, and a **Files** row whose info tip names the listing folder and the `px.workshop.dir` setting that moves it,
- the item id, or "not on the Workshop yet" for a mod that has never been published,
- the created and last-updated dates, and a `BANNED by Steam` note if that ever applies.

**Statistics** appears once Steam answers, on one row: subscribers, favorites, page visits, votes up, votes down and comments. Steam does not return every counter for every item, so a tile that has no number is left out rather than shown as zero.

While an upload or a download runs, a step strip under the toolbar names each stage and shows the percent of the one in flight. Progress stays in the toolbar, so the cards never move under your cursor.

## Publish and update

Every part of an upload is a switch in the title row of the card it belongs to, and the switches are what actually uploads. The **Publish** card lists the six parts, each with a check or a cross and what it sends right now: how many previews replace the gallery, which DLC and items, how many translations, where the changenote comes from.

- **Mod files**: every file of the mod, replacing what subscribers have.
- **Details**: title, description, visibility, tags and the thumbnail.
- **Previews**: the gallery images and videos, replacing the item's gallery.
- **Requirements**: the required DLC and Workshop items the item declares.
- **Translations**: all of them, or one language at a time.
- **Changenote**: the entry that shows on the item's Change Notes tab.

A part that is switched off is dimmed and marked **Not uploaded**, so the card reads as a plan rather than a form. **Enable all** asks before it turns everything back on. The upload confirmation reads as a last check: it lists the five parts with their switches and the sentence each carries on the Publish card, counts what goes as switches move, shows the changenote rendered the way Steam will show it with where it comes from, and states in a plain note that subscribers get an update within minutes and Steam keeps no previous version. The button says **Publish** for a new item and **Upload** for an existing one, and the line under the title names the item and its visibility. Switch everything off and the upload is skipped with a notice.

![The upload confirmation: the parts with their switches, the changenote as Steam renders it, and the note that Steam keeps no previous version](images/workshop-upload-confirm.png)

**Pre-upload checks** run in the Publish card before anything reaches Steam. A missing or overlong title, a description over 8000 bytes and a preview of 1 MB or more block the upload. A missing preview, an empty description, no tags, or a supported game version that does not cover the installed game only warn.

A new item is created **private**. Nothing is visible to anyone else until you set the visibility yourself, in the panel or on the Workshop page. The dropdown offers Private, Friends only, Unlisted and Public.

When the upload finishes, the toast names your mod and what was sent, with buttons to the item page in the Steam client and in the browser.

![The upload complete notification: what was sent, and Open in Steam](images/workshop-upload-done.png)

**Version stamps.** Every details upload also sets the mod version, the supported game version and the game as key/value tags and metadata on the item. None of it shows on the page; it lets tools compare listings without downloading them.

### What actually uploads

The content is a staging copy of the mod, not the folder in place, and the copy is deleted when the upload ends. What it leaves out is `.pxignore` at the mod root, gitignore syntax, created with defaults (`.git/`, `.vscode/`, `.claude/`, `node_modules/`, image sources, OS noise) on your first upload through the toolkit and yours to edit afterwards. `.pxignore` and `.px-toolkit/` never upload; `descriptor.mod` and `.metadata/` always do. A one-time message says why the exclusions only hold for toolkit uploads: the Paradox launcher ships the whole folder.

`.pxignore` has its own language mode, so `#` comments, `!` negation, trailing `/` folder markers and `*` / `**` / `?` globs are highlighted, `#` toggles a comment, and the file carries a slashed-circle icon in the Explorer.

If Steam reports that you have not accepted the Workshop legal agreement, the toolkit warns you and offers to open it. The item stays hidden until you do.

### Where the item id lands

On first publish the toolkit creates the item, writes the id down, and only then uploads. A failed upload therefore leaves you with an item you can retry into, never an orphan.

- **Crusader Kings III**: `remote_file_id` in `descriptor.mod`, which is where the game's own tooling looks. Because the id is written before the upload, the uploaded descriptor carries it.
- **Victoria 3 and EU5**: `publishedFileId` in `<mod>/.px-toolkit/workshop.json`.

### A mod first published through the launcher

A CK3 mod the launcher uploaded already carries its id in `descriptor.mod`, so the next upload from the panel updates that item. For Victoria 3 and EU5, write `"publishedFileId": "<id>"` into `<mod>/.px-toolkit/workshop.json` by hand. There is no button that picks an item from a list, on purpose: one careless pick would replace a published mod's files, and a Workshop update has no rollback.

## The listing as files

The description, its translations and the gallery are text and images you will edit, review and regret changing at some point, so the panel keeps them as files:

```
<mod>/.px-toolkit/workshop/
  item.json                     {"title": "...", "publishedfileid": "..."}
  description.bbcode            the default-language description
  dependencies.json             required DLC and Workshop items
  translations/german/title.txt
  translations/german/description.bbcode
  previews/                     gallery images, order.txt, videos.txt
  changelog/                    changenote sources (see below)
```

`px.workshop.dir` sets the location, resolved against the mod's content folder (absolute paths work too). Left empty it resolves to `.px-toolkit/workshop` inside the mod, which the upload leaves out; an existing `workshop` folder next to the mod, the `<project>/mod` plus `<project>/workshop` layout of [[Getting Started]], is still picked up when it is there. The listing versions and diffs like code.

**Paradox: Move Workshop Listing** (command palette) moves the folder between the two layouts in either direction. A mod that only has drafts in `workshop.json` gets its listing files created at the target. An explicit `px.workshop.dir` is cleared afterwards, since both places are what the empty default resolves to. A mod that sits directly in the game's mod folder is offered no sibling: `../workshop` there would be one folder shared by every installed mod. **Paradox: Move Mod**, which converts a whole mod between the game folder and the mod projects layout, carries the listing with it the same way.

Old root language folders (`german/` rather than `translations/german/`) are still read and move on the next save. A listing that still holds a `description.md` is converted to `description.bbcode` once, the first time the panel reads it, with a notice; the text is the BBCode the upload sent Steam anyway.

### Download the listing from Steam

The download button in the toolbar asks which parts to write, the same list as Publish plus the main preview image: details into `item.json` (title, tags, visibility), the description, the translations, the gallery images and videos, the requirements, the preview.

This overwrites. The confirmation dialog lists the exact folder, the exact files, and the fact that local text never uploaded to Steam is lost. A gallery image Steam's CDN no longer serves (it answers 404 for a while after a gallery is replaced) is reported as not downloaded, and every other part still lands. Commit or copy first if it matters. Steam is asked about every Workshop language in one query, so translations you added on the website come down too.

The button is also how you set the folder up in the first place, which is why it warns before creating one **inside the game's Documents mod folder** in the older sibling layout. Every installed mod lives there, and their listings would overwrite each other.

## Requirements

The **Requirements** card is what the item declares it needs, saved to `dependencies.json` and applied to the item after each requirements upload.

**Required DLC** is a grid of the DLC your install ships (`game/dlc/*/*.dlc`), drawn with their own icons; hover names one, click requires it. Chapters and the Subscription never appear, because the game does not ship them as DLC. Steam is only asked when the game path gives nothing.

**Required Workshop items** are chips. Installed mods and the dependencies your descriptor declares are offered first; an item that is not installed shows its title and id after a Steam lookup.

## Previews

The `previews/` folder next to the listing is the item's gallery: images in file-name order plus `videos.txt` holding YouTube ids. While the folder exists, a details upload replaces the item's gallery with it; without it, Steam's gallery is left alone.

Add images from the panel or drop files into the folder. Video tiles lead the gallery, the way Steam shows them, and clicking one opens it on YouTube. Reordering is a pointer drag with the tile lifting and the others sliding aside, and the order is saved to `previews/order.txt`; files not listed follow by name. The card's help covers the formats, the 1 MB limit and the ordering.

## Changenotes

The **Changenote** card offers four sources as a segmented choice, and the one you pick is exactly what uploads:

- **Changelog**: the entry for the mod's current version, shown as rendered BBCode with its file named and an **Edit file** button beside it.
- **Release**: the notes of the mod's newest GitHub release, a pre-release included, read through the `gh` CLI signed in as you and converted from Markdown to BBCode. A tag alone carries no text, which is why the release is read and not the tag; a release without notes says so, and a mod with no GitHub remote or no `gh` says what is missing.
- **Last commit**: the subject of the mod's last git commit, shown as the plain text it is sent as. A mod with no commit yet says so on the card, and the upload simply carries no changenote.
- **Write**: a box for this upload only.

The default is the changelog entry when the version has one, else the release when it has notes, else the last commit. A missing entry says which one is missing and offers to create it. The Publish card and the upload confirmation both name the source, so nothing is prefilled behind your back.

![The Changenote card on the Release source: the latest GitHub release's notes rendered as BBCode](images/workshop-changenote-release.png)

`px.workshop.changelog` says where the changelog lives, resolved against the workshop folder. The default is `changelog`, and it accepts three shapes:

- **A folder**: the file named after the version, so `1.2.md`, `v1.2.bbcode`, `1_2.txt`. No match means no entry, deliberately. Picking "the newest file" would ship the wrong note after a forgotten version bump.
- **A single file with headlines**: the section under the first headline containing the version, in Markdown (`## 1.2.0`) or BBCode (`[h2]1.2.0[/h2]`). The section runs to the next headline at the same level or shallower, so a `### Fixed` subsection stays inside its version.
- **A single file without headlines**: the whole file.

The menu also finds a changelog the mod already keeps (a `changelog` folder, `CHANGELOG.md` or `.txt`, in the listing folder or the mod root) and writes the setting for you, and it can create `changelog/<version>.md` seeded from the last commit. Nothing is written on a plain open. The panel watches the resolved changelog, so editing the entry in the editor updates the card without a reload.

Markdown is converted to Steam BBCode on the way: headings, bold, italic, strikethrough, links, images, bullet and numbered lists, rules and fenced code blocks. Inline backticks are dropped, since Steam's `[code]` is a block.

Translation submits carry no changenote of their own. One upload should read as one entry on the item's Change Notes tab, not one per language.

## Edit the listing in the panel

**Title, Mod version, Game version.** These write straight into `descriptor.mod` (`name`, `version`, `supported_version`) or into `metadata.json` (`name`, `version`, `supported_game_version`). Lowering either version asks first, because a downgrade is usually a typo: subscribers never see one as an update, and the changelog lookup follows the mod version. A wildcard game version like `1.16.*` survives hotfixes.

**Tags** are chips. The add button offers the launcher's own tag list (Alternative History, Balance, Bookmarks, and so on through Warfare) with a search box, plus a Custom tag entry. Every change rewrites the descriptor's `tags` block. The launcher list is a `.mod` descriptor concept, so on Victoria 3 and EU5 the add button goes straight to free text.

**Preview image.** Change copies the file you pick into the mod as `thumbnail.<ext>` and, for CK3, points `picture=` at it. The mark on the thumbnail states what Steam wants: a square image (the Workshop renders it 1:1), 512x512 or larger, PNG or JPG, under 1 MB. Steam rejects anything 1 MB or larger, so an oversized image is announced and the upload keeps the item's current preview instead of failing.

**Description and translations are previews, not text boxes.** The panel renders the BBCode the way the Workshop page will, and the text itself is edited in its file. Every row, the default description and each translation, carries the same three buttons: **Edit file**, which opens `description.bbcode` (a language's own file for a translation) in the editor group beside the panel and creates the listing folder from your drafts when there is none yet; **Reload**, which re-reads the files; and **Fetch from Steam**, whose tooltip shows what Steam currently serves for that language. Each preview also has an edit button in its top left corner. Save the file and the preview follows: the panel watches the listing's text files.

A preview starts at a fixed height, scrolls its own content on both axes so a wide table cannot push the panel sideways, and is resized by a drag strip of the panel's own under the box, for as much of the text as you want to see. The preview draws `[hr]` as the one thin bright line Steam draws and headings in blue with no rule of their own, the way the Workshop page does.

**Translations.** Add a language and you get a title and a description for it, shown to Workshop visitors browsing Steam in that language. The languages your mod already has localization folders for are offered first, marked `in this mod's localization`. An empty row says `empty - will not upload`. Uploading translations is one Steam submit per language, done in the same session as the main submit.

## BBCode is a language

`.bbcode` files are a first-class language in the editor, so the listing edits like source.

- Syntax highlighting for tags and their parameters, headings, bold, italic, underline and strikethrough content, `[code]` and `[noparse]` blocks, and bare links. Bracket matching and auto-closing come with it.
- Tag completion on `[` with snippets that place the closing tag and put the cursor inside, and a plain closer list after `[/`. The set is what Steam actually renders: `h1` to `h3`, `b`, `i`, `u`, `strike`, `spoiler`, `url`, `img`, `list`, `olist`, `*`, `quote`, `code`, `noparse`, `hr`, tables and `previewyoutube`.
- A live preview, exactly like Markdown's. Two buttons in the editor title bar open it to the side (`Ctrl+K V`) or in place (`Ctrl+Shift+V`), the second with the codicon preview glyph. The preview tab has its own eye icon, and its title button (**Paradox: Show BBCode Source**) jumps back to the file. It follows whichever `.bbcode` file you are editing, and it uses the same renderer and styles as the panel.
- **Paradox: Edit BBCode as Markdown** (palette) opens the same file as Markdown, named `<file>.bbcode.md`: what you see is the BBCode converted, a save converts it back and writes the `.bbcode`, and no second file appears. VS Code's own Markdown preview and buttons work on it, and the Markdown face keeps a **Back to BBCode** button. **Convert to Markdown File** in the palette is the one that writes a real second file.
- A **?** button in the title bar opens the Steam BBCode page in the wiki hub, which lists every tag Steam renders. The Workshop panel's description hint links to the same page. [[Steam BBCode]] is that list here, with how the markup works and the Markdown mapping.
- A blue `BB` file icon in the Explorer.

## When something goes wrong

Upload failures and the upload result open as dialogs, so the full Steam advice is readable rather than folded into a toast, and the **Paradox Modding Toolkit** output channel keeps the raw error next to the readable one.

Steam answers a refused upload with a result code, which on its own says nothing useful. The toolkit rewrites the codes an upload can realistically hit into a sentence that says what to do, keyed on the `EResult` name Steam returns, and keeps the code in parentheses for bug reports:

> Paradox Modding Toolkit: Workshop upload failed - a field is over Steam's limit. The description caps at 8000 characters and the title at 128 (SubmitItemUpdate: k_EResultLimitExceeded)

Three codes account for most failures. `k_EResultAccessDenied` means the signed-in account does not own this item, `k_EResultLimitExceeded` is nearly always the description, and `k_EResultFileNotFound` is nearly always the preview image. [[Steam Workshop Error Codes]] has the full table with the numbers, the codes the toolkit does not explain, and the failures Steam reports before an upload is even submitted.

`Steam init failed` means the client is not reachable at all: start Steam and sign into an account that owns the game.

## One rule about `picture=`

The descriptor's `picture=` must be a **bare file name in the mod root**, which is all the launcher accepts anyway. The toolkit refuses anything else when choosing what to upload as the preview: a value with a path separator, a `..`, or an absolute path is dropped rather than joined, because that value decides which file leaves your machine. When it is dropped, the search falls back to `thumbnail.png`, `thumbnail.jpg` and `thumbnail.jpeg` in the mod root.

## Related

- [[Steam Workshop Error Codes]] for every `k_EResult` an upload can come back with, and what to do about each.
- [[Steam BBCode]] for the markup the description, translations and changenotes are written in, and what each Markdown construct becomes.
- [[Getting Started]] for the two mod layouts and where the listing sits in each.
- [[Configuration]] for `px.workshop.dir`, `px.workshop.changelog` and `px.modProjectsDir` in the full settings list.
- [[Multi Mod and Translation]] for the localization work that feeds the suggested translation languages.
- [[Running the Game]] for testing the build before you upload it.
