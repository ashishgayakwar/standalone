# FIGMA MAKE — Master Prompt for AI System Design Report Template

## HOW TO USE THIS PROMPT

**Copy-paste this entire prompt into Figma Make.** It will generate a modular template system with reusable page types and components. You run this ONCE to get your master template. Then for each new document, you duplicate frames and swap content.

This works for:
- A 10-part series (like your AI Application Series)
- A standalone document on any topic
- Any page count (6 pages, 12 pages, 20 pages — no limit)

---

## THE PROMPT

```
Create a modular, professional report template system for AI system design documents.
The template consists of REUSABLE COMPONENTS and REUSABLE PAGE TYPES that can be
assembled in any combination and quantity.

Design dimensions: A4 portrait ratio, optimized for high-quality PDF export.

This document may be used as a STANDALONE report OR as part of a NUMBERED SERIES.
Both configurations must be supported.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 1: GLOBAL DESIGN SYSTEM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COLOR PALETTE:
- Page background: #FFFFFF (pure white)
- Primary text: #1B2541 (dark navy) — used for all headings, titles, bold labels
- Secondary text: #6B7280 (muted gray) — used for body text, descriptions, bullet items
- Accent blue: #4A7BF7 (soft blue) — used for section label pills, subtle accents
- Alert/highlight: #E8453C (coral-red) — used for "Guardrail" labels, warning card titles, THE PROBLEM label
- Guardrail orange: #E8853C (amber-orange) — used specifically for "Guardrail" type labels in metric tables
- Card background light: #F7F8FA (very light gray) — used for content cards, containers
- Card background dark: #1B2541 (dark navy) — used for Decision Logic box, Scale & Impact box
- Warning card background: #FFF5F5 or #FEECEC (light coral/salmon tint)
- Problem tag background: #FFF0EE (light salmon tint)
- Callout box background: #FFFBF7 or #FFF8F0 (very light warm tint)
- Page left accent: A very subtle blue/lavender gradient strip on the left edge of the entire page, 3-4px wide

TYPOGRAPHY HIERARCHY:
- Page main title Line 1: Bold condensed sans-serif (Inter Bold or DM Sans Bold), 36-40pt, muted blue-gray (#6B8299)
- Page main title Line 2: Extra-bold condensed sans-serif (Inter Black or DM Sans ExtraBold), 44-52pt, dark navy (#1B2541)
- Section header labels: Bold uppercase, letter-spacing 2-3px, 11-13pt, dark navy — e.g., "THE PROBLEM", "DATA REQUIRED", "WHAT AI DETERMINES", "KEY TRADEOFFS"
- Sub-section label in dark box: Bold uppercase, letter-spacing 1.5-2px, 11-12pt, white text — e.g., "DECISION LOGIC", "SCALE & IMPACT"
- Card titles: Bold sans-serif, 15-17pt, dark navy
- Body text: Regular sans-serif, 13-15pt, muted gray
- Metric large values: Bold sans-serif, 28-36pt, dark navy
- Metric descriptions: Regular sans-serif, 13-14pt, muted gray or white (depending on background)
- Footer text: Regular sans-serif, 11-12pt, muted gray

SPACING & LAYOUT RULES:
- Page margins: 48-60px all sides
- Gap between major sections: 28-36px
- Gap between cards in a horizontal row: 12-16px
- Card internal padding: 20-28px
- Card border-radius: 10-14px (consistent everywhere)
- All horizontal card rows must have equal-width cards
- Content should feel dense but breathable — no large empty gaps between sections

FOOTER (appears on every single page):
- Positioned at the very bottom of the page
- Separated from content by a thin 1px horizontal line (#E5E7EB)
- Left side: Bullet dot "•" followed by document title in bold, pipe "|", author name or subtitle in regular weight
- Right side: "Page XX of XX" in regular weight
- The total page count is dynamic — calculated as: (number of system detail pages) + 3


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 2: REUSABLE COMPONENT SPECIFICATIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Build each of these as a PRECISE, REUSABLE component in Figma.
These components are referenced by name in the Page Type definitions below.

────────────────────────────────
COMPONENT 01: Section Label Pill
────────────────────────────────
Purpose: Page-level section identifier, appears at top-left of every page
- Shape: Fully rounded pill (border-radius = half of height, making it capsule-shaped)
- Background: Dark navy (#1B2541)
- Text: White, uppercase, bold, letter-spacing 1.5-2px, 11-12pt
- Padding: 8-10px vertical, 16-22px horizontal
- Shadow: None
- Examples: "SYSTEM 01 — FRAUD DETECTION", "EXECUTIVE OVERVIEW", "ABOUT THE AUTHOR"
- The text is variable — the pill stretches horizontally to fit content

────────────────────────────────
COMPONENT 02: Problem Tag Pills
────────────────────────────────
Purpose: Highlight key problem areas below THE PROBLEM description
- Shape: Rounded pill (border-radius 16-20px)
- Background: Light coral/salmon tint (#FFF0EE)
- Text: Bold, dark coral-red (#C0392B or #E8453C), 12-13pt
- Padding: 6-8px vertical, 14-18px horizontal
- Spacing between pills: 8-10px horizontal gap
- Displayed in a single horizontal row
- Count: Variable — supports 3 to 6 pills in a row
- Examples: "Fraud losses", "Failed payments", "Revenue leakage", "Trust erosion"

────────────────────────────────
COMPONENT 03: Company/Entity Badge Pills (Cover Page)
────────────────────────────────
Purpose: Show company or platform names on the cover page
- Shape: Rounded pill (border-radius 20-24px)
- Background: Transparent / white / no fill
- Border: 1.5px solid light gray (#D0D5DD)
- Text: Dark navy (#1B2541), medium weight, 14-15pt
- Padding: 8-10px vertical, 20-26px horizontal
- Spacing between pills: 10-14px horizontal gap
- Layout: Centered horizontal row
- Count: Variable — supports 2 to 6 pills, wraps to second row if needed

────────────────────────────────
COMPONENT 04: Cover Title Block
────────────────────────────────
Purpose: The main title area on the cover page
- Small caps category label: Uppercase, letter-spacing 3-4px, 12-13pt, muted gray (#8C95A6)
  with thin horizontal line accents extending left and right from the text (lines are ~40-60px long, 1px, muted gray)
- Title Line 1: Bold, 36-40pt, muted blue-gray (#6B8299) — the lighter/softer line
- Title Line 2: Extra-bold, 44-52pt, dark navy (#1B2541) — the heavy/dominant line
- Subtitle: Regular weight, 15-16pt, muted gray (#6B7280), centered, 1-2 lines
- Alignment: All centered horizontally
- Spacing: 16px between category label and title, 8px between title lines, 16px between title and subtitle, 20px between subtitle and company pills

────────────────────────────────
COMPONENT 05: Cover Top Bar
────────────────────────────────
Purpose: Top navigation/metadata bar on the cover page only
- Position: Top of page, full width within margins
- Two configurations:

  SERIES MODE:
  - Far left: Section Label Pill with category name (e.g., "SYSTEM DESIGN")
  - Adjacent to pill (8px gap): Page count text in uppercase, letter-spacing 2px, muted gray, 12pt (e.g., "08 PAGES")
  - Far right: Series name in uppercase, letter-spacing 2px, muted gray, 12pt (e.g., "AI APPLICATION SERIES")
  - Far right edge: Dark circle/rounded badge (~40-44px diameter), containing "Part XX / XX" in white, bold, 12-13pt

  STANDALONE MODE:
  - Far left: Section Label Pill with category name (e.g., "AI DEEP DIVE" or "SYSTEM DESIGN")
  - Adjacent: Page count text (e.g., "12 PAGES")
  - Far right: Optional date, version, or subtitle text
  - No circular part number badge

────────────────────────────────
COMPONENT 06: Corner Bracket Decorations (Cover Only)
────────────────────────────────
Purpose: Decorative framing on the cover page content area
- Four thin L-shaped bracket marks at the four corners of the main content area
- Each bracket is two perpendicular lines meeting at a corner, ~30-50px long each arm
- Line weight: 1-1.5px
- Color: Light gray (#D0D5DD) or muted blue-gray
- Inset: ~20-30px from the page edge
- These appear ONLY on the cover page

────────────────────────────────
COMPONENT 07: Page Title Block (Non-Cover Pages)
────────────────────────────────
Purpose: The title area used on all pages except the cover
- Section Label Pill (COMPONENT 01) at top-left
- Below pill (12-16px gap): Two-line title
  - Line 1: Bold condensed, 32-38pt, dark navy (#1B2541)
  - Line 2: Bold condensed, 32-38pt, muted blue-gray (#6B8299) — lighter color than Line 1
- Left-aligned (not centered like cover)
- Note: Line 1 and Line 2 color weights are REVERSED from the cover page
  (on cover: Line 1 is light, Line 2 is dark; on interior pages: Line 1 is dark, Line 2 is light)

────────────────────────────────
COMPONENT 08: Problem Block
────────────────────────────────
Purpose: Describes the core problem being addressed
- Container: Card with light gray background (#F7F8FA), rounded corners (12px), padding 24px
- Has a subtle 3-4px left border in light coral/orange (#F5A882 or similar warm tone)
- Header: "THE PROBLEM" in uppercase, bold, letter-spacing 2px, 11-12pt, coral-red (#E8453C)
- Body text: Regular, 14-15pt, dark navy (#1B2541) — NOT muted gray here, darker for emphasis
- Key entity names within body text are BOLD (e.g., "Stripe, Visa, Razorpay")
- Key insight phrases are bold + underlined or bold only (e.g., "over-blocking legitimate transactions reduces revenue")
- Below body text (12px gap): Row of Problem Tag Pills (COMPONENT 02)

────────────────────────────────
COMPONENT 09: Numbered Step Cards (Process Flow)
────────────────────────────────
Purpose: Show the end-to-end process steps (HOW IT WORKS section)
- Outer container: Single card with light gray background (#F7F8FA), rounded corners (12px), padding 16-20px
- Section header above container: "HOW IT WORKS — END TO END" as a dark navy pill/badge
  (same style as COMPONENT 01 Section Label Pill)
- Inside the container: Horizontal row of individual step cards
- Each step card:
  - Background: White (#FFFFFF)
  - Border-radius: 10-12px
  - No visible border (or very subtle 1px #F0F0F0)
  - Padding: 16-20px all sides
  - Number badge: Dark navy (#1B2541) rounded square, border-radius 6-8px, ~32-36px size,
    white number centered inside, bold, 15-16pt
  - Badge position: Top-left of card
  - Title: Bold, dark navy, 15-17pt, positioned below badge with 10-12px gap
  - Description: Regular, muted gray (#6B7280), 13-14pt, 2-4 lines
- All cards are EQUAL WIDTH, distributed evenly
- Card count: Variable (3 to 6 cards in a single row)
- If more than 5 cards, they wrap to a second row maintaining equal width

────────────────────────────────
COMPONENT 10: Data Required Grid
────────────────────────────────
Purpose: Show the data categories needed for the AI system
- Section header above: "DATA REQUIRED" as a dark navy pill/badge (COMPONENT 01 style)
- Container: Single card with light gray background (#F7F8FA), rounded corners (12px), padding 24-28px
- Grid layout: 2-column grid
  - Typically 2 rows (4 categories) but supports 3 rows (6 categories)
- Each grid cell contains:
  - First line: Emoji icon (16-20px, inline) + Bold category name in dark navy, 15-16pt, same line
    Gap between emoji and text: 6-8px
  - Below name: 3 bullet items, each on own line
  - Bullet style: Small filled circle bullet (•), 4-5px diameter, muted gray
  - Bullet text: Regular, muted gray (#6B7280), 13-14pt
  - Line height: 1.6-1.8x
- Cell spacing: 28-36px horizontal gap between columns, 24-30px vertical gap between rows
- NO borders or divider lines between cells — whitespace separation only
- Emojis used: 💳 🏦 📊 📱 🚨 🔄 📈 📋 👤 🌐 📍 (contextual to data type)

────────────────────────────────
COMPONENT 11: Decision Logic Box
────────────────────────────────
Purpose: Explain the core decision logic of the AI system
- Position: Right column, vertically aligned with the Data Required Grid on the left
  (these two form a two-column layout together)
- Background: Dark navy (#1B2541)
- Border-radius: 10-12px
- Padding: 24-28px all sides
- Header: "DECISION LOGIC" in uppercase, bold, letter-spacing 1.5-2px, 11-12pt, white
- Body text: White, regular weight, 14-15pt, line-height 1.6
- One key phrase in the body is BOLD white (e.g., "fraud risk score", "routing path", "authorization strategies", "risk scores")
- Content: 3-6 lines of text
- The box height should match or approximate the Data Required Grid height

────────────────────────────────
COMPONENT 12: North Star Metrics Table
────────────────────────────────
Purpose: Show the key metrics with Core vs Guardrail classification
- Container: Card with light gray background (#F7F8FA), rounded corners (12px)
- Header row:
  - Background: Dark navy (#1B2541)
  - Rounded top-left and top-right corners matching container (12px)
  - Content: Pin emoji (📌) + "NORTH STAR:" in uppercase, bold, letter-spacing 1.5px, white, 11-12pt + space + Bold metric name in white, 16-18pt
  - Padding: 14-18px vertical, 20-24px horizontal
- Column headers row (just below dark header):
  - "Metric" on left, "Type" on right
  - Bold, dark navy, 14pt
  - Separated from data rows by subtle divider
- Data rows:
  - Background: White or very light
  - Separated by subtle horizontal divider lines (1px, #E8ECF0)
  - Left: Metric name, regular weight, dark text, 14pt
  - Right: Type label:
    - "Core" → Bold, dark navy (#1B2541)
    - "Guardrail" → Bold, amber-orange (#E8853C)
  - Row padding: 12-16px vertical, 20-24px horizontal
- Row count: Variable (4 to 7 rows)
- Last row has no bottom divider — the card's rounded bottom corners close it

────────────────────────────────
COMPONENT 13: Key Tradeoffs Section
────────────────────────────────
Purpose: Show the key tradeoff decisions and risk warnings
- Section header: Scale/balance emoji (⚖) + "KEY TRADEOFFS" in uppercase, bold, letter-spacing 2px, dark navy, 12-13pt
- Header is positioned at the TOP of this section, NOT inside a card

Sub-component 13A — Primary Tradeoff Cards (stacked vertically):
  - Shape: Rounded rectangle, border-radius 12px
  - Background: White or very light (#FAFBFC)
  - Border: 1px solid very light gray (#E8ECF0)
  - Has a subtle 2-3px left border in light blue-gray (#CBD5E1) — this left accent gives the cards a polished feel
  - Title: Bold, dark navy (#1B2541), 16-17pt
  - Description: Regular, muted gray (#6B7280), 13-14pt, 1-2 lines
  - Padding: 16-20px all sides
  - Cards stacked vertically with 10-12px gap between them
  - Count: 2 to 3 primary tradeoff cards

Sub-component 13B — Warning Cards (horizontal row below primary cards):
  - Shape: Rounded rectangle, border-radius 10px
  - Background: Light coral/salmon tint (#FFF5F5 or #FEECEC)
  - NO visible border
  - Title: Bold, coral-red (#DC3545 or #E8453C), italic/semi-bold style, 13-15pt
  - Description: Regular, muted gray (#6B7280), 12-13pt, 1 line
  - Padding: 12-16px all sides
  - Displayed in a HORIZONTAL row with 10-12px gap between cards
  - Count: 2 to 3 warning cards (must support both 2-across and 3-across layouts)
  - Position: Below the primary tradeoff cards with 14-16px gap

────────────────────────────────
COMPONENT 14: Bottom Callout Box
────────────────────────────────
Purpose: Real-world company example or key insight at the bottom of content pages
- Shape: Rounded rectangle, border-radius 10-12px
- Background: Very light warm tint (#FFFBF7 or #FFF8F0)
- Left border: 4px solid coral/orange (#E8853C or #F59E0B) — this is the most distinctive visual feature
- Text: Dark navy (#1B2541), regular weight, 14-15pt
- Bold entity name at the very start of the text (e.g., "Stripe Radar:", "PayPal:", "Stripe:")
  followed by a colon and the description
- Padding: 18-22px all sides
- Full width of the content area
- Position: ALWAYS at the bottom of a content page, directly above the footer divider line
- Content: 1-3 lines of text

────────────────────────────────
COMPONENT 15: What AI Determines List
────────────────────────────────
Purpose: Overview page — list of what the AI system decides (left column)
- Container: Card with light gray background (#F7F8FA), rounded corners (12px), padding 20-24px
- Header: "WHAT AI DETERMINES" in uppercase, bold, letter-spacing 2px, 11-12pt, dark navy
- Items: Bulleted list (filled circle bullets, dark navy)
  - Each item: Bold label in dark navy (e.g., "Fraud Detection:") + colon + regular description in muted gray
  - Line height: 1.7-1.8x
  - Spacing between items: 10-14px
- Item count: Variable (3 to 8 items)

────────────────────────────────
COMPONENT 16: Scale & Impact Box
────────────────────────────────
Purpose: Overview page — key scale metrics (right column, paired with COMPONENT 15)
- Background: Dark navy (#1B2541)
- Border-radius: 10-12px
- Padding: 24-28px
- Header: "SCALE & IMPACT" in uppercase, bold, letter-spacing 1.5-2px, 11-12pt, white
- Metric rows (stacked vertically, 16-20px gap between rows):
  - Left: Large bold value in white, 26-32pt (e.g., "< 50ms", "Billions", "5 Systems", "Real-Time")
  - Right of value (same line or stacked): Smaller description in white/light gray, regular, 13-14pt
- Metric count: Variable (3 to 6 rows)
- The box height should approximately match COMPONENT 15 on the left

────────────────────────────────
COMPONENT 17: Systems Overview Cards (Overview Page)
────────────────────────────────
Purpose: Overview page — numbered summary of all systems covered
- Section header: "[X] AI SYSTEMS — END TO END" in bold uppercase, dark navy, letter-spacing 2px, 13-14pt
  where X is the number of systems (variable — could be "FIVE", "SEVEN", "THREE", etc.)
- Cards are displayed in a HORIZONTAL ROW (no outer container card — these sit directly on the page background)
- Each card:
  - Background: White (#FFFFFF)
  - Border: 1px solid very light gray (#F0F1F3)
  - Border-radius: 10-12px
  - Number badge: Dark navy rounded square, border-radius 6-8px, ~28-32px, white number, bold
  - Title: Bold, dark navy, 14-16pt
  - Description: Regular, muted gray, 12-14pt, 3-5 lines
  - Padding: 14-18px
- Equal width cards
- Count: Variable (3 to 8) — wraps to second row if more than 5
- Note: These are visually similar to COMPONENT 09 step cards but WITHOUT the outer gray container

────────────────────────────────
COMPONENT 18: Company Capability Cards (Overview Page)
────────────────────────────────
Purpose: Overview page — show what each company/platform does
- Displayed in a horizontal row directly below the Systems Overview Cards
- Each card:
  - Background: White (#FFFFFF)
  - Border: 1px solid very light gray (#F0F1F3)
  - Border-radius: 10-12px
  - Bold company name: Dark navy, 15-16pt
  - Description: Regular, muted gray, 13-14pt, 2-3 lines
  - Padding: 16-20px
- Equal width cards
- Count: Variable (2 to 6)
- No number badge (unlike Systems Overview Cards)

────────────────────────────────
COMPONENT 19: Author Profile Block
────────────────────────────────
Purpose: Author page — personal details section
- Layout: Two-column inside a card with subtle left bracket decoration
- Left column:
  - Circular avatar image placeholder: ~120-140px diameter, centered
  - Below avatar: Author name in bold, 18-20pt, dark navy, centered
  - Below name: Title/role in uppercase, letter-spacing 2px, 11-12pt, muted gray, centered
  - Below title: LinkedIn icon (small "in" square icon) + URL text in regular, 13pt, muted gray
- Right column (two sections stacked):
  - Top section: "CORE EXPERTISE" in uppercase, bold, letter-spacing 2px, 11-12pt
    Below: Flowing wrap of Expertise Tag Pills
  - Bottom section: "BACKGROUND" in uppercase, bold, letter-spacing 2px, 11-12pt
    Below: 4-6 lines of narrative body text, regular, 14pt, muted gray
- The entire block has a subtle bracket decoration on the left side (a thin curved or L-shaped line framing the left column area)

────────────────────────────────
COMPONENT 20: Expertise Tag Pills (Author Page)
────────────────────────────────
Purpose: Show skills/expertise areas on the author page
- Shape: Rounded pill (border-radius 16-20px)
- Background: Very light gray (#F3F4F6)
- Border: 1px solid light gray (#E5E7EB)
- Text: Bold, dark navy (#1B2541), 12-13pt
- Padding: 6-8px vertical, 14-18px horizontal
- Layout: Flowing wrap with 8-10px gap between pills (both horizontal and vertical)
- Count: Variable (6 to 14 tags)

────────────────────────────────
COMPONENT 21: Author Intro Card
────────────────────────────────
Purpose: Brief author introduction above the profile block
- Background: Light gray (#F7F8FA)
- Border-radius: 10-12px
- Padding: 20-24px
- Text: Regular, 15-16pt, dark navy
- Key phrases in BOLD (e.g., "artificial intelligence", "real-world product execution")
- Content: 2-3 lines
- Full width of content area

────────────────────────────────
COMPONENT 22: Section Sub-Header Pill
────────────────────────────────
Purpose: Sub-section labels like "HOW IT WORKS — END TO END" and "DATA REQUIRED"
- Identical style to COMPONENT 01 (Section Label Pill) — dark navy background, white uppercase text
- BUT slightly smaller: 10-11pt text, 6-8px vertical padding, 14-18px horizontal padding
- Used inline within a page to label subsections
- Position: Left-aligned, with 20-24px gap below before the content it labels


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 3: PAGE TYPE DEFINITIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

These are the 4 page TYPES. Any document is assembled by combining these types.

════════════════════════════════
PAGE TYPE A — COVER PAGE
════════════════════════════════
Used: Exactly once. Always the first page.

Layout (top to bottom):
1. COMPONENT 05 (Cover Top Bar) — at the very top of the page
2. Large whitespace zone (the upper 40% of the page can be mostly empty)
3. COMPONENT 06 (Corner Bracket Decorations) — framing the content area
4. COMPONENT 04 (Cover Title Block) — centered vertically in the lower-center area
5. COMPONENT 03 (Company/Entity Badge Pills) — centered, below the subtitle
6. More whitespace below
7. Footer

The cover page should feel spacious, premium, and confident. The title block sits
in the lower half of the content area, NOT dead center — this creates visual weight
at the bottom while the top breathes.

════════════════════════════════
PAGE TYPE B — EXECUTIVE OVERVIEW PAGE
════════════════════════════════
Used: Exactly once. Always the second page.

Layout (top to bottom):
1. COMPONENT 07 (Page Title Block) — Section Label Pill says "EXECUTIVE OVERVIEW"
2. COMPONENT 08 (Problem Block) — THE PROBLEM section
3. Two-column layout:
   - Left: COMPONENT 15 (What AI Determines List)
   - Right: COMPONENT 16 (Scale & Impact Box)
   - Both columns should be approximately equal height
4. COMPONENT 17 (Systems Overview Cards) — with section header "[X] AI SYSTEMS — END TO END"
5. COMPONENT 18 (Company Capability Cards) — horizontal row below
6. COMPONENT 14 (Bottom Callout Box)
7. Footer

════════════════════════════════
PAGE TYPE C — SYSTEM DETAIL PAGE (REPEATABLE)
════════════════════════════════
Used: As many times as needed. This is the core repeatable unit.
Minimum 1. No maximum.

System numbering auto-increments: SYSTEM 01, SYSTEM 02, SYSTEM 03, ... SYSTEM N.

Layout (top to bottom):
1. COMPONENT 07 (Page Title Block) — Section Label Pill says "SYSTEM XX — [NAME]"
   Title Line 1: System name (dark navy)
   Title Line 2: System subtitle (lighter blue-gray)
2. COMPONENT 08 (Problem Block) — THE PROBLEM for this specific system
3. COMPONENT 09 (Numbered Step Cards) — with COMPONENT 22 sub-header "HOW IT WORKS — END TO END"
4. Two-column layout:
   - Left (wider, ~60%): COMPONENT 10 (Data Required Grid) with COMPONENT 22 sub-header "DATA REQUIRED"
   - Right (~40%): COMPONENT 11 (Decision Logic Box)
   - Vertically aligned — tops should roughly match
5. Two-column layout:
   - Left (~45%): COMPONENT 12 (North Star Metrics Table)
   - Right (~55%): COMPONENT 13 (Key Tradeoffs Section — includes both 13A primary cards and 13B warning cards)
6. COMPONENT 14 (Bottom Callout Box)
7. Footer

CRITICAL LAYOUT NOTE: All 7 vertical sections must fit on a single page without overflow.
The spacing between sections should compress proportionally if content is dense.

════════════════════════════════
PAGE TYPE D — AUTHOR / ABOUT PAGE
════════════════════════════════
Used: Exactly once. Always the last page.

Layout (top to bottom):
1. COMPONENT 07 (Page Title Block) — Section Label Pill says "ABOUT THE AUTHOR"
   Title Line 1: "Written & Designed by" (dark navy)
   Title Line 2: Author name (accent blue #4A7BF7 — EXCEPTION to normal color rule)
2. Generous whitespace (this page should feel spacious)
3. COMPONENT 21 (Author Intro Card)
4. COMPONENT 19 (Author Profile Block) — two-column with avatar, name, expertise, background
5. Generous whitespace below
6. Footer


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 4: ASSEMBLY RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DOCUMENT STRUCTURE (always follows this pattern):
[1× Page Type A] → [1× Page Type B] → [N× Page Type C] → [1× Page Type D]

Where N = number of systems/topics being covered (minimum 1, no maximum).

Total page count = N + 3

Examples:
- 5 systems → 8 pages total (Cover + Overview + 5 Detail + Author)
- 3 systems → 6 pages total
- 9 systems → 12 pages total
- 1 system  → 4 pages total (minimum viable document)

PAGE NUMBERING: Sequential starting from 01. Cover = Page 01.
Total page count appears on every footer and on the cover top bar badge.

SYSTEM NUMBERING: Sequential starting from 01 on the first Page Type C.
The Section Label Pill on each Page Type C reads: "SYSTEM 01 — [NAME]", "SYSTEM 02 — [NAME]", etc.

VARIABLE ELEMENT COUNTS:
All components with variable counts (tag pills, step cards, metric rows, grid cells,
company cards, expertise tags) should be designed as flexible containers that
accommodate their stated range without breaking layout:
- Problem Tag Pills: 3-6
- Company Badge Pills: 2-6
- Step Cards: 3-6
- Data Grid Categories: 4-6
- Metric Table Rows: 4-7
- Primary Tradeoff Cards: 2-3
- Warning Cards: 2-3
- Systems Overview Cards: 3-8
- Company Capability Cards: 2-6
- Expertise Tag Pills: 6-14
- What AI Determines Items: 3-8
- Scale & Impact Metrics: 3-6


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 5: VISUAL QUALITY CHECKLIST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

The final output should satisfy ALL of these:

□ Every card has consistent border-radius (10-14px everywhere)
□ The left page accent gradient is visible but extremely subtle
□ Dark navy components (#1B2541) create visual anchoring on every page
□ The Problem Block has a warm-toned left border accent, not blue
□ Decision Logic boxes are dark navy with white text — high contrast
□ North Star table header is dark navy matching the Decision Logic box
□ "Core" labels are bold dark navy, "Guardrail" labels are bold amber-orange
□ Warning cards have a distinct salmon/coral background tint
□ Primary tradeoff cards have a subtle left border accent
□ The cover page feels spacious with generous whitespace
□ Interior pages feel information-dense but well-organized
□ All horizontal card rows have equal-width cards with consistent gaps
□ The author page uses accent blue (#4A7BF7) for the author name — only place this blue appears prominently
□ Footer appears on every page with consistent formatting
□ No component overlaps or overflows its container
□ Typography hierarchy is clear: you can distinguish title, header, sub-header, body, and caption at a glance

Create one instance of each Page Type as a reusable template frame in Figma.
Create all Components as reusable Figma components that can be swapped and configured.
```

---

## AFTER GENERATING THE TEMPLATE

Once Figma Make produces the template, review and tweak manually:
1. Check that card border-radius is consistent across all components
2. Verify the color values match the hex codes specified
3. Ensure the left page accent strip is subtle enough
4. Test variable counts by duplicating step cards and tag pills
5. Lock the template as your master file

Then for each new document, duplicate the frames and swap content using Prompt 2 (content population prompt).
