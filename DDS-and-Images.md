# DDS and Images

Paradox interfaces use **DDS** textures. That causes two everyday problems for modders: normal image editors and VS Code cannot preview a `.dds`, so you are editing blind, and if you get a texture's size or format wrong the game usually just shows nothing, with zero error output. This page covers the tooling that fixes both.

The toolkit ships a pure-TypeScript DDS decoder (DXT1/3/5, BC7, and uncompressed A8R8G8B8), so none of this needs external codecs.

## Preview a texture inline (hover)

Hover any `.dds` path in your script and the texture renders right there in the hover card, with its dimensions and encoding named. Path resolution is **mod-first**: if your mod overrides a vanilla texture, you see your version, matching what the game will actually load. This is the fastest way to confirm an `icon = ...` or `texture = "gfx/..."` points where you think it does.

## Open a texture in a full preview

Click any `.dds` file in the Explorer to open a zoomable preview panel. No more "unsupported text encoding" dead end when you open a texture.

![The DDS viewer: alpha checkerboard, format and size info, and the Copy path / Reveal / Save PNG bar](images/dds-viewer.png)

- Mouse-wheel zooms at the cursor (5% to 3200%), drag pans, and there are fit and recenter buttons.
- A **pixelated toggle** switches to nearest-neighbour scaling for inspecting single pixels; off matches how the game samples the texture.
- The **alpha checkerboard** makes transparency visible, and the corner readout names the dimensions, format and file size.
- **Copy path** copies the path from the `gfx/` root, exactly as script references it. **Reveal** shows the file in the system file explorer. **Save PNG** decodes the texture and saves it as a `.png` for editing. Clicking the file name copies it.

## Convert an image to DDS

Right-click a `.png`, `.jpg` or `.webp` in the Explorer and choose **Convert Image to DDS** (also on the command palette as **Paradox: Convert Image to DDS**, and in the Project view's Images group). A format picker appears:

- **Auto (recommended)**: BC3 (DXT5) when the image has transparency, BC1 (DXT1) otherwise,
- **BC1 / DXT1**: compressed, no alpha, smallest files (photos, illustrations),
- **BC3 / DXT5**: compressed, with smooth alpha,
- **uncompressed A8R8G8B8**: exact pixels, the right call for crisp small icons.

The result is written next to the source as `<name>.dds`.

**About mipmaps:** the converter writes none, which matches most vanilla interface textures. The vanilla exceptions that *do* ship a mipmap chain are trait icons, lifestyle perks, coat-of-arms emblems and patterns, and clothing textures. A missing chain still renders fine in the UI; for 3D-mapped textures (clothing) it costs some shimmer at distance.

## Know the sizes and formats vanilla uses

Run **Paradox: Show Image Guidelines (sizes & formats)** for a reference of the dimensions and formats the game actually uses, measured from the vanilla CK3 1.19 files (most common size and format per folder), with the rows the measurement did not cover filled in from the community "Graphical DDS FAQ" (thanks to Sparc). Match them and your art drops into the UI without scaling artifacts.

A few concrete examples from that reference:

- **Trait icons** (`gfx/interface/icons/traits`): 120×120, uncompressed.
- **Faith icons** (`icons/faith`): 100×100, uncompressed.
- **Building icons** (`icons/building_types`): 150×130, uncompressed.
- **Culture tradition cards** (`icons/culture_tradition`): 545×285, uncompressed.
- **Event theme icons** (`icons/event_types`): 148×148, uncompressed.
- **Event scene backgrounds** (`illustrations/event_scenes`): 1592×848, DXT1.
- **Decision illustrations** (`illustrations/decisions`): 1100×440 (2200×880 for hi-res), DXT1.
- **Loading screens** (`illustrations/loading_screens`): 3840×2160, DXT1.
- **Coat-of-arms colored emblems** (`coat_of_arms/colored_emblems`): 256×256, DXT5, authored as recolor masks.

The rule of thumb straight from the vanilla data: **small icons are uncompressed, big illustrations are BC1, anything with alpha gradients is BC3.**

The measured numbers are CK3's. The decoder, the viewer, the hover previews and the converter work the same in a Victoria 3 or EU5 workspace; only the size table is CK3-specific.

## Why the exact path matters

The game finds textures by **exact path**. Your mod mirrors, say, `gfx/interface/icons/traits/my_trait.dds`, and the trait's `icon` key (or the default `<trait_name>.dds` lookup) must match it precisely. A typo means an empty icon and no error in any log. Non-power-of-two sizes are fine for interface textures (vanilla is full of them). GUI files reference textures with forward slashes, for example `texture = "gfx/interface/icons/my_icon.dds"`.
