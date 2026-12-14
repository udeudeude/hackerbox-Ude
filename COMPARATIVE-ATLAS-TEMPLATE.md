# Comparative Atlas: approved reference and activity coverage

**Visual reference:** `HackerBox_0066_Comparative_Atlas_v5.pdf` (14 December 2026). Treat this as the approved *design reference*, not an authoritative inventory of experiments. When available, compare the rendered reference visually, not merely its extracted text. Never use a reference PDF as the source of truth for activity count.

## Visual grammar
- Portrait US Letter, grayscale print-first.
- Page 1: substantial four-column table **Activity | Result / context | Soldering | Time** with solid dark header bar, alternating light row fills, sufficiently descriptive outcomes and prerequisites.
- Under the table: two aligned columns of short bulleted sections, paired across the same horizontal bands with thin separators. Include hardware, non-build goodies, recommended starting order, and sources / uncertainties.
- Activity pages: two equal half-page-width columns. Every activity, including the final odd-numbered one, retains half-width format; leave the neighboring column for genuinely useful adjacent material, not stretched activity prose.
- Within each activity: outcome, time, soldering, included parts, additional parts, software/Mac, DO, CHECK, IF IT FAILS, EXPLORE, sources. Use concise lists and meaningful rules, not paragraph walls.
- Definitions of unfamiliar product names, terminology and abbreviations go in a compact footnote group directly beneath the corresponding activity. Do not interrupt main instructions with explanations.
- Never use semicolons to compress inventories that deserve bullets. No full-page-width prose lines. Tables may span the width.
- Render and visually inspect every page for alignment, density, clipping, print contrast, hierarchy and useful whitespace. Correct defects and repeat before delivery.

## Inventory and activity completeness gate
**Never derive the activity list from a previous guide or a prior kit summary.** Independently inventory the official product listing and **every step** of the official Instructables guide. Enumerate all physical builds and all independently meaningful experiments, including software activities sharing the same board. Compare this candidate inventory against the product listing, guide steps, and any additional pertinent sources. Separate physical builds, experiments, optional extensions, and goodies. Do not silently merge two experiments merely because they use the same hardware. Conversely, do not inflate counts by treating every substep as an experiment. Record inclusion decisions and evidence.

For 0066, the six-activity audit fixture is:
1. FM receiver
2. Heltec LoRa32 board + OLED programming
3. Wi-Fi experiments
4. Bluetooth experiments
5. LoRa digital radio packets
6. 915 MHz ground-plane antenna

**Regression check:** a future 0066 guide with five activities fails unless new authoritative evidence justifies explicitly consolidating or removing one. In particular, Wi-Fi and Bluetooth are distinct activities even though both use the Heltec board.

## Preflight before PDF generation
1. Create an activity manifest with unique IDs, title, category, source step(s), prerequisites, and shared parts.
2. Compare activity count and names with the independent source inventory. Resolve discrepancies *before* layout.
3. Build the overview table from the manifest, then build the activity pages from the **same manifest** so counts cannot drift.
4. Check each activity for required vs optional supplies, software links, Mac support, soldering type/amount/difficulty, time, procedure, success, failure, extensions, and definitions.
5. Check that all manifest activities appear exactly once in the overview and once in the detailed sections. Assert equality of sets, not just counts.
6. Verify links, inspect PDF renderings, and deliver the guide in the first numbered-kit response.

The reference is a layout template, not a factual ceiling: new kits may require more activities and more pages.

## Regression correction: table richness and graphic hierarchy (2026-12-14)
A later 0066 guide was less successful than the user-approved v5 reference. **Do not replace rich, informative result/context cells with terse slogans** such as 'Standalone broadcast audio' or 'Program ESP32 display'. In the first-page table, explain each activity's tangible outcome, principal hardware, important prerequisite or constraint, soldering method/extent, and realistic estimated time. Prefer two or three compact lines per row where they add useful information. Keep the high-contrast dark heading bar and readable alternating row shading; preserve generous horizontal table proportions and avoid massive vertical padding. Below, use aligned, bulleted two-column groups rather than semicolon paragraphs. Footnotes defining terminology belong beneath each activity. Six activities for 0066, including Wi-Fi and Bluetooth separately. Treat the v5 PDF as the visual benchmark and the official guide as the inventory benchmark.
