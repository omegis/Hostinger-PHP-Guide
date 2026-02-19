# Frontend Design Guide
**Version:** 1.3.0
**Last Updated:** 2026-02-18
**Parent:** [Coding Standards Hub](08_CODING_STANDARDS.md) | **Part of:** PHP 8.4 on Hostinger Developer Manual

**This guide is MANDATORY.** Claude Code must apply these principles whenever generating any frontend interface — HTML pages, forms, dashboards, admin panels, landing pages, email templates, error pages, or UI components. Every user-facing interface deserves intentional design, not generic AI output.

---

## Table of Contents

1. [Design Thinking — Before Writing Any Frontend Code](#1-design-thinking--before-writing-any-frontend-code)
2. [Typography](#2-typography)
3. [Color and Theme](#3-color-and-theme)
4. [Motion and Micro-Interactions](#4-motion-and-micro-interactions)
5. [Spatial Composition and Layout](#5-spatial-composition-and-layout)
6. [Backgrounds and Visual Details](#6-backgrounds-and-visual-details)
7. [PHP-Specific Frontend Patterns](#7-php-specific-frontend-patterns)
8. [What to NEVER Do](#8-what-to-never-do)
9. [Integration Directive](#9-integration-directive)

---

## 1. Design Thinking — Before Writing Any Frontend Code

Before writing a single line of HTML/CSS, commit to a clear aesthetic direction:

1. **Purpose:** What problem does this interface solve? Who uses it?
2. **Tone:** Pick a bold direction — don't settle for "clean and modern" (that's code for generic). Choose from:
   - Brutally minimal — extreme restraint, surgical typography, monochrome
   - Maximalist — rich, layered, many textures and elements working together
   - Retro-futuristic — blending vintage and sci-fi aesthetics
   - Organic/natural — earthy tones, flowing shapes, warm textures
   - Luxury/refined — elegant typography, muted palettes, generous whitespace
   - Playful/toy-like — rounded shapes, bright colors, bouncy interactions
   - Editorial/magazine — strong grid, typographic hierarchy, dramatic imagery
   - Brutalist/raw — exposed structure, harsh contrasts, unconventional layouts
   - Art deco/geometric — bold geometry, metallic accents, symmetrical patterns
   - Industrial/utilitarian — exposed UI mechanics, monospaced fonts, functional beauty
3. **Constraints:** Framework requirements (vanilla, Tailwind, Bootstrap), performance targets, accessibility needs
4. **Differentiation:** What makes this UNFORGETTABLE? What will someone remember after leaving the page?

**CRITICAL:** Choose a direction and execute it with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

---

## 2. Typography

Typography is the single most impactful design decision. Get it right and the entire interface elevates.

**Rules:**
- **NEVER** default to generic fonts: Inter, Roboto, Arial, Helvetica, system-ui, sans-serif
- Choose distinctive, characterful fonts that match the aesthetic direction
- Pair a display font (headings) with a complementary body font (text)
- Use Google Fonts or self-hosted fonts — load only the weights you need
- Establish a clear typographic scale (e.g., 1.25 ratio: 16px, 20px, 25px, 31px, 39px)

**Example — PHP page with intentional typography:**

```php
<!-- In your HTML head -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">

<style>
:root {
    --font-display: 'Playfair Display', Georgia, serif;
    --font-body: 'Source Serif 4', 'Charter', serif;
    --scale-1: 1rem;      /* 16px */
    --scale-2: 1.25rem;   /* 20px */
    --scale-3: 1.563rem;  /* 25px */
    --scale-4: 1.953rem;  /* 31px */
    --scale-5: 2.441rem;  /* 39px */
}
h1, h2, h3 { font-family: var(--font-display); }
body { font-family: var(--font-body); font-size: var(--scale-1); line-height: 1.7; }
</style>
```

---

## 3. Color and Theme

**Rules:**
- Define ALL colors as CSS custom properties — no hardcoded hex values in component styles
- Choose a dominant color with sharp accents — avoid timid, evenly-distributed palettes
- Support dark mode from the start (use `prefers-color-scheme` media query)
- Test contrast ratios for accessibility (WCAG AA minimum: 4.5:1 for text)
- **NEVER** use cliched purple gradients on white backgrounds

**Example — Cohesive color system:**

```css
:root {
    /* Core palette */
    --color-ink: #1a1a2e;
    --color-paper: #faf8f5;
    --color-accent: #e63946;
    --color-accent-soft: #fde8ea;
    --color-muted: #6c757d;
    --color-border: #e0ddd8;

    /* Semantic tokens */
    --color-success: #2d6a4f;
    --color-warning: #e9c46a;
    --color-danger: #d62828;
    --color-info: #457b9d;
}

@media (prefers-color-scheme: dark) {
    :root {
        --color-ink: #e8e6e1;
        --color-paper: #16213e;
        --color-accent: #ff6b6b;
        --color-accent-soft: #2a1f3d;
        --color-border: #2a2a4a;
    }
}
```

---

## 4. Motion and Micro-Interactions

Purposeful animation creates delight. Random animation creates noise.

**Rules:**
- Focus on high-impact moments: page load reveals, scroll-triggered elements, hover states
- Use CSS-only animations for HTML/PHP pages (no JavaScript dependency for basic motion)
- Stagger entry animations with `animation-delay` for sequential reveals
- Keep durations short: 200-400ms for micro-interactions, 600-1000ms for reveals
- Use `prefers-reduced-motion` to respect user preferences
- **One orchestrated page load** with staggered reveals creates more delight than scattered micro-interactions

**Example — Staggered reveal on page load:**

```css
@keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.reveal {
    opacity: 0;
    animation: fadeSlideUp 0.6s ease-out forwards;
}
.reveal:nth-child(1) { animation-delay: 0.1s; }
.reveal:nth-child(2) { animation-delay: 0.2s; }
.reveal:nth-child(3) { animation-delay: 0.3s; }

@media (prefers-reduced-motion: reduce) {
    .reveal { animation: none; opacity: 1; }
}
```

---

## 5. Spatial Composition and Layout

**Rules:**
- Break out of predictable grid layouts — use asymmetry, overlap, diagonal flow
- Generous negative space OR controlled density — both work when intentional
- Use CSS Grid and Flexbox for layout — never tables (except for tabular data)
- Consider viewport-aware sizing: `clamp()`, `min()`, `max()` for responsive typography and spacing
- Use container queries where supported for component-level responsiveness

**Example — Grid-breaking hero layout:**

```css
.hero {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 0;
    min-height: 80vh;
    overflow: hidden;
}

.hero-content {
    padding: clamp(2rem, 5vw, 6rem);
    display: flex;
    flex-direction: column;
    justify-content: center;
    z-index: 2;
}

.hero-visual {
    position: relative;
    margin-left: -4rem;  /* Intentional overlap */
    clip-path: polygon(8% 0, 100% 0, 100% 100%, 0% 100%);
}
```

---

## 6. Backgrounds and Visual Details

Create atmosphere and depth — never default to flat solid colors.

**Techniques to use:**
- Gradient meshes for organic, flowing backgrounds
- Subtle noise/grain textures for warmth and tactility
- Geometric patterns (dots, lines, grids) for structure
- Layered transparencies for depth
- Dramatic shadows (`box-shadow` with large blur and colored tint)
- Decorative borders (double, dashed with custom colors, gradient borders)
- Blur effects (`backdrop-filter: blur()`) for glass-morphism

**Example — Textured background with grain:**

```css
.section-hero {
    background:
        url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E"),
        linear-gradient(135deg, var(--color-paper) 0%, #f0e6d3 50%, #e8dcc8 100%);
    position: relative;
}

/* Decorative accent line */
.section-hero::before {
    content: '';
    position: absolute;
    top: 0;
    left: 10%;
    right: 10%;
    height: 3px;
    background: linear-gradient(90deg, transparent, var(--color-accent), transparent);
}
```

---

## 7. PHP-Specific Frontend Patterns

Since Hostinger projects use server-rendered PHP (not SPAs), apply these patterns:

**Page template with design system:**

```php
<?php
/**
 * Page Template with Design System - Example
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

function renderPageHead(string $title, string $description = ''): void {
    ?>
    <!DOCTYPE html>
    <html lang="en" data-theme="light">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta name="description" content="<?= htmlspecialchars($description, ENT_QUOTES, 'UTF-8') ?>">
        <title><?= htmlspecialchars($title, ENT_QUOTES, 'UTF-8') ?></title>
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
        <link rel="stylesheet" href="/assets/css/design-system.css">
    </head>
    <body>
    <?php
}

function renderPageFoot(): void {
    ?>
    <script>
        // Theme toggle
        document.querySelector('[data-theme-toggle]')?.addEventListener('click', () => {
            const html = document.documentElement;
            const next = html.dataset.theme === 'dark' ? 'light' : 'dark';
            html.dataset.theme = next;
            localStorage.setItem('theme', next);
        });

        // Restore saved theme
        const saved = localStorage.getItem('theme');
        if (saved) document.documentElement.dataset.theme = saved;
    </script>
    </body>
    </html>
    <?php
}
```

**Component pattern — reusable card with intentional design:**

```php
<?php
function renderCard(string $title, string $body, string $accent = 'accent'): void {
    ?>
    <article class="card card--<?= htmlspecialchars($accent, ENT_QUOTES, 'UTF-8') ?> reveal">
        <div class="card__glow"></div>
        <h3 class="card__title"><?= htmlspecialchars($title, ENT_QUOTES, 'UTF-8') ?></h3>
        <p class="card__body"><?= htmlspecialchars($body, ENT_QUOTES, 'UTF-8') ?></p>
    </article>
    <?php
}
```

```css
.card {
    position: relative;
    padding: 2rem;
    border-radius: 12px;
    background: var(--color-paper);
    border: 1px solid var(--color-border);
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.08);
}

.card__glow {
    position: absolute;
    top: -50%;
    right: -50%;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle, var(--color-accent-soft) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.4s ease;
    pointer-events: none;
}

.card:hover .card__glow { opacity: 1; }
```

---

## 8. What to NEVER Do

| Anti-Pattern | Why It's Bad | Do This Instead |
|-------------|-------------|-----------------|
| `font-family: Arial, sans-serif` | Generic, characterless | Choose a distinctive Google Font that matches the aesthetic |
| Purple gradient on white background | Cliched "AI generated" look | Pick a unique palette that fits the project context |
| Identical card grid with drop shadows | Every AI output looks like this | Use varied layouts, asymmetry, unique hover effects |
| `border-radius: 8px` on everything | Lazy uniformity | Vary radii intentionally (sharp corners for authority, large for playful) |
| No animations or transitions | Static, lifeless pages | Add purposeful micro-interactions and page reveals |
| `color: #333; background: #fff` | The safest possible choice | Commit to a real palette with personality |
| Same design for every project | No context awareness | Each project gets its own aesthetic direction |

---

## 9. Integration Directive

**Claude Code MUST:**
1. Apply these frontend design principles to ALL user-facing HTML/CSS output in Hostinger PHP projects
2. Choose a distinctive aesthetic direction for each new project and maintain it consistently across all pages
3. Never produce generic, template-looking interfaces
4. When the `frontend-design` plugin is available, invoke it for enhanced design guidance
5. Ask the user about aesthetic preferences if not specified ("What visual direction do you prefer for this project?")
6. Treat frontend quality with the same rigor as backend security — mediocre design is a defect

> **Plugin setup:** Enable the `frontend-design` skill globally via `claude plugins install frontend-design` or add `"frontend-design@omegis": true` to your Claude Code settings.

---

**Navigation:**
- [Back to Hub: Coding Standards](08_CODING_STANDARDS.md)
- Previous: [Workflow & Rules](08C_WORKFLOW_AND_RULES.md)
- [Architecture Patterns](08A_ARCHITECTURE_PATTERNS.md)
- [Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md)
- [Return to CLAUDE.md](../CLAUDE.md)
