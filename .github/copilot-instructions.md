# MobiFlight documentation copilot instructions

This is a documentation website for MobiFlight, written in [Hugo](https://gohugo.io/) with the [Hextra theme](https://imfing.github.io/hextra/docs/getting-started/).

## General conventions

- File and directory names must be in lowercase, use dashes (`-`) instead of spaces, and use lowercase file extensions.
- All Markdown files must pass markdownlint.
- Unordered lists use hyphens (`-`).
- Unordered list items that are complete sentences end with a period.
- Use GitHub alerts instead of Hextra `{{< callout >}}` shortcodes.
- Reference board and device images using `{{% card %}}` shortcodes.
- Reference UI elements that users should click or interact with in **bold**.
- Write UI labels exactly as in the UI, with the same capital letters, e.g. **X-Plane (all versions)**, not **X-Plane (All versions)**.
- Links to other documentation pages should be absolute, not relative.
- Links with an anchor (`#heading-id`) must match a heading on the target page. If you change a heading, change the links to its anchor too.
- Headings are in sentence case.
- Table headers are in sentence case.
- Page descriptions are in sentence case and end in a period.
- Page titles are in sentence case and do not end in a period.
- Spelling and grammar must be correct.
- Text copied from another page (for example, the configuring-output page of a different device) must be updated for the new page: device type, part names, UI labels, settings, pin names and the page description.
- Numbers must agree with the tables on the same page and with sibling pages: pins, voltages and value ranges.
- Voltages that aren't whole numbers use a decimal point, e.g. `3.3V` instead of `3V3`.
- All leaf pages should be in their own folder as a page bundle.
- Device and board intro pages should always have an opening descriptive paragraph before a card with an image of the device or board.
- Ohms use the `Ω` symbol.
- Microfarads use the `µF` symbol (not `uF`).
- Frequencies use the SI symbols `kHz` and `MHz` (not `KHz` or `Mhz`).
- Chip part numbers and product model numbers use the manufacturer's spelling and spacing, e.g. `MAX7219` (not `MAX 7219`), `ATmega4809`, `IRF520`, `MPD218`.
- "Arduino Pro Micro" and "SparkFun Pro Micro" should always be called "Pro Micro".
- "Arduino Mega 2560 Pro Mini" should always be called "Mega 2560 Pro Mini".
- "WINWING" should be written as "WinCtrl".
- `K:` in RPN code is a key event, not a variable: call it a "key event", not a "Kvar".
- All files under the `boards/` and `devices/` folders must have an `ogimage` specified in the front matter.

## Screenshots

- Use `.png` format for all screenshots.
- Set width to 800px.
- Store in a `screenshots` folder in the page bundle, or in the `static/screenshots` folder if the screenshot is used across multiple pages.
- Reference using the `{{< screenshot >}}` shortcode with a `title` attribute that ends in a period.
- Do not use Markdown image syntax for screenshots.

## Board and device images

- Use `.png` format for all board and device images.
- Set dimensions to 800×600px.
- Store in the `assets/card-images` folder.
- Reference using the `{{% card %}}` shortcode.
- Do not use Markdown image syntax for board and device images.

## SVG files

- All SVG files must be minified using [svgomg](https://svgomg.net/) with the default options plus `Prefer viewBox to width/height` enabled.

## Pinout diagrams

- Use `.svg` format.
- Store in the page bundle for the associated board and name the file `pinout.svg`.
- Reference using the `{{< pinout >}}` shortcode.
- Do not use Markdown image syntax for pinout diagrams.

## Schematics

- Use `.svg` format.
- Prefer net labels over global labels.
- Store in the page bundle for the associated board.
- Reference using the `{{< schematic >}}` shortcode.
- Do not use Markdown image syntax for schematics.
