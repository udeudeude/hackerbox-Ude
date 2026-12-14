# Comparative Atlas | binding design specification

This is the canonical **visual and information architecture** for numbered HackerBox field guides. **Approved final reference (2026-12-14):** `HackerBox_0066_Radio_Star_Field_Guide_Review.pdf` (four pages; explicitly approved by user). It supersedes the earlier candidate PDFs and screenshots as the default reference for **both** opening-page table and activity pages. Reproduce its visual hierarchy, proportions, grayscale treatment, footnote placement and information density for new numbered-kit guides, adapting content and page count to each kit. The approved file must be preserved as an actual binary reference when an upload route is available; a prose description alone is not equivalent. These images and PDFs are references, **not** proof of hardware facts.

## Design intent and non-negotiable appearance
- Product designer + outstanding educator + domain expert, not generic technical manual or corporate dashboard. Fast comprehension, visual hierarchy, high answer density, good taste.
- Portrait US Letter, designed to print beautifully on a black-and-white printer. Dark charcoal/near-black, white, light and mid gray; no dependence on hue. Strong contrast.
- **Activity-page reference (IMG_0297):** full-width dark charcoal masthead band with white uppercase kit identity; immediately beneath, left-aligned large bold `ACTIVITY COMPARISON` or activity section title and a compact right-aligned `RESEARCH / UNBUILT` status. Thin hairline beneath the section title. Two **equal** columns separated by a narrow gutter. Each column starts with a light-gray, softly rounded activity title block: bold numbered activity name on first line, concise time and soldering summary below in muted type. The body uses bold, small, uppercase subsection labels in a distinct dark tone, followed by **real bullets**, short lines and tight but readable line spacing. No text-wall paragraphs. Consistent left edges, consistent section gaps. Avoid large gratuitous blank areas; do not stretch content to fill height.
- Activity sections use this stable order, unless content dictates a demonstrably better sequence: **RESULT, KIT PARTS, BRING, MAC / SOFTWARE, SOLDERING, START, SUCCESS, IF IT FAILS, TRY NEXT**. Each contains specific actionable information, not a generic placeholder. Separate what is supplied from what must be brought. Give software links, board/driver caveats, exact test and practical troubleshooting.
- **Definitions at the bottom of each page**, not immediately beneath each activity and not inserted into the main text. Use a slim horizontal rule and a compact **TERMS ON THIS PAGE** strip with short definitions for jargon, manufacturer/product names and abbreviations used on that page. Two-column or three-column micro-glossary as fits; definitions readable at print size. Expand FM, OLED, USB, LoRa, etc. once in the page's footnotes, not repeatedly in prose. A page with two activities has one shared bottom footnote strip, keyed to the relevant activity where needed.
- Every activity retains **half-page column width**, including an odd final activity. Never expand the last activity across the page; use the other column for a useful diagram, comparison, test checklist or related reference.
- Lists of components, actions, supplies and failures are bulleted, not semicolon-separated. Number steps when order matters. No single prose line spanning the page. **Tables are explicitly exempt:** a full-width, multi-column comparison table is excellent.
- Source links clickable; concise source credit. Do not use production jargon such as 'portrait' in reader-facing titles. No decorative image generation without an explicit user request. Source existing, licensed technical photographs and diagrams when possible, embed and verify them rather than merely linking.

## Opening page: preserve the rich four-column table
- The user approved the **final four-page review edition**; use its substantive four-column table rather than the shortened versions. Use a prominent full-width **four-column table** with header **ACTIVITY | RESULT / CONTEXT | SOLDERING | TIME**, a distinct solid dark charcoal header bar with white bold labels, alternating subtle gray and white row fills, clear row separators and no excessive vertical padding.
- Result/context cells need **meaningful two-to-three-line explanations**, not slogans: what it produces, important hardware, what is distinctive, relevant prerequisite/dependency, and what can be tested. Soldering cells distinguish none, optional, likely, required; kind, difficulty, and amount where supportable. Time is a range with units. Keep column widths weighted toward Result/context.
- All meaningful activities appear, including experiments sharing hardware. Build the table from the same source-derived activity manifest as the activity pages.
- Beneath the table, make **two aligned columns** of compact **bulleted** content, with paired horizontal rows and thin rules. Suggested pairs: **IN THE BOX | NON-PROJECT GOODIES**, **STARTING ORDER | PRIMARY SOURCES**, optionally **CHECK BEFORE ASSEMBLY | RESEARCH LIMITATIONS**. Their headings align horizontally, not staggered arbitrarily. Bullets must be actual bullet items, not paragraphs separated by semicolons.
- Maintain purposeful information density, not overlarge headings or huge empty zones. Prefer adding relevant information to expanding spacing.

## Completeness and research
- Do **not** infer activities from a previous guide or a template. Inventory the official HackerBoxes listing, **every step** of the official Instructables guide, and relevant supplemental sources. Make a manifest with IDs, names, type (build/experiment), source step(s), shared parts, prerequisites, requirements and uncertainty. Distinguish researched from physically attempted.
- Count independently meaningful experiments separately even when hardware is shared. Do not inflate the count by counting trivial substeps. The six-activity regression fixture for HackerBox 0066 is: (1) FM receiver; (2) Heltec LoRa32 + OLED; (3) Wi-Fi; (4) Bluetooth; (5) LoRa digital packets; (6) 915 MHz ground-plane antenna. Do not merge Wi-Fi and Bluetooth.
- Before generation, verify the **same set of activity IDs** appears in the overview and detailed pages. Compare with official source steps. Each activity includes outcome, included parts, extra required and optional supplies, software and Mac compatibility, soldering necessity/type/amount/difficulty, time, instructions, success test, failure diagnosis, extensions and links. Explicitly flag unknowns rather than fabricating facts.
- A kit with more or fewer activities gets an appropriate number of pages; no arbitrary page cap. Preserve equal-width columns.

## Quality control and persistence
1. Research and establish the activity manifest; audit omissions and duplicated activities.
2. Build the overview and all detailed pages from that manifest.
3. Render **every** page. Inspect alignment, text size, hierarchy, column consistency, footnote placement, table richness, meaningful use of space, source links and actual illustration visibility.
4. Adversarially assess as product designer, sophisticated reader/educator, and electronics specialist. Repair the top defects in the **actual file** and repeat. Do not stop at critique or narrate unfinished drafts.
5. Deliver the finished PDF in the **first response** to a new number-only kit conversation, alongside the chat breakdown including per-activity soldering. Title convention: `HackerBox 0066 | Radio Star`.

## Design precedence
When earlier generic guidance conflicts, this document wins for **visual layout**. In particular:
- Bottom-of-page terminology strip **supersedes** the earlier 'definitions immediately below each activity' wording.
- The illustrated gray-title-block activity design **supersedes** plain two-column text with unadorned headings.
- The rich v5 four-column overview table **supersedes** later terse tables.
- Bullets and aligned column pairs **supersede** semicolon-heavy paragraphs and staggered sections.
- The official sources, not any reference PDF, govern the number and identity of activities.

## Approval record
On 2026-12-14, the user explicitly approved `HackerBox_0066_Radio_Star_Field_Guide_Review.pdf` and authorized replacing the previous template with it. This is the canonical visual benchmark; earlier v5/v6 and the uploaded Field Guide 2/3 are historical drafts. This approval does not imply the user has physically built any activities.
