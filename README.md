<h1 align="center">Carina</h1>

<p align="center"><strong>A dark Omarchy theme lit by the Carina Nebula.</strong></p>

Carina is a theme for [Omarchy](https://omarchy.org) built from the first images of NASA's Nancy Grace Roman Space Telescope. The palette is sampled from the Carina Nebula mosaic: a deep indigo sky, starlight text, the ice blue of the nebula's shell as the accent, and the reds and golds of its dust and stars.

![Carina on an Omarchy desktop](preview.png)

## Install

```bash
omarchy theme install https://github.com/TheFlngDutchman/omarchy-carina-theme
```

Or open the Omarchy menu (`Super + Alt + Space`), choose Install > Style > Theme, and paste the URL.

## Wallpapers

Five wallpapers, all from Roman. Three are detail crops cut from the full billion-pixel Carina mosaic. Click any one for the full-size file, and cycle through them with `omarchy theme bg next`.

<table>
<tr>
<td colspan="2" align="center"><a href="backgrounds/1-carina-nebula.jpg"><img src="thumbnails/1-carina-nebula.jpg" alt="Carina Nebula Complex"></a><br><strong>Carina Nebula</strong><br><sub>the full mosaic · 3072×2048</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="backgrounds/2-galactic-center.jpg"><img src="thumbnails/2-galactic-center.jpg" alt="Galactic Center"></a><br><strong>Galactic Center</strong><br><sub>the heart of the Milky Way · 3072×2048</sub></td>
<td width="50%" align="center"><a href="backgrounds/3-carina-cavity.jpg"><img src="thumbnails/3-carina-cavity.jpg" alt="Carina cavity"></a><br><strong>Cavity</strong><br><sub>the glowing hollow at the nebula's core · 3840×2160</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="backgrounds/4-carina-veil.jpg"><img src="thumbnails/4-carina-veil.jpg" alt="Carina veil"></a><br><strong>Veil</strong><br><sub>blue filaments along the upper shell · 3840×2160</sub></td>
<td width="50%" align="center"><a href="backgrounds/5-carina-embers.jpg"><img src="thumbnails/5-carina-embers.jpg" alt="Carina embers"></a><br><strong>Embers</strong><br><sub>red clouds on the right of the mosaic · 3840×2160</sub></td>
</tr>
</table>

The bare desktop with the default wallpaper:

![Carina desktop without windows](docs/desktop.jpg)

## Palette

![Carina palette](docs/palette.svg)

| Role | Hex | From the image |
| --- | --- | --- |
| Background | `#0d1020` | The sky between the stars |
| Foreground | `#c9d4ec` | Starlight |
| Accent | `#8fbcf0` | The ice-blue shell of the nebula |
| Red | `#e0654a` | Dust filaments around the cavity |
| Orange | `#f0935a` | The glowing clouds on the right of the mosaic |
| Yellow | `#edbe6e` | The bright foreground stars |
| Blue | `#6f9fe8` | The veil |
| Magenta | `#b490e0` | Violet clouds in the lower right |
| Green | `#86c7a4` | Chosen to sit with the rest; the image has almost no green |
| Cyan | `#7fc8d8` | Chosen to sit with the rest |

The full palette is in [`colors.toml`](colors.toml). Omarchy generates every app's colours from that one file, so the theme ships no per-app configs. Text on the background has a contrast ratio above 7:1.

## Credits and licence

Images: NASA, STScI, Caltech/IPAC, from the Roman Space Telescope [first-images release](https://science.nasa.gov/mission/roman-space-telescope/first-images/). Full credit lines and image details are in [CREDITS.md](CREDITS.md). This theme is not affiliated with NASA.

Theme configuration and documentation: [MIT](LICENSE).

Found something hard to read? [Open an issue](https://github.com/TheFlngDutchman/omarchy-carina-theme/issues) with a screenshot.
