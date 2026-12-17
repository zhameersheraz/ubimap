# UbiMap

Satellite-guided ube rotation planning for smallholder farmers in Zamboanga del Sur, Philippines. Built for the NASA Space Apps Challenge 2026 (challenge "Field Shift: Adapting Farms with NASA Data"), now the owner's personal project.

## Platform

web. Phone first: the app is used in a field, on a phone, often with one hand and sometimes with no signal after first load.

## Audience

- Smallholder upland farmers around Pagadian City who speak Bisaya or Filipino at home and are locked into low value rotations such as corn after corn or cassava monoculture.
- Municipal agriculturists and DA extension workers who need to see the dataset and the rule behind every number so they can argue with it.
- International judges and visitors who read English first and want to check the provenance of every claim.

## Jobs

1. Pin a field on the map or with GPS, or load the Pagadian demo field.
2. Describe the farm: current crop, field size, irrigation, and four priorities (more income, save water, healthier soil, less work).
3. Read a ube readiness score with its reasons, its concerns and its confidence, then compare at least three rotations against the existing one, each with why, evidence, benefits, information gaps and risks needing local review.
4. Plan the season on a twelve month calendar built from the local rainfall record.
5. Check the sources, the model validation and the satellite versus ground limitation.

## Product truth

- Every number is real and traceable. Never invent, estimate or round a figure into a claim. A missing value is shown as missing.
- The model is a screening tool for a conversation with a farmer, not a yield predictor. Validation is reported including the part that did not work.
- No node has been deployed, so the ground side of the satellite versus ground panel stays honestly empty.
- UbiMap is an independent student project. NASA and the NASA Space Agency Partners do not endorse it. The team credits stay: Zhameer Sheraz Tampugao, Mark John Riel Alforque, Cathy Untolan, Jerenze Levi Omandam.
- Three languages ship in the same order: English (default), Bisaya, Filipino. If a word is not certain in Bisaya, use the English word rather than inventing one.
- Light and dark themes both work and the choice is remembered in localStorage under `ubimap-theme`. The chalk label (light) is the default.
- No em dashes in any copy or file. Use a hyphen, a colon or a full stop.

## Brand commitments

- The visual direction is the **seed label**: a deep ube violet header band, chalk white stock, leaf green grade stamps, condensed uppercase numerals, and a thin ruled line like the back of a label form. It replaced the earlier "orbital plate" dark glass console in December 2026 after the owner compared three full design mockups.
- One accent at a time. Ube violet carries actions and identity, leaf green carries positive data and readiness, amber and clay carry caution and risk.
- The NASA MODIS Terra plate of the Zamboanga peninsula stays the hero image, with its date, resolution, centre and source printed under it.
- UbeMap supports farmer judgement; it does not replace the farmer or the local agriculturist.

## Terminology

- ube: purple yam, *Dioscorea alata*.
- Farm Card: the printable summary card at the end of the result.
- readiness: the 0 to 100 ube suitability score.
- rotation: a planting sequence such as ube, sweet potato, then a legume.
- grid cell: a 0.02 degree NASA POWER cell, about 2.2 km across. The pilot grid has 300 cells.

## Out of scope

- Submitting anything to NASA or contacting anyone on the owner's behalf.
- Rebuilding the demo video (removed on purpose; old links redirect to the deck).
- Editing `scripts/audit_claims.py`, the 55 check copy gate.
