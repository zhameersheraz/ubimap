---
name: UbiMap
description: Seed label design system for UbiMap, the NASA-data ube rotation planner for Zamboanga del Sur.
colors:
  violet: "#5B2A86"
  violet-deep: "#3F1B61"
  leaf: "#3E7C3A"
  leaf-deep: "#2F6B2E"
  amber: "#C9861A"
  amber-ink: "#8A5A10"
  clay: "#B5482E"
  blue: "#3E7FA8"
  ground: "#F5F5F2"
  surface: "#FFFDF8"
  surface-2: "#FBF8F0"
  ink: "#18141C"
  band: "#5B2A86"
  band-deep: "#3F1B61"
  band-ink: "#F4F0E6"
  night-ground: "#141019"
  night-surface: "#1E1826"
  night-violet: "#8A55C8"
  night-leaf: "#6FA35A"
  night-ink: "#F4F0E6"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, Impact, sans-serif"
    fontSize: "clamp(64px, 8.6vw, 124px)"
    fontWeight: 800
    lineHeight: 0.84
    letterSpacing: "-0.005em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, Impact, sans-serif"
    fontSize: "38px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "0.01em"
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, Impact, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "0.02em"
  body:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "16.5px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Chivo Mono, ui-monospace, SF Mono, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: "0.13em"
rounded:
  base: "4px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "20px"
  lg: "30px"
  xl: "40px"
components:
  button-primary:
    backgroundColor: "{colors.violet}"
    textColor: "{colors.band-ink}"
    typography: "{typography.title}"
    rounded: "{rounded.base}"
    padding: "15px 24px 14px"
  button-ghost:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    rounded: "{rounded.base}"
    padding: "15px 24px 14px"
  chip-on:
    backgroundColor: "{colors.violet}"
    textColor: "{colors.band-ink}"
    rounded: "{rounded.base}"
    padding: "7px 12px 6px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.base}"
    padding: "28px 30px"
  topbar:
    backgroundColor: "{colors.band}"
    textColor: "{colors.band-ink}"
    padding: "10px 40px"
---

## Overview

UbiMap reads like the label on a jar of ube halaya crossed with a seed packet: a deep ube violet header band over chalk white stock, leaf green grade stamps, fat condensed uppercase numerals, and a thin ruled line like the back of a label form. The world comes from the product the farmer sells (ube by the kilo and the jar) and from the printed produce label, not from a generic dashboard. It replaced the earlier "orbital plate" dark glass console.

The interface is an Operate surface first: navigation, controls and data tables stay standard and readable. The label world enters through type, palette, density and two signature moves: the stamped status and grade marks, and the NASA plate presented as a printed label with a round green seal.

## Colors

- **Chalk ground `#F5F5F2`, surface `#FFFDF8`, ink `#18141C`.** The page is chalk stock with near-black ink. Never cream, never glass, never blur.
- **Ube violet `#5B2A86`, deep `#3F1B61`.** The header band, primary buttons, active chips, section kickers, focus rings and the highlighted word in the headline. One accent at a time.
- **Leaf green `#3E7C3A`, deep `#2F6B2E`.** Positive data: the readiness band, recommended badges, good bars, the status stamp and the plate seal.
- **Amber `#C9861A` (text `#8A5A10`) and clay `#B5482E`.** Caution and risk: possible badges, mid bars, concerns, bare fields, risk markers. Amber is used as a bar and marker colour, never for body text; use amber-ink for text.
- **Sea blue `#3E7FA8`.** Only the wet season mark on the calendar.
- **Night print (dark theme).** Ground `#141019`, surface `#1E1826`, ink `#F4F0E6`, band `#4A2173`, violet `#8A55C8`, leaf `#6FA35A`, amber `#E0A63C`, clay `#E07A5F`. It is the same label read under a lamp, not a second style.
- **Map data colours.** The suitability ramp runs clay to amber to yellow to leaf green; the legend is the only place the full ramp appears.

## Typography

- **Barlow Condensed 600/700/800** for display, headings, numerals, buttons, chips and badges. Headlines are uppercase with tight leading (0.84 on the hero, 1.0 on card titles). Numbers are tabular.
- **Barlow 400/500/600/700** for body copy, form labels and long text. Body is 16.5px, supporting copy 14.5px, never below 12px.
- **Chivo Mono 500/600** for micro labels, dataset tags, coordinates, table headers and data values. Uppercase, tracked 0.1em to 0.15em.
- Fonts are self-hosted from `src/fonts/` through `@font-face` in `src/styles.css`. No Google Fonts request at runtime, so the app still works offline after first load.
- Never set body copy in uppercase. Uppercase is reserved for short labels and headings.

## Layout

- Content column: `min(1312px, 100% - 128px)` for cards, map and nav rows, centred. At 1120px and below the gutter drops to 16px per side.
- The top band is sticky and 68px tall (4px deep violet rule under it). Brand left, step pills centre, language chips and theme toggle right.
- The hero is a two column grid: copy 1.04fr, plate 0.96fr, 56px gap, over a faint ruled-line background (46px rhythm).
- Cards are stacked with 20px gaps, 2px ink border, 4px radius, 28px 30px padding. The Farm profile card is a two column grid (1.1fr 0.9fr).
- The rotation cards are full width in a single column; the expanded card lays evidence on the left and benefits, gaps and risks on the right (1.15fr 0.85fr).
- Breakpoints: 1120px (single column hero, stacked grids, six month calendar) and 560px (four month calendar, single column stats).

## Elevation & Depth

- Flat print: no glass, no blur, no glow, no gradient on surfaces. Depth comes from ink rules, border weight and colour fields.
- The only shadow is the tiny 2px offset under the green plate seal in the light theme. The seal and the rotated status stamp are the two physical-print gestures.
- The map note uses an amber tint field, not a side bar. The rotation cards use a 6px coloured top rule to carry state.

## Shapes

- Radius is 4px everywhere: cards, buttons, chips, inputs, map frame, plate. Badges and marks use 3px; the status stamp uses 2px. Circles are reserved for the logo roundel, the gauge and the plate seal.
- Borders are 2px solid ink on cards, plate, map frame and inputs; 1.5px on chips; 3px on the Farm Card and 6px on rotation card tops.

## Components

- **Top band.** Violet bar, chalk roundel with the ube logo (doubles as home button), wordmark with the short tagline, three step pills, language chips (Bis, Fil, EN), theme toggle. The active step is a chalk pill with violet text. The hackathon line lives in the footer only. On phones the brand, chips and toggle share one row and the three steps split the next row evenly, so no label is cut off.
- **Status stamp.** Leaf green 2px outline, rotated -1.2 degrees, uppercase condensed with a green dot. It sits between the hero sub copy and the action buttons, never as a kicker above the headline.
- **Buttons.** Condensed uppercase, 20px, 15px 24px padding, 4px radius. Primary is violet with chalk text; ghost is transparent with 2px ink border. A locked action uses `aria-disabled` at 42% opacity and stays clickable: clicking it shakes the button and shows an amber callout beside it saying what is missing (pick a field first).
- **Chips.** Condensed uppercase 15px, 1.5px rule border, 3px radius. Active is violet with chalk text. Used for crops, language and map layers.
- **Cards.** Paper surface, 2px ink border, 4px radius, 28px 30px padding. Card titles are uppercase condensed 800, 28 to 38px.
- **Readiness card.** 128px gauge (leaf stroke, 9px), 42px condensed score, leaf band pill, confidence line, then a two column reasons and concerns list with 3px violet left rules and mono dataset tags.
- **Rotation cards.** 6px state top rule (leaf recommended, amber possible, rule current, clay weak), title, sequence in mono, big score and badge right, why paragraph, eight labelled bars with numbers, then evidence / benefits / gaps / risks.
- **Planting calendar.** Twelve month columns with a violet rainfall bar, amber max temperature bar, values, and P / H / B / ~ marks in 18px squares.
- **Farm Card.** 3px ink frame, header with title and 58px score, six field grid, reasons list, italic disclaimer, mono footer.
- **Map.** 2px ink frame, 460px tall, paper legend card top-left with the suitability ramp, chips below, note below with amber tint.

## Do's and Don'ts

- Do keep every number, source, dataset tag, language string and NASA or team credit exactly as it is.
- Do keep the three languages in step: any new string needs English, Bisaya and Filipino entries.
- Do use the label stamp and the plate seal as the only rotated or stamped elements on a screen.
- Do keep amber for bars and markers; use amber-ink for any amber text.
- Don't add glass, blur, glow, gradients on cards, or a second accent.
- Don't set functional text below 12px, or uppercase sentences.
- Don't put a tracked kicker directly above a headline; the status stamp lives next to the actions.
- Don't use an em dash in copy, comments or commits.
- Don't invent a value, a sensor reading or a claim the data does not support.
- The Impeccable DESIGN.md drift advisories (design-system-color, design-system-font-size, design-system-radius) are off in `.impeccable/config.json` because the production bundle includes MapLibre's third-party stylesheet and a print stylesheet; the anti-pattern detector stays on.
