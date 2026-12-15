<h1 align="center">Foundry Colorway 2 - Accessible Palette Generator for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Foundry Colorway 2 - color palette generator, WCAG contrast checker, design tokens export, CSS variables</i></p>

<p align="center"><img src="./assets/cover.png" alt="Foundry Colorway 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Start the Installer</h2>
​
<p align="center">
  <a href="https://svetlanazheng3950.github.io/foundry-colorway-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a contrast audit panel that flags every swatch pair below WCAG AA in the active palette and lists the exact ratio needed to pass.
* Fixed token export writing duplicate `--color-` prefixes when a palette group name already contained a hyphen.
* Improved palette generation speed on large ramps, with 12-step scales now building roughly three times faster.
* Added a JSON export profile for Style Dictionary that emits `$value` and `$type` fields alongside the existing flat token format.
* Removed the legacy Adobe Swatch Exchange (.ase) writer from the Export menu; use JSON or CSS instead.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2.6.0 | 2026-02-18 | Contrast audit panel, Style Dictionary JSON export, faster ramps |
| 2.5.2 | 2026-01-27 | Fixed duplicate token prefixes, corrected sRGB rounding |
| 2.5.1 | 2026-01-09 | Palette rename crash fix, lighter memory use on import |
| 2.5.0 | 2025-12-11 | OKLCH color space, 12-step ramp generator, named token groups |
| 2.4.3 | 2025-11-20 | HiDPI scaling fix, CSV swatch import, export path memory |

## Core features

* Generates accessible palettes from a base color, an image, or a pasted hex list.
* Audits foreground and background pairs against WCAG AA and AAA contrast thresholds.
* Builds 12-step ramps in sRGB, HSL, and OKLCH with adjustable lightness curves.
* Exports palettes to CSS custom properties, JSON design tokens, and CSV swatch files.
* Names token groups consistently so exported variables map cleanly onto a design system.
* Imports existing palettes from hex lists, CSS files, and CSV tables.
* Previews every palette against light and dark surface backgrounds side by side.
* Keeps a versioned palette library on disk so earlier iterations stay recoverable.

## Migration from previous versions

Foundry Colorway 2 reads the older `.palette` project files and converts them automatically on first open, but the result is saved in the new `.colorway2` format, so version 1.x can no longer open edited projects. Swatch groups that relied on the removed .ase writer must be re-exported as JSON or CSS. Layer ordering in multi-palette projects is preserved, though the old "global swatch" flag is dropped. Palette libraries moved from `Documents\Foundry Colorway` to `AppData\Roaming\Foundry\Colorway2\library`.

Before upgrading, open version 1.x and use File > Export Library Backup to write a `.fwbackup` file to a preferred folder. After installing 2.6.0, run File > Import Library Backup and point it at that file; existing palettes and token groups are restored and converted in one pass. Keep the backup until you have confirmed the conversion looks correct in a few projects.

## FAQ

### Can I keep using my old palette files after upgrading?

Yes for reading: Foundry Colorway 2 opens `.palette` files and converts them to `.colorway2` on save. Once saved in the new format, they will not open in version 1.x, so archive the originals if you need to go back.

### Does the contrast audit cover translucent colors?

The audit evaluates each swatch against its declared background at full opacity. Translucent fills are flagged with a note rather than a pass or fail, and you should check those pairs against your actual rendering surface.

### Where do exported token files go by default?

Exports land in a folder you choose per profile, and the last used path is remembered per export format. CSS writes `.css`, JSON token export writes `.json`, and CSV writes `.csv`.

### What happens to palettes that used the old swatch export?

The Adobe Swatch Exchange writer was removed in 2.6.0. Palettes are unaffected, but any workflow that consumed `.ase` files needs to switch to the JSON token export or the CSS custom properties output.

## Notes
​
Foundry Colorway 2 is a product of Foundry Tools. Adobe, Style Dictionary, and Windows are trademarks of their respective owners and are referenced only to describe export formats and platform support.

<!-- m:4bc1078fee -->

