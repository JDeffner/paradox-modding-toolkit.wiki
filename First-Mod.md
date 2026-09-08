# Your first CK3 mod

Create a small decision and find it in the game. This walkthrough uses the toolkit's CK3 decision scaffold, whose source is in `packages/server/src/games/ck3/scaffolds.ts`. It does not require writing a new script from scratch.

## Before you start

Install VS Code 1.91 or newer and Paradox Modding Toolkit. You need an installed copy of Crusader Kings III and its launcher. Complete [[Getting Started]], including Setup. This tutorial is for CK3; [[Supported Games]] explains the Victoria 3 and EU5 differences.

## 1. Create and open the mod

Run **Paradox: New Mod**. Name it `My First Decision`, choose the game mod folder, then choose **Open in New Window**. In the new window, check that the Project panel says Crusader Kings III and lists your mod. If it names another game, select CK3 before continuing.

The folder contains `descriptor.mod`. Keep this folder open in VS Code. Run **Paradox: Run Setup & Health Check** and resolve any missing game-path report.

## 2. Generate the decision

Run **Paradox: New Content**, choose **Decision**, use `first_mod` as the prefix and `first_mod_decision` as the identifier. With English as the localization language, the generated files are:

- `common/decisions/first_mod_decisions.txt`
- `localization/english/first_mod_decisions_l_english.yml`

Open the script file. The generated decision has a picture, a cost of 50 gold, an effect with a custom tooltip, and localization keys. The template leaves the effect otherwise empty. This first exercise tests the creation and text workflow, so keep that script unchanged.

For CK3 1.19, `picture` must be a block. If your installed toolkit generates the older single-line form, replace that line with:

```text
picture = {
    reference = "gfx/interface/illustrations/decisions/decision_misc.dds"
}
```

This format comes from the game's `common/decisions/_decisions.info`. The files in this tutorial were checked with ck3-tiger against CK3 1.19.0.6. The in-game check below is still required.

## 3. Give it readable text

Open the generated localization file. Change only the quoted values, keeping the keys, header and encoding intact:

```yaml
l_english:
 first_mod_decision:0 "My first decision"
 first_mod_decision_desc:0 "This decision comes from my first mod."
 first_mod_decision_tooltip:0 "The mod loaded and its text resolved."
 first_mod_decision_confirm:0 "Try it"
```

Save both files. The scaffold writes the required UTF-8 BOM. If you recreate a file by copying text from this page, use VS Code's encoding control to save it as **UTF-8 with BOM**. Do not put these new keys in `localization/replace/`.

## 4. Check before launching

Click **Tiger** in the status bar to validate this mod. Setup can download ck3-tiger if it is missing. Open the Problems view and fix errors reported for your two files. Check that hovering the localization key in the script shows your text. A clean validation result checks the files; you still need to check the result in the game.

## 5. Enable it and test it

Open the CK3 launcher, add **My First Decision** to the playset you will launch, and enable it. Launch that playset and start a game as a landed ruler. Open Decisions and find **My first decision**. Read its description and tooltip. The template requires 50 gold to take the decision; its only scripted effect is the tooltip, so this exercise does not add a gameplay reward.

Success means the decision appears with your text, rather than raw keys such as `first_mod_decision_desc`. To see a later text edit, save it and restart the game with the same playset.

## If it does not work

- **Not in the launcher:** check the folder and launcher link in [[Getting Started]].
- **Not in Decisions:** confirm the mod is enabled in the launched playset, check the file path, then run Tiger again.
- **Raw text keys:** check `px.locLanguage`, the game's selected language, the `l_english:` header and the `_l_english.yml` filename. English files need the game set to English for this walkthrough.
- **No hover or completion:** check the workspace, language mode and data source in [[Troubleshooting]].

Next, use [[Editor Features]] to explore effects and vanilla examples, or [[Content Creators]] to create a trait with a preview. Check changes in the game before publishing them with [[Steam Workshop]].
