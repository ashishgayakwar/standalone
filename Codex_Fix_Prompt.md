# Fix List: Match GPT-5.4 Report to Original Figma Design

Use this as a follow-up prompt to Codex after the first generation. 
Feed this alongside the original 05__AI_Fintech_Updated.pdf as visual reference.

---

## CODEX PROMPT:

```
I have an HTML report (gpt54_report.html) that needs visual fixes to match 
my original Figma design. I'm attaching the reference PDF (05__AI_Fintech_Updated.pdf).
Fix ALL of the following issues:


═══════════════════════════════════════
COVER PAGE (Page 1) — FIXES NEEDED
═══════════════════════════════════════

1. LEFT PAGE ACCENT STRIP: Missing entirely. The original has a very subtle 
   blue/lavender gradient strip (3-4px wide) running along the entire left 
   edge of EVERY page. Add this to all pages.

2. CONTENT FRAME BORDER: The original has a dark navy border/frame around 
   the main content area (inside the page margins). The generated version 
   is missing this. It's a thin ~2px dark navy (#1B2541) border creating 
   a rectangular frame around the content zone.

3. CORNER BRACKETS: The L-shaped corner brackets exist but are too thin 
   and too close to the frame edge. They should be more visible — slightly 
   thicker lines (~1.5px) with arms ~40px long, inset ~20-30px from the 
   frame corners.

4. TITLE POSITIONING: Title block sits too low. In the original, the title 
   is roughly at 60% down the page (not at the very bottom). Move it up 
   slightly so there's balanced whitespace below.

5. CATEGORY LABEL LINES: The horizontal accent lines flanking 
   "AI MODEL DEEP DIVE" are too faint. Make them slightly more visible — 
   ~1px solid, muted gray (#B0B8C4), ~50px long on each side.

6. COMPANY PILLS: Look correct but need slightly more horizontal padding 
   inside each pill (increase to ~24px horizontal).


═══════════════════════════════════════
EXECUTIVE OVERVIEW (Page 2) — FIXES NEEDED
═══════════════════════════════════════

7. TITLE BLOCK COLORS WRONG: In the original, the page title Line 1 is 
   DARK NAVY (#1B2541) and Line 2 is LIGHTER blue-gray (#6B8299). 
   The generated version has both lines too similar or reversed. 
   Fix: "The Unified Intelligence Engine" = dark navy bold, 
   "Behind GPT-5.4" = lighter blue-gray.

8. PROBLEM BLOCK: The original has a subtle warm-toned LEFT BORDER 
   (3-4px, coral/orange ~#F5A882) on the problem card. The generated 
   version uses a simple left bracket line instead. Replace with the 
   proper left border accent.

9. "THE PROBLEM" LABEL: Should be in CORAL-RED (#E8453C), not just dark 
   text. This label is distinctively red in the original.

10. WHAT AI DETERMINES + SCALE & IMPACT: These should be inside a SINGLE 
    card container with light gray background (#F7F8FA). Currently they 
    look like two separate floating sections. Wrap them together in one 
    card, with "WHAT AI DETERMINES" on the left and "SCALE & IMPACT" 
    (dark navy background box) on the right.

11. SCALE & IMPACT BOX: Background should be DARK NAVY (#1B2541) with 
    WHITE text. Check that the background is truly dark — the original 
    has very high contrast here.

12. SYSTEMS OVERVIEW CARDS: The 5 numbered cards should NOT have an 
    outer container/background. In the original, they sit directly on 
    the white page. Remove any gray background wrapper around these cards.

13. COMPANY CAPABILITY CARDS (PLATFORM SURFACES): These need subtle 
    borders (1px #E8ECF0). The current cards may be too flat/borderless.

14. BOTTOM CALLOUT: The callout box at the bottom needs:
    - Warm background tint (#FFFBF7)
    - LEFT BORDER: 4px solid coral/orange (#E8853C)
    - The text is overlapping the footer in the current output. 
      Fix the spacing so callout sits ABOVE the footer with ~20px gap.
    - "Performance Snapshot:" should be BOLD at the start.

15. FOOTER OVERLAPPING: The footer text and page number are overlapping 
    with the callout content. Fix z-index/positioning so the footer sits 
    clearly below all content with the divider line separating them.


═══════════════════════════════════════
SYSTEM DETAIL PAGES (Pages 3-7) — FIXES NEEDED
═══════════════════════════════════════

16. SECTION LABEL PILL: "SYSTEM 01" pill is correct, but it should also 
    include the system name: "SYSTEM 01 — THINKING & REASONING" 
    (matching the original format "SYSTEM 01 — FRAUD DETECTION").

17. TITLE SUBTITLE LINE WRAPPING: The subtitle "Visible Planning with 
    Mid-Response Steering" is wrapping to 3 lines in the generated version 
    but should be 1-2 lines max. Increase the title font size reduction 
    or ensure the subtitle stays on fewer lines.

18. HOW IT WORKS CONTAINER: The step cards need an OUTER CONTAINER card 
    with light gray background (#F7F8FA). Currently the "HOW IT WORKS" 
    header pill is full-width dark bar spanning the page — it should be 
    a compact pill (same as Section Label Pill style) sitting above the 
    gray container card.

19. STEP CARDS BACKGROUND: Individual step cards inside the container 
    should be WHITE (#FFFFFF) with rounded corners. The container is 
    gray, the cards inside are white. Check this contrast.

20. DATA REQUIRED + DECISION LOGIC LAYOUT: 
    - The Data Required grid and Decision Logic box should be in a 
      TWO-COLUMN layout (left ~60%, right ~40%)
    - They should be at the SAME vertical level (tops aligned)
    - Data Required: inside a light gray card (#F7F8FA)
    - Decision Logic: dark navy (#1B2541) background, white text
    - Currently the Decision Logic box may be too tall/short — 
      it should roughly match the Data Required grid height

21. NORTH STAR TABLE HEADER: The dark navy header should have ROUNDED 
    TOP CORNERS matching the card radius. Currently it may have sharp 
    corners on top.

22. "GUARDRAIL" LABELS: Should be AMBER-ORANGE (#E8853C), not red. 
    Check the color — in the original they are distinctly orange, 
    not the same coral-red as problem tags.

23. WARNING CARDS: The small warning cards at the bottom of tradeoffs:
    - Background should be light SALMON/CORAL tint (#FFF5F5)
    - Titles should be BOLD CORAL-RED, ITALIC style
    - They should be in a HORIZONTAL row (2 or 3 across)
    - Currently some pages show 3 warnings but text is overflowing/
      getting cut off. Ensure text fits within cards.

24. BOTTOM CALLOUT: Missing on some system detail pages, or overlapping 
    with footer. Every system detail page should have a bottom callout 
    box with the warm background and left orange border.

25. CONTENT OVERFLOW: Pages 3 and 4 have content running into the 
    footer area. All content must fit within the page bounds. 
    If necessary, reduce font sizes by 1pt across body text, 
    or reduce padding by 2-4px on cards to make everything fit.


═══════════════════════════════════════
AUTHOR PAGE (Page 8) — FIXES NEEDED
═══════════════════════════════════════

26. TITLE FORMAT: Should say "Written & Designed by" on Line 1 (dark navy) 
    and "Ashish Gayakwar" on Line 2 (accent blue #4A7BF7). Currently says 
    "About the Author" which is less polished than the original.

27. AUTHOR INTRO CARD: The intro text card exists but needs the proper 
    light gray background (#F7F8FA) with rounded corners.

28. PROFILE BLOCK: Needs the subtle LEFT BRACKET DECORATION — a thin 
    curved or L-shaped line framing the left column. This is a distinctive 
    design element in the original.

29. AVATAR: The gray circle placeholder is fine, but should be slightly 
    larger (~130-140px diameter) and better centered in the left column.


═══════════════════════════════════════
GLOBAL FIXES (All Pages)
═══════════════════════════════════════

30. LEFT PAGE ACCENT: Add the subtle blue/lavender gradient strip (3-4px) 
    on the left edge of EVERY page.

31. FONT FAMILY — USE LEXEND: Replace ALL fonts with the Lexend font family 
    from Google Fonts. Import it via:
    <link href="https://fonts.googleapis.com/css2?family=Lexend:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    
    Apply Lexend everywhere:
    - Page titles: Lexend 800-900 weight (ExtraBold/Black)
    - Section headers (THE PROBLEM, DATA REQUIRED, etc.): Lexend 700 weight
    - Card titles: Lexend 600-700 weight  
    - Body text: Lexend 400 weight
    - Footer: Lexend 400 weight
    - Pills and tags: Lexend 500-600 weight
    
    Lexend has a naturally wide, clean look that matches the original 
    Figma design. Do NOT use Inter, DM Sans, or any other font. 
    Lexend only, across the entire document.

32. FONT WEIGHT CONTRAST: The original uses very heavy/black weight for 
    main titles and clear weight differences between bold labels and 
    regular body text. Increase the contrast — titles should feel 
    EXTRA-BOLD (800-900 weight), not just bold (700).

33. CARD BORDER-RADIUS CONSISTENCY: Every single card, pill, and box 
    should use consistent 12px border-radius. Check for any cards 
    with sharp corners.

34. SECTION HEADER LETTER-SPACING: Headers like "THE PROBLEM", 
    "DATA REQUIRED", "WHAT AI DETERMINES" should have wider 
    letter-spacing (2-3px tracking). Currently they may look too tight 
    compared to the original.

35. PAGE BREAK CLEANLINESS: Ensure no content bleeds across page breaks. 
    Each page should be self-contained within its A4 boundary.


Apply all fixes and regenerate gpt54_report.html.
```
