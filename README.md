# Uni Soft Depth

A dark-first, frosted-glass theme for [Obsidian](https://obsidian.md), ported
from the **Uni Design System** ("Soft Depth" direction). Content floats on a
pane of frosted glass over a muted, glowing aurora, under soft layered shadows –
in the spirit of a calm, precise macOS utility.

![A note floating on the aurora backdrop](assets/screenshot-editor.png)

![Frosted-glass settings panel](assets/screenshot-settings.png)

## Look

- **Dark-first.** Near-white violet-cast ink (`#ECEAF2`) on a `#17161D` page.
  A light theme flips in automatically with Obsidian's appearance toggle.
- **Aurora backdrop.** A muted violet → blue → mint → sand gradient with two
  soft glow blobs sits behind everything.
- **Frosted glass.** Sidebars, the note card, modals, menus and suggestions are
  white at low alpha over `backdrop-filter: blur(22px) saturate(1.3)`.
- **Floating note card.** The center pane is lifted into a rounded card
  (20px radius) with a three-layer "Soft Depth" shadow.
- **One ink, many alphas.** A single hue carries all text – no separate grays.
- **Typography.** The native macOS SF Pro stack; metadata and counts are light
  weight with tabular figures.

## Install

### Manually

1. Download `theme.css` and `manifest.json`.
2. Create the folder `<your-vault>/.obsidian/themes/Uni Soft Depth/`.
3. Drop both files inside.
4. In Obsidian: **Settings → Appearance → Themes → Uni Soft Depth**.

The theme is dark-first; set **Appearance → Base color scheme → Dark** for the
intended look (light is a supported opt-in).

## Credits

Design tokens (palette, glass tiers, shadow stacks, type scale) are derived from
the Uni Design System.

## License

[MITNC-1.0](LICENSE)
