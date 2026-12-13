# Matrix

A dark theme for [Omarchy](https://omarchy.org) with four still wallpapers and one continuous video background. Each still has its own five-second intro.

![Foot shows the Matrix palette and available backgrounds over Last Call](screenshots/desktop.webp)

## Install

```bash
omarchy theme install https://github.com/bjarneo/omarchy-matrix-theme
```

Omarchy starts with **Wake Up** on the first install. To switch back, open the theme menu or run `omarchy theme set <name>`.

A theme installed from a remote cannot ship `hyprland.lua`. Omarchy then generates the window borders from `colors.toml`. To get the Malachite border gradient, link the repository into your themes instead:

```bash
git clone https://github.com/bjarneo/omarchy-matrix-theme ~/Code/omarchy-matrix-theme
ln -s ~/Code/omarchy-matrix-theme ~/.config/omarchy/themes/matrix
omarchy theme set matrix
```

## Wallpapers

To pick a background, press `Super + Ctrl + Space`. To go to the next one, run `omarchy theme bg next`.

| Wake Up | White Rabbit |
| --- | --- |
| [![A figure at a doorway between two walls of code](screenshots/wake-up.webp)](backgrounds/1-wake-up.webp) | [![A white rabbit leaves a trail of green code](screenshots/white-rabbit.webp)](backgrounds/2-white-rabbit.webp) |
| **Last Call** | **Code Horizon** |
| [![A payphone in a rain-soaked alley](screenshots/last-call.webp)](backgrounds/3-last-call.webp) | [![Digital rain above a green horizon](screenshots/code-horizon.webp)](backgrounds/4-code-horizon.webp) |

The first three wallpapers measure 3840 × 2400 pixels. The [full Code Horizon panorama](backgrounds/4-code-horizon.webp) measures 12960 × 2160 pixels.

### Intros

Omarchy plays the matching intro when you select a still wallpaper, apply the theme, or log in.

![Three frames from each intro, in order from Wake Up to Code Horizon](screenshots/intros.webp)

| Video | Scene |
| --- | --- |
| [Wake Up](backgrounds/intros/1-wake-up.mp4) | The cursor after `Wake up, Neo...` grows into a doorway as the digital rain parts. |
| [White Rabbit](backgrounds/intros/2-white-rabbit.mp4) | A rabbit takes shape from a stream of pixels. The Omarchy wordmark appears briefly in its trail. |
| [Last Call](backgrounds/intros/3-last-call.mp4) | The code turns into rain. A fluorescent tube flickers above the payphone as the alley comes into focus. |
| [Code Horizon](backgrounds/intros/4-code-horizon.mp4) | A line of light spreads across the floor. The rain forms the Omarchy wordmark above its reflection. |

<details>
<summary>Watch the Wake Up intro</summary>

[![Wake Up intro](screenshots/intro-wake-up.webp)](backgrounds/intros/1-wake-up.mp4)

</details>

To turn off the intros, run:

```bash
omarchy theme bg intro disable
```

### Digital Rain

[![Six layers of digital rain above a reflective floor](screenshots/digital-rain.webp)](backgrounds/5-digital-rain.mp4)

Select **Digital Rain** for continuous motion. Six layers of code fall at different speeds in a seamless 18-second loop. The video starts without an intro.

## Palette

![Fastfetch and Neovim show the Matrix palette over Code Horizon](screenshots/terminals.webp)

Every color in `colors.toml` is one of 4 core colors or a variant of one. The core colors are the palette that fan sites give for the digital rain. They are not official values from the film.

| Core color | Color | Use |
| --- | --- | --- |
| Vampire Black | `#0D0208` | Background |
| Dark Green | `#003B00` | Selection |
| Islamic Green | `#008F11` | Dim text |
| Malachite | `#00FF41` | Text, accent |

A variant keeps the OKLCH hue of its core color and changes only the lightness and the chroma. The 3 greens share one hue, so the code roles differ by lightness, saturation, and weight:

| Code role | Color | Variant of | Look |
| --- | --- | --- | --- |
| Keywords | `#EDFEEC` | Malachite | Bold, white-hot like the leading glyph of a stream |
| Variables | `#00FF41` | Malachite | Malachite |
| Strings, added lines | `#B8FFB7` | Malachite | Pale green |
| Parameters | `#83FC88` | Malachite | Light green |
| Numbers | `#0DE13B` | Malachite | Deeper Malachite |
| Functions | `#29C22F` | Islamic Green | Bold, deep green |
| Types | `#86DD82` | Islamic Green | Bold sage |
| Properties | `#AFE1AA` | Dark Green | Light sage |
| Comments | `#247D25` | Islamic Green | Dim green |
| Errors, deleted lines | `#F6FFF6` | Malachite | White-hot |

Errors are the brightest color on the screen, so they stand out by lightness instead of by hue. Comments reach 3.9:1 contrast on the background. All other code colors reach 8.6:1 or more.

## Files

| File | What it does |
| --- | --- |
| `colors.toml` | The palette. Omarchy generates the terminal, Neovim, VS Code, and shell colors from it. |
| `hyprland.lua` | A Malachite to Islamic Green border gradient on the active window. |
| `btop.theme` | Graphs that fall from Dark Green to a white-hot Malachite. Heat burns white-hot. |
| `icons.theme` | The Yaru-olive icons. |
| `unlock.png` | The Omarchy logo in Malachite for the boot screen. |
| `backgrounds/` | The four WebP wallpapers and the Digital Rain video. |
| `backgrounds/intros/` | One MP4 intro for each WebP wallpaper. |

To use the theme for the boot screen, run this command. It asks for your password:

```bash
omarchy plymouth set by theme matrix
```

## Credits

- The intros, Code Horizon, and Digital Rain use mirrored half-width katakana from Noto Sans CJK JP under the SIL Open Font License.
- The logo comes from Omarchy.
