# Design

Single-page student portfolio. Experience mode: the studio portrait fills the first viewport.

## Photography

- Identity: `Images/ai.jfif` (studio tuxedo). Used as nav logo, full-page hero, and 1:1 About print.
- Do not ship `Images/selfie.jfif`, `Images/zenrick-portrait.jpg`, or `Images/mirror pic.jfif`.

## Surfaces

| Surface | File | Mode |
|---|---|---|
| Home (one page) | `index.html` | Experience |

## Color

Studio tuxedo: paper white, ink black, champagne gold. Hero and education sit on tuxedo black.

- Paper: `oklch(0.985 0.006 95)`
- Ink: `oklch(0.16 0.02 80)`
- Charcoal accent (`--violet`): `oklch(0.26 0.03 80)`
- Tuxedo deep: `oklch(0.14 0.02 80)`
- Slate: `oklch(0.4 0.04 250)`
- Gold: `oklch(0.68 0.11 88)`

## Type

- Display / UI: Archivo (condensed stamps, extra-expanded H1)
- Body: Source Serif 4

## Photography

- Identity: `Images/ai.jfif` (studio tuxedo). Used as nav logo, full-page hero, and 1:1 About print.
- Do not ship `Images/selfie.jfif`, `Images/zenrick-portrait.jpg`, or `Images/mirror pic.jfif`.

## Components

- Hero is a full-viewport studio portrait with a copy panel over the right side.
- About portrait is a square (1:1) print, not a tall crop.
- Nav logo is a 36px square crop of the same studio photo.
- Status dots: Completed / In Progress / Learning Project.
- Skill stages: Learning / Practicing / Improving.
- Corners stay tight (`4px`) like printed ID stock, not app cards.
