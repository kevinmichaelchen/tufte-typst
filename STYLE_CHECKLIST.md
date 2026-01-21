# Tufte-Thesis Style Regression Checklist

This checklist documents all styling decisions and fixes made to
`tufte-thesis.typ`. Use this to verify the template after any changes.

---

## Page Layout

- [ ] **Page size**: US Letter (8.5" x 11")
- [ ] **Left margin**: 1 inch
- [ ] **Right margin**: 3 inches (wide margin for sidenotes)
- [ ] **Top/bottom margins**: 1 inch each
- [ ] **Text width**: ~4.5 inches (page width minus margins)

## Typography

- [ ] **Body font**: New Computer Modern
- [ ] **Body size**: 10pt (classic thesis size, reduced from 11pt)
- [ ] **Line spacing (leading)**: 0.65em
- [ ] **Paragraph spacing**: 0.65em
- [ ] **First-line indent**: None (Tufte style)
- [ ] **Justification**: Full justification enabled

### Font Size Hierarchy

- [ ] **Body text**: 10pt
- [ ] **Level 1 headings**: 12pt (small caps, blue)
- [ ] **Level 2 headings**: 10pt (uppercase, blue)
- [ ] **Level 3 headings**: 10pt (italic)
- [ ] **Level 4 headings**: 9pt (bold, run-in)
- [ ] **Tables**: 9pt
- [ ] **Code blocks**: 8pt
- [ ] **Inline code**: 9pt
- [ ] **Sidenotes**: 8pt
- [ ] **Margin quotes**: 9pt
- [ ] **Captions**: 9pt

## Colors

- [ ] **thesis-blue**: `#4A6FA5` - Used for headings, chapter titles
- [ ] **thesis-maroon**: `#8B2332` - Used for links, list markers, sidenote
      numbers
- [ ] **thesis-gray**: `luma(120)` - Used for secondary text, rules, captions
- [ ] **thesis-light-gray**: `luma(245)` - Used for code block backgrounds

## Title Page

- [ ] **Title**: Blue, uppercase, tracked (0.05em), 24pt
- [ ] **Title hyphenation**: DISABLED (`hyphenate: false`)
- [ ] **Subtitle**: Gray, italic, 12pt
- [ ] **Decorative flourish**: Gray hedera (❧) at 24pt
- [ ] **Author**: 12pt regular
- [ ] **Date**: 11pt gray
- [ ] **Abstract**: Centered block at 80% width, 10pt

## Headings

- [ ] **All headings**: Hyphenation disabled
      (`show heading: set text(hyphenate: false)`)
- [ ] **Level 1 (Chapter)**: Small caps, blue, 14pt, tracked (0.1em), with
      pagebreak
- [ ] **Level 2 (Section)**: UPPERCASE, blue, 11pt, tracked (0.08em)
- [ ] **Level 3 (Subsection)**: Italic, regular weight, 11pt
- [ ] **Level 4+**: Bold run-in style, 10pt
- [ ] **Heading width**: Constrained to `100% - 2.5in` (stays out of margin)

## Sidenotes

- [ ] **Positioning**: Dynamic calculation using `here().position()`
- [ ] **Target X position**: 5.75in from page left edge
- [ ] **Gap from main text**: 0.25in (text ends at ~5.5in, sidenotes start at
      5.75in)
- [ ] **Width**: 1.6 inches
- [ ] **Font size**: 8pt
- [ ] **Color**: thesis-gray
- [ ] **Anchor number**: Superscript, maroon, bold, 8pt
- [ ] **Sidenote number**: Matches anchor, with 3pt horizontal space before text
- [ ] **NO CLIPPING**: Sidenotes must be fully visible in margin
- [ ] **NO OVERLAP**: Sidenotes must not touch or overlap main text

## Margin Quotes

- [ ] **Positioning**: Same dynamic calculation as sidenotes
- [ ] **Target X position**: 5.75in from page left edge
- [ ] **Gap from main text**: 0.25in (same as sidenotes)
- [ ] **Width**: 1.6 inches (same as sidenotes)
- [ ] **Font**: 9pt, italic, thesis-gray
- [ ] **Attribution**: Normal style (not italic), 8pt, preceded by em-dash
- [ ] **NO OVERLAP**: Must not touch or overlap main text

## Tables

- [ ] **Width**: Full text width (`100%`), NOT constrained
- [ ] **Font size**: 10pt
- [ ] **Hyphenation**: DISABLED (`hyphenate: false`) - prevents "Require-ments"
      breaks
- [ ] **Stroke**: None (borderless Tufte style)
- [ ] **Inset**: 8pt
- [ ] **Alignment**: Left

### Classic Table Helper

- [ ] **Top/bottom rules**: 0.8pt black
- [ ] **Header separator**: 0.5pt thesis-gray below header
- [ ] **Header text**: Bold, 10pt

## Code Blocks

- [ ] **Background**: thesis-light-gray
- [ ] **Inset**: 10pt
- [ ] **Radius**: 0pt (sharp corners)
- [ ] **Width**: Full text width (`100%`) - allows longer lines without wrapping
- [ ] **Font size**: 8pt (smaller for more content per line)

### Inline Code

- [ ] **Background**: thesis-light-gray
- [ ] **Inset**: 3pt horizontal, 0pt vertical
- [ ] **Outset**: 3pt vertical
- [ ] **Radius**: 2pt (slightly rounded)
- [ ] **Font size**: 9pt

## Lists

- [ ] **Bullet marker**: Maroon bullet (•)
- [ ] **Indent**: 1em
- [ ] **Body indent**: 0.5em
- [ ] **Enumerated lists**: Same indentation

## Links

- [ ] **Color**: thesis-maroon
- [ ] **No underline** (color only)

## Figures

- [ ] **Caption font**: 9pt, thesis-gray

## Table of Contents (Outline)

- [ ] **Indentation**: Auto
- [ ] **Fill**: Dotted leader with 4pt spacing
- [ ] **Level 1**: Small caps, blue, with 0.6em spacing above
- [ ] **Level 2**: Normal text, 1.5em left indent
- [ ] **Level 3**: 10pt text, 3em left indent

## Page Numbers & Headers

- [ ] **Page numbering**: Arabic numerals
- [ ] **Number position**: Right-aligned, bottom
- [ ] **Running header**: Title in italic, 9pt gray, right-aligned
- [ ] **Header starts**: Page 2 (not on title page)

## Special Pages

### Part Pages

- [ ] **Leading pagebreak**: `weak: true` (no blank page before)
- [ ] **Trailing pagebreak**: NONE (removed to prevent blank pages)
- [ ] **Part number**: Roman numerals (I, II, III...)
- [ ] **Part title**: Blue, uppercase, tracked (0.15em), 12pt
- [ ] **Vertical centering**: `v(1fr)` above and below

### Epigraph Pages

- [ ] **Leading pagebreak**: `weak: true`
- [ ] **Trailing pagebreak**: NONE
- [ ] **Quote width**: 70% centered
- [ ] **Quote style**: Italic, 11pt
- [ ] **Attribution**: Regular, 10pt with em-dash

### Dedication Pages

- [ ] **Leading pagebreak**: `weak: true`
- [ ] **Trailing pagebreak**: NONE
- [ ] **Style**: Italic, 11pt, centered
- [ ] **Vertical position**: Upper third of page

### Colophon

- [ ] **Header**: "COLOPHON" in maroon, tracked, uppercase
- [ ] **Font size**: 10pt for body
- [ ] **Position**: Bottom of final page

## Chapter Headings (Manual)

- [ ] **Large number**: 72pt, light gray (40% lighter), regular weight
- [ ] **Title**: 18pt, italic, regular weight
- [ ] **Rule**: 0.5pt thesis-gray below title
- [ ] **Width**: Constrained to `100% - 2.5in`

## Utility Functions

### Horizontal Rule (`hrule`)

- [ ] **Width**: `100% - 2.5in`
- [ ] **Stroke**: 0.5pt thesis-gray
- [ ] **Spacing**: 0.5em above and below

---

## Visual Regression Tests

Run `python preview.py` and verify these pages:

### Page 1 (Title)

- [ ] Title not hyphenated
- [ ] Centered layout
- [ ] Abstract at bottom

### Page 2-3 (TOC)

- [ ] Entries properly indented
- [ ] Dotted leaders align
- [ ] Page numbers right-aligned
- [ ] Level 1 in small caps blue

### Page 4 (Part I)

- [ ] NO blank page before Part page
- [ ] "Part I" centered
- [ ] Title in blue uppercase

### Page 5+ (Content)

- [ ] Sidenotes visible in right margin
- [ ] Margin quotes properly positioned
- [ ] Tables full width, no hyphenation
- [ ] Code blocks not soft-wrapping normal lines
- [ ] Headings not hyphenated

---

## Critical Spacing Relationships

These measurements are interdependent. Changing one may break others
(whack-a-mole effect).

### Horizontal Layout (must sum correctly)

```
Page width:     8.5in
Left margin:    1.0in
Text width:     4.5in (page - left - right margins)
Gap to margin:  0.25in
Sidenote start: 5.75in from left (1.0 + 4.5 + 0.25)
Sidenote width: 1.6in
Right edge:     7.35in (5.75 + 1.6)
Right margin:   3.0in (starts at 5.5in)
Page right:     8.5in
```

### Key Spacing Constraints

- [ ] **Text-to-margin gap**: 0.25in (comfortable breathing room)
- [ ] **Sidenote position**: Must be AFTER text column ends
- [ ] **Sidenote + width**: Must fit within right margin (not overflow page)
- [ ] **Code blocks**: Full width but still within text column
- [ ] **Tables**: Full width but still within text column
- [ ] **Headings**: Constrained to `100% - 2.5in` to stay out of margin

### Vertical Spacing

- [ ] **Line spacing**: 0.65em (tight but readable)
- [ ] **Paragraph spacing**: 0.65em
- [ ] **Section gaps**: 1.2em before level 2, 0.8em before level 3
- [ ] **Part page centering**: `v(1fr)` above and below content

### What Breaks What

| If you change...    | Watch out for...                       |
| ------------------- | -------------------------------------- |
| Left margin         | Text width, sidenote position          |
| Right margin        | Text width, sidenote overflow          |
| Text width          | Sidenote position, code/table overflow |
| Sidenote target-x   | Gap to text, overflow right edge       |
| Sidenote width      | Overflow right edge                    |
| Body font size      | Page count, heading proportions        |
| Code font size      | Line wrapping in code blocks           |
| Code block width    | Content overflow into margin           |
| Heading constraints | Heading overflow into margin           |

---

## Content Standards

- [ ] **Acronyms**: Spell out on first use with abbreviation in parentheses
  - Example: "Optimistic Concurrency Control (OCC)"
  - Subsequent uses can use acronym only
- [ ] **Glossary**: All acronyms should have entries in the Glossary section

---

## Common Regressions to Watch For

1. **Sidenotes clipped or invisible** - Check `target-x` calculation
2. **Sidenotes overlapping text** - Check gap calculation (text ends at ~5.5in)
3. **Sidenotes overflowing page** - Check sidenote width + position < 8.5in
4. **Blank pages appearing** - Check pagebreak `weak: true` settings
5. **Tables too narrow** - Check table width is `100%`
6. **Code wrapping ugly** - Check code block width and font size
7. **Hyphenation in headings** - Check
   `show heading: set text(hyphenate: false)`
8. **Title hyphenated** - Check title text has `hyphenate: false`
9. **TOC entries on same line** - Check entries wrapped in `block[]`
10. **Content bleeding into margin** - Check width constraints include `- 2.5in`
