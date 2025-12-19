# Site Design Process

## Overview

This document outlines our systematic approach to exploring website designs for Grace Berman. We use a **permutation system** combining design aesthetics with content directions to generate multiple complete site prototypes.

---

## The Permutation Model

```
DESIGN DIRECTION × CONTENT DIRECTION = COMPLETE SITE
```

Each complete site is a unique combination of:
- **Design Direction:** Visual aesthetic, colors, typography, layout patterns
- **Content Direction:** Structure, tone, what's emphasized, how content is organized

### Example Permutations:

| Site | Design | Content | Result |
|------|--------|---------|--------|
| site-4 | Arctic Studio | Personal Voice | Clean Scandinavian writer's blog |
| site-5 | Ink & Signal | Thought Leader | Bold editorial expert positioning |
| site-6 | Sage Garden | Resource Hub | Calm, organized help center |
| site-7 | Bright Line | Newsletter-First | Minimal Substack-style landing |

---

## Current Design Directions

Reference: `DESIGN_DIRECTIONS.md`

1. **Arctic Studio** - Scandinavian cool, sky blue + coral, Satoshi + Inter
2. **Ink & Signal** - High-contrast, cyan + rose, Space Grotesk + DM Sans
3. **Sage Garden** - Cool sage green, calm, General Sans + Source Sans 3
4. **Bright Line** - Monochrome + violet, Clash Display + Inter
5. **Soft Contrast** - Blue + pink, Plus Jakarta Sans + Inter

---

## Current Content Directions

Reference: `CONTENT_DIRECTIONS.md`

- **A: Personal Voice** - Writer's blog, essays, intimate
- **B: Resource Hub** - Audience paths, utility-first
- **C: Thought Leader** - Expert positioning, credentials
- **D: Newsletter-First** - Subscription-focused landing
- **E: Portfolio of Impact** - Projects and achievements

---

## How to Create a New Design Direction

When adding a new design direction, document:

### 1. Concept (1-2 sentences)
What is the overall aesthetic? What does it feel like?

### 2. Palette (6-8 colors)
```
--white: #ffffff
--background: [subtle background]
--text: [body text]
--heading: [headline color]
--primary: [main accent]
--secondary: [second accent]
--muted: [subdued elements]
```

### 3. Typography
- Headlines: [Font name] (why it works)
- Body: [Font name] (why it works)

### 4. Characteristics (5-7 bullet points)
- Layout patterns
- Border/shadow treatment
- Spacing philosophy
- Interactive states
- Signature elements

### 5. Mood (1 sentence comparison)
"Like [reference] meets [reference]"

### 6. Avoid
What this direction should NOT look like

---

## How to Create a New Content Direction

When adding a new content direction, document:

### 1. Concept (1-2 sentences)
What is this website fundamentally about?

### 2. Primary Question
The one question this site answers for visitors

### 3. Structure
- Homepage: [what appears]
- Page 2: [purpose]
- Page 3: [purpose]
- etc.

### 4. Content Priorities (ranked list)
What gets the most prominence?

### 5. Voice
First/second/third person? Tone descriptors.

### 6. Navigation
The main nav items

### 7. Best For
What goals/outcomes this direction serves

### 8. Risks
What might not work about this approach

---

## Site Generation Process

### Step 1: Select Combination
Choose one design direction + one content direction

### Step 2: Create Brief
Write a specific brief that merges the two:

```markdown
## Site Brief: [site-X]

**Design Direction:** [Name]
**Content Direction:** [Name]

**Palette:**
[Copy from design direction]

**Typography:**
[Copy from design direction]

**Structure:**
[Copy from content direction]

**Voice:**
[Copy from content direction]

**Pages to Create:**
1. index.html - [specific description]
2. [page].html - [specific description]
3. [page].html - [specific description]
4. [page].html - [specific description]

**Key Elements:**
- [Specific feature from design]
- [Specific content element]
- [Unique combination element]
```

### Step 3: Generate Site
Use frontend-design skill with the brief. The agent MUST:
1. Read this process document
2. Read the specific brief
3. Read DESIGN_DIRECTIONS.md for aesthetic details
4. Read CONTENT_DIRECTIONS.md for structural details
5. Create all specified pages
6. Maintain consistency across pages

### Step 4: Review
Evaluate the generated site against:
- Does it feel like Grace?
- Is it visually distinctive?
- Is the content structure clear?
- Would target audiences find it useful?

### Step 5: Iterate or Pivot
- If close: refine within same combination
- If off: try different combination
- If aesthetic wrong: try different design direction
- If structure wrong: try different content direction

---

## File Organization

```
site-samples/
├── DESIGN_DIRECTIONS.md      # All design aesthetics
├── CONTENT_DIRECTIONS.md     # All content structures
├── NEW_SITE_DESIGN.md        # This process document
├── briefs/                   # Individual site briefs
│   ├── site-4-brief.md
│   ├── site-5-brief.md
│   └── ...
├── site-1/                   # Generated sites
├── site-2/
├── site-3/
├── site-4/
└── ...
```

---

## Parallel Generation

Multiple sites can be generated simultaneously:

```
Agent 1: site-4 (Arctic Studio × Personal Voice)
Agent 2: site-5 (Ink & Signal × Thought Leader)
Agent 3: site-6 (Bright Line × Newsletter-First)
```

Each agent receives:
1. This process document
2. DESIGN_DIRECTIONS.md
3. CONTENT_DIRECTIONS.md
4. Its specific brief from briefs/

---

## Quality Checklist for Generated Sites

### Design
- [ ] Colors match direction palette exactly
- [ ] Typography uses specified fonts
- [ ] No beige/tan/cream colors
- [ ] No serif fonts (unless explicitly specified)
- [ ] Consistent spacing and layout patterns
- [ ] Responsive (mobile-first)
- [ ] Distinctive, not generic

### Content
- [ ] Structure matches content direction
- [ ] Voice is consistent throughout
- [ ] Navigation reflects direction priorities
- [ ] Key content elements are present
- [ ] Appropriate for Grace's brand

### Technical
- [ ] Valid HTML
- [ ] CSS variables for colors
- [ ] Google Fonts properly loaded
- [ ] Hover states on interactive elements
- [ ] Accessible contrast ratios

---

## Starting Fresh

To add entirely new directions:

1. **New Design Direction:**
   - Study references outside current options
   - Document in DESIGN_DIRECTIONS.md using template above
   - Focus on what makes it DIFFERENT from existing options

2. **New Content Direction:**
   - Consider a different "primary question"
   - Document in CONTENT_DIRECTIONS.md using template above
   - Think about different conversion goals

3. **Generate Brief:**
   - Combine new direction with existing one, or
   - Combine two new directions

---

## Reference: Grace's Actual Content

When generating, remember Grace has:

**Writing:**
- Blog posts on back-to-school anxiety, ADHD time management
- AI ethics articles for ADAA and IOCDF
- LinkedIn posts (22+) on various topics

**Media:**
- Podcast appearances on social media and teens
- Conference presentations (Latin America OCD Congress)

**Programs:**
- DBT in Schools (co-developed)
- Free parent webinars (ADHD, anxiety)
- School consultation services

**Credentials:**
- LCSW at The Ross Center
- Co-Director of Community Education
- Columbia University adjunct faculty
- ADAA subject matter expert

**Topics:**
- Child/adolescent anxiety and OCD
- Social media and mental health
- Screen time and digital wellness
- AI ethics in clinical practice
- DBT for adolescents
- Parent education

---

## Ready to Generate

When ready to create sites in parallel:

1. Create briefs in `briefs/` directory
2. Launch multiple agents with frontend-design skill
3. Each agent reads its brief + reference docs
4. Review generated sites
5. Iterate based on feedback
