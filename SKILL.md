---
name: ieee-presentations
description: "Use this skill whenever the user asks to create an IEEE-styled presentation, slide deck, talk, report, or document. Triggers include: any mention of 'IEEE presentation', 'IEEE slides', 'IEEE deck', 'IEEE talk', 'IEEE template', 'IEEE report', 'IEEE document', 'IEEE white paper', 'talk for IEEE', 'Computer Society presentation', 'AI Talk Series', or when the user references their IEEE template and wants slides or documents created. Also trigger when the user asks to create slides or reports for IEEE conferences, IEEE workshops, IEEE chapters, IEEE student branches, or any IEEE-related event. This skill provides custom IEEE templates (.pptx and .docx) with official IEEE branding, logos, and design guidelines. Always use this skill BEFORE the general pptx or docx skill when IEEE is mentioned."
---

# IEEE Presentations Skill

Create professional IEEE-branded presentations and documents using official templates.

## Template Selection

| Context | Template |
|---------|----------|
| CS chapter talks, AI Talk Series | `assets/templates/ieee-cs-talk.pptx` |
| Corporate / professional talks | `assets/templates/ieee-corporate-clean.pptx` |
| Chapter/society branded (sub-brand logo) | `assets/templates/ieee-subbrand.pptx` |
| Events, conferences, workshops | `assets/templates/ieee-events-multicolor.pptx` |
| Reports, white papers, technical docs | `assets/templates/ieee-report-letter.docx` |

**Selection logic:** Chapter/society mention → subbrand. Event/conference → multicolor. Clean/corporate → corporate-clean. AI Talk Series or CS-specific → cs-talk. Report/document → report-letter. Default → cs-talk.

## Workflow

### Step 1: Copy template
```bash
cp <skill-path>/assets/templates/<chosen-template> /home/claude/ieee-base.pptx
```

### Step 2: Read the pptx skill
```
view /mnt/skills/public/pptx/SKILL.md
```
Then follow `/mnt/skills/public/pptx/editing.md` for the unpack/edit/pack workflow.

### Step 3: Plan slide structure
Map content to layouts. **Vary layouts** — don't repeat the same one:

| Content Type | Layout |
|---|---|
| Opening/title | Title Slide — gradient bg, title, subtitle, speaker |
| Speaker bio | Bio slide — white bg, credentials, photo placeholder |
| Agenda/overview | 3-pillar layout — title + 3 equal boxes |
| Concepts/definitions | Feature card — title + icon + description in blue box |
| Tools/technologies | Logo grid — title + grid of logos/icons |
| Architecture/flow | Title Only layout — title + custom diagram |
| Code/demo | Screenshot slide — title + code block |
| Comparison | Two-column — side-by-side |
| Math/formulas | Formula slide — equations in white on dark |
| Case study | Content box — title + description in blue rounded box |
| Key takeaways | Pillar layout with summary points |
| Q&A / closing | Title Slide variant — "Questions?" + contact info |

### Step 4: Build
Follow the pptx editing workflow: analyze with `thumbnail.py`, unpack, delete/duplicate slides with `add_slide.py`, edit XML, clean with `clean.py`, pack with `pack.py`.

### Step 5: Add logos if needed
Logos available at `<skill-path>/assets/logos/`:
- `IEEE_MB_tag_black_RGB_150ppi.png` — for light backgrounds
- `IEEE_MB_tag_blue_RGB_150ppi.png` — for light backgrounds (primary)
- `IEEE_MB_tag_white_RGB_150ppi.png` — for dark/gradient backgrounds

## Design Rules (ALWAYS enforce)

1. **IEEE logo in top-right** on every slide — never remove it
2. **Geometric gradient background** is the visual identity — keep it
3. **Dark blue boxes** (#1F497D) for content on gradient backgrounds
4. **White text** on dark/gradient backgrounds; dark text only on white cards
5. **Replace sponsor logo** (top-left) with relevant sponsor, or remove if none
6. **Title slides**: bold 28-36pt; body text: 14-18pt
7. **Breathing room** — don't overcrowd; 0.5" minimum margins
8. **No plain text on gradient** — always wrap in a dark blue or white box
9. **Vary layouts** — mix pillars, grids, cards, diagrams, and text

## IEEE Brand Reference

### Colors
| Name | Hex | Usage |
|------|-----|-------|
| IEEE Blue | `#006699` | Primary brand, headers, CTAs |
| IEEE Dark Blue | `#002855` | Backgrounds, footers |
| Light Blue | `#0099CC` | Accents, links |
| Teal | `#00B5AD` | Data viz, highlights |
| Gray | `#6D6E71` | Body text |
| Light Gray | `#D1D3D4` | Borders, dividers |
| Content Box Navy | `#1F497D` | Dark blue content boxes |

### Typography
- **Primary**: Arial family (Arial, Arial Bold, Arial Narrow)
- **Secondary**: Georgia (serif, formal docs)
- Slide title: Arial Bold 28-36pt | Subtitle: Arial 20-24pt | Body: Arial 14-18pt | Caption: Arial 10-12pt

### Logo Rules
- White variant on dark/gradient backgrounds (most slides)
- Blue variant on light backgrounds
- Never alter, distort, or recolor the logo
- Maintain clear space around logo (min = kite height)
- IEEE tagline ("Advancing Technology for Humanity") on closing slides when appropriate

## Template Details

### ieee-cs-talk.pptx (19 slides, 16:9)
- Gradient triangular/geometric background in purple, blue, coral, orange
- Header bar with sponsor logo (left) and IEEE CS badge (right)
- Content in rounded-corner dark blue boxes with white text
- Layouts: Title Slide, Title and Content, Section Header, Two Content, Comparison, Title Only, Blank, Content with Caption, Picture with Caption

### ieee-corporate-clean.pptx (3 slides)
- Light/white bg with hexagonal network graphic
- IEEE Blue (#006699) header bar, teal accent line at top
- Blue footer bar with "www.ieee.org" and IEEE logo
- Slides: Title, Divider, Content

### ieee-subbrand.pptx (5 slides)
- Dark blue (#002855) header with circuit board pattern
- IEEE logo + tagline top-right, sub-brand placeholder top-left
- Slides: Cover, Title, Divider, Content, Blank

### ieee-events-multicolor.pptx (16 slides, 4 themes)
4 color themes, each with 4 slide types (title, divider, content+image, content+text):
- **Theme 1 (slides 1-4)**: Red/magenta geometric
- **Theme 2 (slides 5-8)**: Teal/blue particle effects
- **Theme 3 (slides 9-12)**: Dark blue/green circuit board
- **Theme 4 (slides 13-16)**: Green circuit board

Pick one theme consistently, or mix. All include IEEE logo + sub-brand placeholder.

### ieee-report-letter.docx
- Cover page → TOC → Section pages → Content
- Heading styles: H1 = blue bar white text, H2 = bold, H3 = italic
- For reports: read `/mnt/skills/public/docx/SKILL.md` and use docx editing workflow

## QA Checklist
- [ ] IEEE logo visible on every slide
- [ ] Gradient background consistent across slides
- [ ] No leftover template content
- [ ] Speaker name and title updated
- [ ] Sponsor logo updated or removed
- [ ] Text readable (enclosed in colored boxes on gradients)
- [ ] Slide count matches request
- [ ] Layouts varied across slides
