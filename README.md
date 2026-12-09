# Rugix Artwork

This repository contains the official Rugix logo as ready-to-use SVG, PDF, and
PNG files, plus favicons. Use these files whenever you refer to Rugix, for
example in articles, talks, documentation, or to show that your product works
with Rugix.

The logo is artwork of Silitics GmbH, with all rights reserved, and Rugix is a
registered trademark of Silitics GmbH in the European Union. The
[Rugix Trademark Policy](https://rugix.org/legal/trademark-policy) describes
how you may use the name and the logo, and [LICENSE.md](LICENSE.md) states the
terms for these files. In short, use the files unmodified and make sure your
own name or brand is more prominent.

## Choosing a File

Each file format has its own directory: [`svg`](svg), [`pdf`](pdf),
[`png`](png), and [`favicon`](favicon). File names follow the pattern
`rugix-<form>-<variant>`, for example, `svg/rugix-logo-on-dark.svg`.

The form determines what the file shows:

| Form         | Content                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `logo`       | The mark with the name next to it. Use it wherever space allows.                                         |
| `mark`       | The mark alone on a square canvas, for avatars and app icons.                                            |
| `mark-small` | A simplified mark with heavier details for sizes below about 32 pixels, such as favicons and compact UI. |

The variant determines the background the file works on:

| Variant    | Use                                                                    |
| ---------- | ---------------------------------------------------------------------- |
| `on-light` | Brand colors with a navy name, for white and light backgrounds.        |
| `on-dark`  | Brand colors with a white name, for dark backgrounds.                  |
| `black`    | Solid black, for single-color print, engraving, and light backgrounds. |
| `white`    | Solid white, for dark backgrounds, the brand blue, and photos.         |

Prefer SVG for websites and design tools and PDF for print and LaTeX. Use PNG
only where vector files are not supported. PNG file names end with the image
height in pixels, from 32 to 1024, and from 16 to 64 for the small mark. All
files have a transparent background and no padding, so leave clear space around
the logo yourself.

## Favicons

The [`favicon`](favicon) directory contains a complete favicon set for websites
about Rugix:

| File                   | Purpose                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `favicon.svg`          | Favicon for current browsers. It switches to the `on-dark` colors in dark mode.    |
| `favicon.ico`          | Fallback for browsers without SVG favicons, with 16, 32, and 48 px images.         |
| `apple-touch-icon.png` | Home screen icon for iOS, 180 × 180 px on a white background.                      |
| `icon-192.png`         | Icon for web app manifests, 192 × 192 px on a white background.                    |
| `icon-512.png`         | Icon for web app manifests and splash screens, 512 × 512 px on a white background. |

Copy the files to the root of the website and reference them in the `<head>` of
every page:

```html
<link rel="icon" href="/favicon.ico" sizes="32x32" />
<link rel="icon" href="/favicon.svg" type="image/svg+xml" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
```

## Questions

For permission requests or questions about using the Rugix name or logo,
contact [contact@silitics.com](mailto:contact@silitics.com).
