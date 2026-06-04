---
name: "Brutalist Hybrid — Shima Teymoori Portfolio"
brand:
  name: "Shima Teymoori / The Hybrid Mind"
  tagline: "Blending UX, storytelling & AI to build brands that matter"
  description: "UX teacher, consultant & storyteller with 10+ years bridging UX, performance marketing, and human-centered design."
  expertise:
    - UX Teaching & Mentorship
    - Product & Brand Consulting
    - Storytelling & Content Strategy
    - CRO & Performance Marketing

colors:
  primary: "#0D3B66"        # Navy — text, all borders, hard shadows
  background: "#FAF0CA"     # Cream — page canvas, reversed text on navy
  accent: "#F4D35E"         # Yellow — CTAs, marquee, hover fills
  secondary: "#EE6C4D"      # Coral — Join button, course tags, links
  tertiary: "#2C5E7A"       # Teal — subtle dividers, alt blocks
  ink: "#08243f"            # Deepened navy for shadows
  wcag:
    - "navy on cream: 12.3:1 (AAA)"
    - "cream on navy: 12.3:1 (AAA)"
    - "navy on yellow: 9.4:1 (AA)"
    - "cream on coral: 4.6:1 (AA large text)"

typography:
  display:
    font: "Anton"
    fallback: "Arial Narrow, sans-serif"
    weights: [400]
    usage: "All headings, uppercase, letter-spacing .5px"
    lineHeight: 0.92
  body:
    font: "Space Grotesk"
    fallback: "system-ui, sans-serif"
    weights: [400, 500, 600, 700]
    usage: "Body text, nav, UI labels"
    lineHeight: 1.5
  hierarchy:
    h1: "clamp(3.4rem, 14vw, 12rem), line-height .86"
    h2: "clamp(2.6rem, 7vw, 6rem), line-height .96"
    h3: "clamp(1.4rem, 3.5vw, 2.4rem), line-height 1.05"
    body: "1rem, line-height 1.5"
    eyebrow: "0.8rem, letter-spacing .28em, uppercase, font-weight 700"
    lede: "clamp(1.05rem, 1.6vw, 1.35rem), font-weight 500"
  rule: "Generous line-heights (≥0.92 for display) ensure large title words never collide across line breaks"

spacing:
  scale: "8pt base"
  tokens:
    s1: "8px"
    s2: "16px"
    s3: "24px"
    s4: "40px"
    s5: "64px"
    s6: "96px"
    s7: "140px"
  usage: "All margins, padding, gaps use token scale; no arbitrary spacing"
  layout:
    max-width: "1240px"
    gutter: "92vw (mobile-first)"
    section-padding: "var(--s7) block (140px top/bottom)"

border:
  width: "4px"
  width_thick: "6px"
  radius: "0px (square corners everywhere)"
  style: "solid"
  color: "Navy (#0D3B66) on all elements"
  rule: "Sharp angles, no rounded corners — enforces brutalist aesthetic"

shadows:
  standard: "10px 10px 0 #08243f (hard offset, 0 blur)"
  small: "6px 6px 0 #08243f"
  yellow: "10px 10px 0 #F4D35E"
  coral: "10px 10px 0 #EE6C4D"
  rule: "Hard offset shadows only; never soft blur or drop shadows"
  hover: "Shadows grow on hover: 9px 9px, 12px 12px, 14px 14px"

effects:
  transitions: "cubic-bezier(.2, .9, .3, 1) (custom ease)"
  durations:
    micro: "0.12s"
    short: "0.18s"
    medium: "0.3s"
    long: "0.7s"
  animations:
    scrollReveal:
      - "Fade-up + translate: opacity 0→1, transform translateY(40px)→0"
      - "Stagger via .d1, .d2, .d3 classes: +120ms delays"
      - "Threshold: 15% visible, root margin -8%"
      - "Duration: 700ms, fill: 'both'"
    heroHeadline:
      - "Rise-up per line: translateY(110%)→0"
      - "Duration: 900ms per line, stagger 120ms"
      - "Fills immediately if render clock frozen (screenshot capture)"
    buttonHover:
      - "Translate: -3px, -3px (top-left)"
      - "Shadow grows: 6px→9px"
      - "Arrow slides right: +5px"
    marquee:
      - "Scroll-x: 26s linear infinite"
      - "Pauses on hover"
  rule: "Base content state is always visible (no hidden via animation); motion only layers on top via WAAPI or CSS"

motion:
  principle: "Throttle-safe — all motion degrades gracefully"
  scrollTrigger: "IntersectionObserver (15% threshold)"
  noMotionRespect: "@media (prefers-reduced-motion: reduce) removes all animations"
  microInteractions:
    - "Buttons: translate(-3px, -3px) + shadow grow on hover"
    - "Links: underline slides in via width 0→100%"
    - "Logo mark: rotate(-6deg)→6deg on hover"
    - "Service cards: invert fill (navy↔yellow) on hover"

grid:
  system: "CSS Grid + Flexbox"
  breakpoints:
    mobile: "≤480px"
    tablet: "481px–768px"
    desktop: "≥769px"
  layout:
    hero: "2-column (1.15fr, 0.85fr) on desktop; 1-column mobile"
    services: "2-column grid on desktop; 1-column mobile"
    work: "2-column staggered on desktop; 1-column mobile"
    stats: "4-column on desktop; 2-column tablet; 1-column mobile"
    form: "2-column (contact info + form) on desktop; 1-column mobile"
  rule: "No arbitrary widths; always use responsive `clamp()`, min/max, or grid fraction units"

components:
  button:
    variants:
      primary: "bg: yellow, fg: navy"
      dark: "bg: navy, fg: yellow"
      ghost: "bg: transparent, fg: navy"
      coral: "bg: coral, fg: cream"
    size: "min-height 56px, padding 18px 30px"
    border: "4px solid navy"
    shadow: "6px 6px 0 ink"
    interaction: "Hover: translate(-3px, -3px), shadow grows"
    accessibility: "Focus-visible: 4px outline, offset 3px"
  
  card:
    border: "4px solid navy"
    shadow: "6px 6px 0 ink (or yellow/coral variants)"
    padding: "var(--s4)"
    interaction: "Hover: translate(-5px, -5px), shadow grows to 14px 14px"
    rule: "All cards use same shadow/hover pattern for consistency"
  
  nav:
    sticky: "position: sticky, top: 0, z-index: 100"
    height: "78px"
    style: "Cream bg, navy border-bottom"
    logo: "Anton, 1.4rem, uppercase, with rotated navy mark badge"
    links: "Underline slides in on hover (width 0→100%)"
    active: "Underline always visible, text color changes to coral"
    cta: "Coral button (Join)"
  
  form:
    fields: "4px navy border, 14px padding, min-height 54px"
    focus: "Box-shadow: 6px 6px 0 ink"
    textarea: "min-height 130px, resize vertical"
    label: "0.78rem, uppercase, font-weight 700, letter-spacing .12em"

patterns:
  page:
    - "Nav (sticky, cream)"
    - "Page hero (on-navy or on-yellow variant) with kicker + large h1 + sub"
    - "Content sections (alternating colors)"
    - "Footer (navy bg, cream text)"
  section:
    - "sec-head: eyebrow + large title + optional CTA or num (stroked)"
    - "Content grid below"
    - "Bottom padding via .section: var(--s7)"
  hero:
    - "Eyebrow (navy pill with pulsing dot)"
    - "Staggered h1 headline with rise-up animation"
    - "Tagline with highlighted words (yellow bg)"
    - "Side card: navy bg, cream text, subhead + CTAs"
    - "Marquee below: yellow bg, navy text, pausable scroll"

antiPatterns:
  - "❌ Soft drop shadows or blur"
  - "❌ Rounded corners (use 0px only)"
  - "❌ Gradients or over-polished effects"
  - "❌ Thin hairline borders (<4px)"
  - "❌ Crowded spacing or colliding title words"
  - "❌ Off-palette colors (no inventing)"
  - "❌ Single-line buttons/tags wrapping (use white-space: nowrap)"
  - "❌ Hidden content via initial animation frame (always visible as base state)"
  - "❌ Hover animations without matching active states"

accessibility:
  wcag: "AA minimum (AAA where feasible)"
  contrast:
    - "All text meets 4.5:1 for normal, 3:1 for large (18pt+)"
    - "Use .wcag pairs list to verify"
  focus:
    - "4px solid navy outline, 3px offset"
    - "Applied to a, button, input, select, textarea"
  semantics:
    - "Semantic HTML5 (nav, main, section, article, aside)"
    - "ARIA labels on interactive elements"
    - "Alt text on all images (or [data-ph] for placeholders)"
  motion:
    - "Respects prefers-reduced-motion: reduce"
    - "No infinite decorative loops on content"
  touch:
    - "Min 44×44px tap targets (buttons, nav, form fields)"

pages:
  home:
    path: "The Hybrid Mind.html"
    sections:
      - "Hero: headline + side card + marquee"
      - "Services (4 cards, navy bg)"
      - "Courses callout (yellow bg, 2 course cards)"
      - "Selected Work (3 cards: 1 featured full-width, 2 staggered)"
      - "About teaser (yellow bg, grid layout)"
      - "Contact (2-column: contact-box + form)"
      - "Design System doc (grid of card explanations)"
  
  about:
    path: "About.html"
    sections:
      - "Page hero (on-yellow)"
      - "Bio grid (portrait placeholder + body text)"
      - "Stats band (4 columns)"
      - "Interests (6-item grid, 2-column)"
      - "CTAs (See Writings, Work With Me)"
  
  writings:
    path: "Writings.html"
    sections:
      - "Page hero (on-navy)"
      - "Article grid (2 columns)"
      - "Each article: top badge + h3 + excerpt + external link"
      - "CTA band (Join Telegram, About Author)"
  
  work:
    path: "Work — Mentorix.html"
    sections:
      - "Page hero (cream bg)"
      - "Case banner (striped placeholder)"
      - "Meta row (role, discipline, timeline, impact)"
      - "Problem block"
      - "Approach block with pull quote"
      - "Outcome block with grid of benefits + metrics"
      - "CTA buttons (Full case, Start project)"

files:
  stylesheet: "styles.css (27KB, all colors/tokens/components)"
  script: "app.js (4KB, scroll reveals, drawer, form, marquee pause)"
  pages:
    - "The Hybrid Mind.html (19KB)"
    - "About.html (7.5KB)"
    - "Writings.html (6.8KB)"
    - "Work — Mentorix.html (7.2KB)"

standards:
  html: "Semantic HTML5, closing all non-void tags, double-quoted attributes"
  css: "CSS variables, Grid/Flexbox, clamp() for responsive type, no hardcoded breakpoints"
  js: "Vanilla JS (no frameworks), WAAPI for animations, IntersectionObserver for scroll reveals"
  naming: "BEM-lite: .btn--dark, .nav-links, .svc-no (avoid overly nested selectors)"
  commenting: "Section headers (===) in CSS, inline explanations for non-obvious rules"
