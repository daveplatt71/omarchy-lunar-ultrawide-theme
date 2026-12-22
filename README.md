# Lunar Ultrawide — Omarchy Theme

A dark space-slate [Omarchy](https://omarchy.org/) theme pairing a crisp `#05070a` / `#8ecae6` palette with the `5120×1440` **Apollo Earthrise** ultrawide wallpaper.

![Lunar Ultrawide preview](preview.png)

## Wallpaper

![Apollo Earthrise (5120×1440)](backgrounds/1-apollo-earthrise.webp)

## Palette Highlights

- **Mode**: Dark
- **Background**: `#05070a` (`dark_background`: `#020305`, `lighter_background`: `#141922`)
- **Foreground**: `#dce3ec` (`bright_foreground`: `#eef6ff`)
- **Accent / Cyan**: `#8ecae6`
- **Highlights**: Green `#8fd1b5`, Yellow `#e5c88a`, Red `#e07a84`, Blue `#6ea0d6`, Magenta `#b39ddb`

## Installation

Install directly from GitHub:

```bash
omarchy theme install https://github.com/daveplatt71/omarchy-lunar-ultrawide-theme
```

Once listed on [themes.omarchy.org](https://themes.omarchy.org), you can also browse and install it via `omarchy theme browse` (menu → Install → Style → Theme).

## Removal

```bash
omarchy theme remove lunar-ultrawide
```

## Optional 3-Layer Cursor Parallax

This theme works standalone on stock Omarchy with the static `1-apollo-earthrise.webp` wallpaper. If you want cursor-driven 3-layer parallax motion (`0.15x` stars, `0.45x` Earthrise, `1.0x` lunar surface):

1. Install the companion background plugin ([`omarchy-parallax-background`](https://github.com/daveplatt71/omarchy-parallax-background)):

   ```bash
   omarchy plugin add https://github.com/daveplatt71/omarchy-parallax-background --enable
   ```

2. Grab the 3-layer WebP assets, optional `post-boot.d` restore hook for `owed.service`, and authoring skill from [`omarchy-parallax`](https://github.com/daveplatt71/omarchy-parallax):

   ```bash
   git clone https://github.com/daveplatt71/omarchy-parallax.git ~/Work/omarchy-parallax
   cd ~/Work/omarchy-parallax
   ./scripts/link.sh
   ```

## Credits & License

- **Theme configuration (`colors.toml`, docs)**: MIT License — see [LICENSE](LICENSE).
- **Wallpaper (`backgrounds/1-apollo-earthrise.webp`)**: Adapted from NASA Goddard Space Flight Center (`GSFC_20171208_Archive_e001386`, Blue Marble 2012), NASA Johnson Space Center (`jsc2004e52775`, Apollo 17 Taurus-Littrow panorama), and NASA SVS Deep Star Maps 2020 ([svs.gsfc.nasa.gov/4851](https://svs.gsfc.nasa.gov/4851); credit: NASA/Goddard Space Flight Center Scientific Visualization Studio; Gaia DR2: ESA/Gaia/DPAC). These visual assets are not covered by the MIT license.
