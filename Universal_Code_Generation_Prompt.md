# Universal Code-Generation Prompt: AI System Design Report Template

## PURPOSE

This is a **code-generation version** of the Figma Make prompt. Use this when:
- Figma AI credits run out
- You want to generate reports programmatically
- You need to batch-produce multiple parts quickly

Copy the relevant section (React, ReportLab, or HTML) into your AI coding tool (Codex, Copilot, Claude, Cursor) along with the Design System Specification below.

---

## HOW TO USE

1. **Always include PART 1 (Design System Specification)** — this is the shared foundation
2. **Then append ONE of the three target-specific prompts** (PART 2A, 2B, or 2C) depending on your output format
3. **Then append PART 3 (Content Data)** with your actual document content
4. Paste the combined prompt into your AI coding tool

Structure: `PART 1 + PART 2[A/B/C] + PART 3` = Complete prompt

---

## PART 1: DESIGN SYSTEM SPECIFICATION (Always Include This)

```
You are generating a professional AI system design report document.
Follow this design system EXACTLY. Every color, spacing value, and typography
choice is intentional and must be reproduced precisely.

DOCUMENT STRUCTURE:
This document uses 4 PAGE TYPES assembled in this order:
  [1× Cover] → [1× Executive Overview] → [N× System Detail] → [1× Author Page]
Where N = number of systems/topics (minimum 1, no maximum).
Total pages = N + 3.

═══════════════════════════════════════
DESIGN TOKENS
═══════════════════════════════════════

COLORS:
  --color-navy: #1B2541          (primary text, headings, dark backgrounds)
  --color-gray-text: #6B7280     (body text, descriptions)
  --color-gray-muted: #8C95A6    (subtle labels, secondary text)
  --color-blue-accent: #4A7BF7   (section pills, author name accent)
  --color-coral-red: #E8453C     (problem labels, warning card titles)
  --color-guardrail: #E8853C     (guardrail metric labels — amber-orange)
  --color-card-bg: #F7F8FA       (light gray card backgrounds)
  --color-card-border: #E8ECF0   (subtle card borders)
  --color-warning-bg: #FFF5F5    (warning card salmon tint)
  --color-problem-tag-bg: #FFF0EE (problem tag pill background)
  --color-callout-bg: #FFFBF7    (bottom callout warm tint)
  --color-callout-border: #E8853C (callout left border — coral/orange)
  --color-white: #FFFFFF
  --color-page-accent: linear-gradient(180deg, #D6E4FF 0%, #EEF2FF 100%)
                        (very subtle left edge strip, 3-4px wide)

TYPOGRAPHY:
  --font-family: 'Lexend', sans-serif  (import all weights 300-900 from Google Fonts)
  --title-hero-light: 36-40pt, weight 700, --color-gray-muted (cover line 1)
  --title-hero-heavy: 44-52pt, weight 900, --color-navy (cover line 2)
  --title-page: 32-38pt, weight 800, --color-navy (interior page titles)
  --title-page-sub: 32-38pt, weight 700, --color-gray-muted (interior title line 2)
  --header-section: 11-13pt, weight 700, uppercase, letter-spacing 2-3px, --color-navy
  --header-dark-box: 11-12pt, weight 700, uppercase, letter-spacing 1.5-2px, white
  --text-card-title: 15-17pt, weight 600, --color-navy
  --text-body: 13-15pt, weight 400, --color-gray-text
  --text-metric-large: 28-36pt, weight 700, --color-navy (or white on dark bg)
  --text-metric-desc: 13-14pt, weight 400, --color-gray-text (or white/light on dark bg)
  --text-footer: 11-12pt, weight 400, --color-gray-muted
  --text-pill: 11-13pt, weight 500-600

SPACING:
  --page-margin: 48-60px
  --section-gap: 28-36px
  --card-gap: 12-16px
  --card-padding: 20-28px
  --card-radius: 12px (consistent everywhere)
  --pill-radius: 999px (fully rounded / capsule)

═══════════════════════════════════════
22 COMPONENTS (build each as a reusable function/component)
═══════════════════════════════════════

COMPONENT 01 — Section Label Pill
  Capsule shape (pill-radius), bg: --color-navy, text: white uppercase bold,
  letter-spacing 1.5-2px, 11-12pt, padding 8-10px vertical / 16-22px horizontal.
  Width: auto (stretches to fit text).

COMPONENT 02 — Problem Tag Pills
  Row of 3-6 capsule pills. bg: --color-problem-tag-bg, text: bold --color-coral-red,
  12-13pt, padding 6-8px / 14-18px, gap 8-10px between pills.

COMPONENT 03 — Company Badge Pills (Cover)
  Row of 2-6 capsule pills, centered. bg: transparent, border: 1.5px solid #D0D5DD,
  text: --color-navy medium 14-15pt, padding 8-10px / 20-26px, gap 10-14px.

COMPONENT 04 — Cover Title Block
  All centered. Structure top-to-bottom:
  - Category label: uppercase, letter-spacing 3-4px, 12-13pt, --color-gray-muted,
    with thin horizontal lines (~40-60px) extending left and right
  - Title Line 1: --title-hero-light (lighter color, lighter weight)
  - Title Line 2: --title-hero-heavy (dark navy, heaviest weight)
  - Subtitle: regular 15-16pt, --color-gray-text, 1-2 lines
  Gaps: 16px label→title, 8px between lines, 16px title→subtitle, 20px subtitle→pills

COMPONENT 05 — Cover Top Bar
  Full width within margins. Two modes:
  SERIES: Left = Section Label Pill + "XX PAGES" text. Right = series name text + dark circle badge (40-44px) with "Part XX / XX" in white.
  STANDALONE: Left = Section Label Pill + "XX PAGES" text. Right = optional date/version. No circle badge.

COMPONENT 06 — Corner Brackets (Cover Only)
  Four L-shaped bracket marks at corners of content area. Each arm ~30-50px,
  line weight 1-1.5px, color #D0D5DD. Inset ~20-30px from edges.

COMPONENT 07 — Page Title Block (Interior Pages)
  Left-aligned. Section Label Pill at top, then 12-16px gap, then:
  - Line 1: --title-page (bold, --color-navy)
  - Line 2: --title-page-sub (bold, --color-gray-muted)
  NOTE: Color order is REVERSED from cover (cover: light then dark; interior: dark then light)

COMPONENT 08 — Problem Block
  Card: bg --color-card-bg, radius --card-radius, padding 24px.
  Left border: 3-4px solid warm coral/orange (#F5A882).
  Header: "THE PROBLEM" — --header-section style but in --color-coral-red.
  Body: 14-15pt, --color-navy (darker than normal body text). Bold entity names.
  Bold key insight phrases. Below body: COMPONENT 02 (Problem Tag Pills).

COMPONENT 09 — Numbered Step Cards
  Sub-header pill above: "HOW IT WORKS — END TO END" (COMPONENT 01 style, slightly smaller).
  Outer container: bg --color-card-bg, radius --card-radius, padding 16-20px.
  Inside: horizontal row of 3-6 equal-width white cards (radius 10-12px).
  Each card: navy rounded-square badge (radius 6-8px, ~32-36px, white number bold 15-16pt)
  → bold title 15-17pt navy → description 13-14pt --color-gray-text, 2-4 lines.
  Card padding: 16-20px. Gap between cards: 12-16px.

COMPONENT 10 — Data Required Grid
  Sub-header pill above: "DATA REQUIRED" (COMPONENT 01 style, slightly smaller).
  Container: bg --color-card-bg, radius --card-radius, padding 24-28px.
  2-column grid, 2-3 rows. Each cell: emoji (inline) + bold category name --color-navy 15-16pt
  + 3 bullet items below (small filled circle, --color-gray-text, 13-14pt).
  Column gap: 28-36px. Row gap: 24-30px. No borders between cells.

COMPONENT 11 — Decision Logic Box
  bg: --color-navy, radius --card-radius, padding 24-28px.
  Header: "DECISION LOGIC" — --header-dark-box style (white uppercase).
  Body: white, regular, 14-15pt, line-height 1.6. One key phrase in BOLD white.
  3-6 lines. Sits right-column next to COMPONENT 10.

COMPONENT 12 — North Star Metrics Table
  Container: bg --color-card-bg, radius --card-radius.
  Header row: bg --color-navy, rounded top corners. Content: 📌 emoji + "NORTH STAR:" white uppercase bold 11-12pt + bold metric name white 16-18pt. Padding 14-18px / 20-24px.
  Column header row: "Metric" left, "Type" right, bold --color-navy 14pt.
  Data rows (4-7): metric name regular 14pt left, type label right.
  "Core" = bold --color-navy. "Guardrail" = bold --color-guardrail.
  Row dividers: 1px --color-card-border. Row padding: 12-16px / 20-24px.

COMPONENT 13 — Key Tradeoffs Section
  Header: ⚖ emoji + "KEY TRADEOFFS" — --header-section style.
  
  13A — Primary Tradeoff Cards (2-3, stacked vertically, 10-12px gap):
    bg: white, border: 1px --color-card-border, radius 12px.
    Left border accent: 2-3px #CBD5E1 (light blue-gray).
    Title: bold --color-navy 16-17pt. Desc: --color-gray-text 13-14pt. Padding: 16-20px.
  
  13B — Warning Cards (2-3, horizontal row below 13A, 14-16px gap from 13A):
    bg: --color-warning-bg, no border, radius 10px.
    Title: bold --color-coral-red, italic, 13-15pt. Desc: --color-gray-text 12-13pt.
    Padding: 12-16px. Gap between cards: 10-12px.

COMPONENT 14 — Bottom Callout Box
  bg: --color-callout-bg, radius --card-radius.
  Left border: 4px solid --color-callout-border.
  Text: --color-navy regular 14-15pt. Bold entity name at start (e.g., "Stripe Radar:").
  Padding: 18-22px. Full width. Always at page bottom above footer.

COMPONENT 15 — What AI Determines List (Overview Page)
  Card: bg --color-card-bg, radius --card-radius, padding 20-24px.
  Header: "WHAT AI DETERMINES" — --header-section style.
  Bulleted items (3-8): filled circle bullet. Bold label --color-navy + colon + regular desc --color-gray-text.
  Item spacing: 10-14px. Line-height: 1.7-1.8x.

COMPONENT 16 — Scale & Impact Box (Overview Page)
  bg: --color-navy, radius --card-radius, padding 24-28px.
  Header: "SCALE & IMPACT" — --header-dark-box style.
  Metric rows (3-6, stacked, 16-20px gap):
  Large bold value white 26-32pt + description white/light 13-14pt regular.

COMPONENT 17 — Systems Overview Cards (Overview Page)
  Header text: "[X] AI SYSTEMS — END TO END" bold uppercase --color-navy, letter-spacing 2px.
  Horizontal row of 3-8 cards (NO outer container — directly on page bg).
  Each card: white bg, 1px border --color-card-border, radius 10-12px.
  Navy rounded-square number badge + bold title 14-16pt + desc 12-14pt --color-gray-text.
  Equal width. Padding 14-18px. Wraps to second row if >5.

COMPONENT 18 — Company Capability Cards (Overview Page)
  Horizontal row of 2-6 cards below COMPONENT 17.
  Each: white bg, 1px border --color-card-border, radius 10-12px.
  Bold company name --color-navy 15-16pt + desc --color-gray-text 13-14pt 2-3 lines.
  Equal width. Padding 16-20px. NO number badge.

COMPONENT 19 — Author Profile Block
  Two-column layout inside a card with subtle left bracket decoration.
  Left: Circular avatar placeholder (~120-140px), centered name bold 18-20pt --color-navy,
  title uppercase letter-spacing 2px 11-12pt --color-gray-muted, LinkedIn icon + URL.
  Right top: "CORE EXPERTISE" header + COMPONENT 20 tag pills.
  Right bottom: "BACKGROUND" header + 4-6 lines narrative text.

COMPONENT 20 — Expertise Tag Pills
  Capsule pills, bg: #F3F4F6, border: 1px #E5E7EB, text: bold --color-navy 12-13pt.
  Padding: 6-8px / 14-18px. Flowing wrap layout, 8-10px gap. Count: 6-14.

COMPONENT 21 — Author Intro Card
  bg: --color-card-bg, radius --card-radius, padding 20-24px.
  Text: 15-16pt --color-navy. Key phrases BOLD. 2-3 lines. Full width.

COMPONENT 22 — Section Sub-Header Pill
  Same as COMPONENT 01 but slightly smaller: 10-11pt, padding 6-8px / 14-18px.
  Used for "HOW IT WORKS — END TO END", "DATA REQUIRED" labels within pages.

═══════════════════════════════════════
PAGE LAYOUTS
═══════════════════════════════════════

Every page has:
- Subtle 3-4px blue/lavender gradient strip on the left edge
- Footer: thin 1px divider line, then left "• [Title] | [Author]" + right "Page XX of XX"

COVER PAGE (Page 1):
  COMPONENT 05 (top bar) → whitespace → COMPONENT 06 (corner brackets) →
  COMPONENT 04 (title block, in lower-center) → COMPONENT 03 (company pills) → footer
  Feel: Spacious, premium. Title sits in lower half.

EXECUTIVE OVERVIEW (Page 2):
  COMPONENT 07 (title) → COMPONENT 08 (problem block) →
  [Left: COMPONENT 15 | Right: COMPONENT 16] →
  COMPONENT 17 (systems cards) → COMPONENT 18 (company cards) →
  COMPONENT 14 (callout) → footer

SYSTEM DETAIL (Pages 3 to N+2, repeatable):
  COMPONENT 07 (title, "SYSTEM XX — [NAME]") → COMPONENT 08 (problem) →
  COMPONENT 09 (step cards) →
  [Left ~60%: COMPONENT 10 (data grid) | Right ~40%: COMPONENT 11 (decision logic)] →
  [Left ~45%: COMPONENT 12 (metrics table) | Right ~55%: COMPONENT 13 (tradeoffs)] →
  COMPONENT 14 (callout) → footer

AUTHOR PAGE (last page):
  COMPONENT 07 (title, author name in --color-blue-accent) →
  whitespace → COMPONENT 21 (intro card) → COMPONENT 19 (profile block) →
  whitespace → footer

SERIES vs STANDALONE:
  Series mode: Cover top bar has circle badge "Part XX / XX" + series name
  Standalone mode: No circle badge, no series name. Everything else identical.
```

---

## PART 2A: REACT + TAILWIND TARGET

Append this after PART 1 when generating React/Tailwind output:

```
OUTPUT FORMAT: React + Tailwind CSS

Generate a single React component file (.jsx) that renders the complete document.
The output should be printable to PDF via browser print (Ctrl+P / Cmd+P).

RULES:
- Single file, default export
- Use only Tailwind core utility classes (no custom config, no @apply)
- Use inline styles ONLY for exact hex colors not in Tailwind defaults
- Each component from the design system = a separate function component in the same file
- Each page = a section with class "page" that uses print-friendly CSS
- Add a <style> block at the top for @media print rules:
  - Each .page should be page-break-after: always
  - Hide browser headers/footers
  - Set exact page size (A4)
- Use CSS Grid or Flexbox for all layouts
- Emojis can be used directly as text
- For the avatar placeholder, use a gray circle div
- Font: import Inter from Google Fonts via <link> in a useEffect or inline style

STRUCTURE:
export default function Report({ config }) where config contains:
  - mode: "series" | "standalone"
  - partNumber, totalParts (series mode only)
  - title, subtitle, categoryLabel
  - companies: string[]
  - authorName, authorTitle, authorLinkedin, authorBio, authorExpertise: string[]
  - systems: Array of { name, subtitle, problem, problemTags, steps, dataCategories, decisionLogic, northStar, metrics, tradeoffs, warnings, callout }
  - overviewProblem, overviewTags, whatAIDetermines, scaleMetrics
  - calloutText

Generate the complete file with all 22 components and all page layouts.
Include sample data matching the AI Payments Platforms document so the output
renders correctly when opened.
```

---

## PART 2B: REPORTLAB PYTHON TARGET

Append this after PART 1 when generating ReportLab output:

```
OUTPUT FORMAT: Python with ReportLab

Generate a single Python script that produces a pixel-perfect PDF using ReportLab.

RULES:
- Single file, runs with: python generate_report.py
- Use ReportLab Platypus for high-level layout (SimpleDocTemplate, Flowables)
- Use canvas drawing for precise component positioning where Platypus is insufficient
- Register Inter font (or fall back to Helvetica if Inter not available)
- Page size: A4 portrait
- Each component from the design system = a separate Python function
- Each page layout = a function that assembles components
- Use ReportLab Table for grid layouts (Data Required, Metrics Table)
- Use Drawing/shapes for pills, badges, rounded rectangles, corner brackets
- Colors: define all as reportlab.lib.colors using HexColor('#1B2541') etc.
- For the left page accent strip: draw a thin rectangle on every page via onPage callback
- For the footer: draw via onPage/onPageTemplate callback

STRUCTURE:
def main():
    config = { ... }  # document configuration dict
    generate_pdf(config, output_path="report.pdf")

config dict contains:
  - mode: "series" or "standalone"
  - part_number, total_parts (series mode only)
  - title, subtitle, category_label
  - companies: list[str]
  - author_name, author_title, author_linkedin, author_bio, author_expertise: list[str]
  - systems: list of dicts with keys: name, subtitle, problem, problem_tags, steps, data_categories, decision_logic, north_star, metrics, tradeoffs, warnings, callout
  - overview_problem, overview_tags, what_ai_determines, scale_metrics
  - callout_text

IMPORTANT REPORTLAB NOTES:
- Never use unicode subscript/superscript characters
- Use ShadingType equivalent via Table cell backgrounds
- For rounded rectangles: use canvas.roundRect() or shapes.RoundedRect
- For pills: draw rounded rectangles with radius = height/2
- Use Paragraph with custom ParagraphStyle for all text
- Define reusable styles at the top of the file
- Handle page breaks explicitly between page types

Generate the complete file with all components and sample data matching
the AI Payments Platforms document.
```

---

## PART 2C: HTML + CSS TARGET

Append this after PART 1 when generating HTML/CSS output:

```
OUTPUT FORMAT: Single HTML file with embedded CSS

Generate a single .html file that renders the complete document and can be
printed to PDF via browser (File → Print → Save as PDF).

RULES:
- Single file, all CSS embedded in <style> tags
- Use CSS Grid and Flexbox for layouts
- Use CSS custom properties (variables) for all design tokens
- Use @media print for print-specific styles:
  - .page { page-break-after: always; }
  - Remove margins, hide URL/date headers
  - @page { size: A4; margin: 0; }
- Use Google Fonts link for Inter
- Each component = a CSS class + HTML structure
- Each page = a <section class="page"> element
- Use CSS border-radius for pills, cards, badges
- Use CSS linear-gradient for the left page accent strip
- Emojis used directly as text content

STRUCTURE:
<html>
  <head>
    <link href="fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900" rel="stylesheet">
    <style>
      :root { /* all design tokens as CSS variables */ }
      /* component styles */
      /* page layout styles */
      /* print styles */
    </style>
  </head>
  <body>
    <section class="page cover"> ... </section>
    <section class="page overview"> ... </section>
    <section class="page system-detail"> ... </section> <!-- repeat N times -->
    <section class="page author"> ... </section>
  </body>
</html>

CSS CLASS NAMING:
  .pill-section-label, .pill-problem-tag, .pill-company-badge, .pill-expertise
  .card-problem, .card-step, .card-data-grid, .card-decision-logic
  .card-metrics-table, .card-tradeoff-primary, .card-tradeoff-warning
  .card-callout, .card-author-intro
  .box-scale-impact, .box-decision-logic
  .grid-data-required, .grid-steps, .grid-systems-overview
  .page-title-block, .cover-title-block, .top-bar

Generate the complete file with sample data matching the AI Payments Platforms document.
```

---

## PART 3: CONTENT DATA (Customize Per Document)

Replace this section with your actual content each time:

```
DOCUMENT CONTENT:

MODE: series
PART: 05 / 10
CATEGORY: SYSTEM DESIGN
TITLE_LINE_1: AI Systems That Power
TITLE_LINE_2: Payments Platforms
SUBTITLE: Fraud detection, authorization optimization, routing, identity scoring, and adaptive learning — at scale
COMPANIES: Stripe, Visa, Razorpay, PayPal

OVERVIEW:
  HEADING: The Intelligence Layer Behind Payments Platforms
  PROBLEM: Platforms like Stripe, Visa, Razorpay, and PayPal serve as the infrastructure layer enabling digital transactions. Every payment must be evaluated in real time — approved, declined, flagged, or rerouted — balancing competing objectives at massive scale.
  TAGS: Fraud losses, Failed payments, Revenue leakage, Trust erosion
  
  WHAT_AI_DETERMINES:
    - Fraud Detection: Whether a transaction is fraudulent or legitimate
    - Authorization: How to maximize successful payment approvals
    - Routing: Which processing path maximizes approval probability
    - Identity & Risk: How trustworthy a user or merchant is
    - Adaptive Learning: How to adapt models to evolving fraud patterns
  
  SCALE_METRICS:
    - < 50ms | Risk evaluation per transaction
    - Billions | Transactions processed daily
    - 5 Systems | Core AI pillars covered
    - Real-Time | Continuous model adaptation
  
  CALLOUT: Stripe processes millions of payments daily — each one triggers fraud scoring, authorization optimization, and intelligent routing within milliseconds to maximize approval rates while preventing financial loss.

SYSTEMS:
  SYSTEM_01:
    NAME: Fraud Detection System
    SUBTITLE: Real-Time Transaction Risk Engine
    PROBLEM: Payment platforms process millions of transactions, many of which may be fraudulent. Blocking fraud prevents loss, but over-blocking legitimate transactions reduces revenue and harms user experience.
    TAGS: Financial loss, Chargebacks, Trust degradation, False positives
    STEPS:
      1. Signal Collection | Gather transaction amount, device fingerprint, geo, and behavioral signals.
      2. Risk Scoring | Predict fraud probability using models trained on historical fraud patterns.
      3. Threshold Evaluation | Compare risk score against configurable thresholds per merchant.
      4. Action | Approve, decline, or require additional verification based on risk level.
    DATA:
      💳 Transaction: Amount & currency, Merchant category, Timestamp
      📊 Behavioral: Transaction frequency, Usage patterns, Spending history
      📱 Device: IP address, Device fingerprint, Geo location
      🚨 Historical Fraud: Confirmed fraud labels, Chargeback records, Dispute outcomes
    DECISION_LOGIC: Each transaction receives a **fraud risk score** representing the probability of fraud. Transactions exceeding risk thresholds are blocked or flagged for verification; low-risk transactions are approved.
    NORTH_STAR: Fraud Loss Prevented
    METRICS:
      - Fraud detection rate | Core
      - False positive rate | Core
      - Chargeback rate | Core
      - Approval rate | Guardrail
      - User friction | Guardrail
    TRADEOFFS:
      - Strictness vs Approval | Stricter detection reduces fraud but increases false positives on legitimate users.
      - Leniency vs Risk | Lenient detection improves approval rates but increases fraud exposure.
    WARNINGS:
      - False Positives | Blocking legitimate users
      - Evolving Tactics | New fraud bypassing models
    CALLOUT: Stripe Radar: Evaluates transactions in real time and blocks high-risk payments based on predicted fraud probability, using signals from millions of businesses across its network.

  [... repeat SYSTEM_02 through SYSTEM_05 in same format ...]

AUTHOR:
  NAME: Ashish Gayakwar
  TITLE: AI PRODUCT LEADER
  LINKEDIN: linkedin.com/in/ashishgayakwar
  INTRO: AI Product Leader working at the intersection of **artificial intelligence** and **real-world product execution** — building and scaling AI-powered products from zero to measurable impact.
  EXPERTISE: AI/ML Product Strategy, LLM Systems, Human-in-the-Loop Design, Retrieval-Augmented Generation, Cross-Functional Leadership, 0→1 Product Builds, Trust & Safety AI, Evaluation Frameworks
  BACKGROUND: I build and scale AI-powered products end-to-end — from identifying high-leverage opportunities through production deployment and measurable business outcomes. I translate complex AI and LLM concepts into clear, actionable product strategies that engineering and business teams can rally around.
```

---

## QUICK REFERENCE: Which Combination to Use

| Situation | Combine |
|-----------|---------|
| Need interactive web preview, export via browser print | PART 1 + PART 2A (React) + PART 3 |
| Need direct PDF file, no browser needed | PART 1 + PART 2B (ReportLab) + PART 3 |
| Need simplest approach, print from browser | PART 1 + PART 2C (HTML) + PART 3 |
| LinkedIn carousel images | PART 1 + PART 2C (HTML) + PART 3, then screenshot each page |

## TIPS FOR BEST RESULTS

1. **First run will be ~80% accurate.** Review and iterate on spacing, font weights, and color accuracy.
2. **Start with HTML/CSS (PART 2C)** — it's the simplest to debug and iterate on.
3. **ReportLab (PART 2B)** gives the most pixel-perfect PDF output but is hardest to tweak.
4. **React (PART 2A)** is best if you want to later build a dynamic tool that generates reports from a form/API.
5. **Always test print-to-PDF** after generating — screen rendering and print rendering differ.
6. **For new topics:** Only change PART 3. Parts 1 and 2 stay identical across all documents.
