# Presentation design brief

The fixed visual spec for every Reveal.js deck Apex builds. Decks are single-file HTML artifacts: all CSS goes in one `<style>` block in the `<head>`. Follow it exactly: do not improvise fonts, palette or layout rules.

**Tone:** Dark editorial intelligence briefing — refined, atmospheric, memorable. Not generic SaaS dark mode.

---

## Aesthetic

- Dark editorial intelligence briefing for a knowledgeable audience
- Atmosphere via grain/noise overlay, subtle gradient mesh, layered depth
- Never a flat single hex background alone — always texture, gradient, or layered surfaces
- Decorative editorial details: accent lines, corner marks, styled slide numbers

---

## Typography

Load via a Google Fonts `<link>` in the `<head>`. Always give fallbacks (`Fraunces, Georgia, serif` · `"DM Sans", "Helvetica Neue", sans-serif` · `"IBM Plex Mono", Menlo, monospace`), in case the artifact viewer blocks font loading:

| Role | Font | Usage |
|---|---|---|
| Display | **Fraunces** | Titles, hero type, section dividers |
| Body | **DM Sans** | Bullets, body copy, callouts |
| Mono | **IBM Plex Mono** | Inline code, model IDs |

**Banned fonts:** Inter, Roboto, Arial, system-ui, Space Grotesk, Segoe UI

Example Google Fonts link:
```
https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;0,9..144,700;1,9..144,400&family=IBM+Plex+Mono:wght@400;500&display=swap
```

---

## Projection typography

**Goal:** Readable from the back of a room at 1920×1080. Optimise for projection, not laptop arm's length.

**Root scale (required first typography rules in the `<style>` block):**
```css
html {
  font-size: 16px;   /* 1rem = 16px */
}

.reveal {
  font-size: 1rem;
}
```

**Unit rule:** Size all on-slide text with **`rem`** against the 16px root. Example: `2.25rem` = 36px — readable at projection distance. Do not use small fractional rems (e.g. `0.85rem` = 13.6px) for body text or bullets.

**Minimum size floor:** No on-slide readable text below **`1.875rem`** (30px). Sources/links minimum **`1.7rem`** (27px).

**Type scale (all `rem`, 1rem = 16px):**

| Element | Size | Computed |
|---|---|---|
| Hero `h1` | `8.4rem` | ~134px |
| Divider text | `7.4rem` | ~118px |
| Slide `h2` | `4.2rem` | ~67px |
| Impact quote | `3.5rem` | ~56px |
| Body / bullets | `2.25rem` | ~36px — default for all list items |
| Callout body | `2.1rem` | ~34px minimum |
| Inline `code` | `2.05rem` | ~33px |
| Eyebrow / tags | `1.45rem` | ~23px — smallest allowed on-slide |
| Sources links | `1.7rem` | ~27px — appendix only |

**Contrast:** Body bullets use `--text-primary`, not `--text-muted`. Muted colour is for labels/metadata only.

**Density rules (support readability):**
- Max **3 bullets** on split/standard slides when bullets exceed one line each; move overflow to speaker notes
- Split layout: do not shrink text in `.split-text` vs `.split-panel` — both use the same bullet scale
- Reduce words per slide rather than reducing font size to fit

---

## Palette

Define all colours as CSS variables in the `<style>` block:

```css
:root {
  --bg-deep:       #0a0c10;
  --bg-surface:    #12151c;
  --bg-elevated:   #1a1e28;
  --text-primary:  #f4f0e8;
  --text-muted:    #8a8494;
  --accent:        #c9a227;   /* warm gold */
  --accent-bright: #e8c547;
  --danger:        #c0392b;
  --danger-bright: #e74c3c;
  --border:        rgba(255, 255, 255, 0.08);
  --glow-accent:   rgba(201, 162, 39, 0.15);
  --glow-danger:   rgba(192, 57, 43, 0.12);
}
```

Use `--danger` and modifier class `layout-danger` for emphasis slides (government action, warnings, critical findings).

---

## Required layout types

Every deck must use **all five** layout types. Assign one to each slide before writing HTML.

| Class | Minimum | Use | Visual |
|---|---|---|---|
| `layout-hero` | 1 | Title slide | Full-bleed background, oversized Fraunces display type |
| `layout-divider` | 2 | Between major sections | Single phrase, minimal, `data-background-color` + heavy scrim overlay |
| `layout-split` | 2 | Key content slides | Text left, callout/stat/visual panel right (CSS grid) |
| `layout-impact` | 1 | Executive summary or pivotal moment | One big quote, stat, or headline — minimal supporting text |
| `layout-standard` | remainder | Other content | Bullets allowed, max 4; never the default for every slide |

**Hard rule:** Never use the same layout class on consecutive slides.

### HTML examples

**Hero:**
```html
<section class="layout-hero">
  <div class="hero-content">
    <p class="hero-eyebrow">Intelligence Briefing</p>
    <h1>Title</h1>
    <p class="hero-subtitle">Subtitle</p>
    <p class="hero-date">13 June 2026</p>
  </div>
</section>
```

**Divider:**
```html
<section class="layout-divider" data-background-color="#0a0c10">
  <div class="divider-scrim"></div>
  <h2 class="divider-text">Key Findings</h2>
</section>
```

**Split:**
```html
<section class="layout-split">
  <div class="split-text">...</div>
  <div class="split-panel callout">...</div>
</section>
```

**Impact:**
```html
<section class="layout-impact">
  <blockquote class="impact-quote">One powerful sentence from the report.</blockquote>
</section>
```

---

## Motion

Instant cuts — no slide-level animation. Editorial decks read better with a hard cut than crossfades or sweeps.

- **Default Reveal transition:** `none` — instant slide swap, no per-slide `data-transition` attributes
- **Background transition:** `none` — backgrounds switch instantly with the slide
- **Title slide:** static on load — no entrance animation
- **Bullet fragments:** Reveal's `class="fragment fade-in"` for step-through reveals only (opacity, no movement)

Do not set `transitionSpeed` — it has no effect when transition is `none`.

---

## Visual details (CSS)

Implement all of the following in the `<style>` block:

1. **Grain overlay** — `body::before` or `.grain-overlay` with CSS/SVG noise at low opacity (~0.04–0.08)
2. **Gradient mesh** — radial gradients on `.reveal-viewport` or hero slide for depth
3. **Callout boxes** — border + `--glow-accent` inner shadow, not plain bordered rectangles
4. **Editorial slide numbers** — style `.reveal .slide-number` with muted colour and letter-spacing
5. **Accent rules** — decorative horizontal lines under headings (not bare `<hr>` defaults)
6. **Danger slides** — `layout-danger` modifier: red-tinted background glow via `--glow-danger`
7. **Reveal.js compatibility** — required rules (see below)

**Reveal.js layout rule (required):** Reveal hides inactive slides with `display: none`. Never set `display: flex !important` on bare `.reveal section.layout-*`. Scope flex to the present slide only:

```css
.reveal .slides > section.present {
  opacity: 1 !important;
  visibility: visible !important;
}

.reveal .slides > section.present.layout-hero,
.reveal .slides > section.present.layout-divider,
.reveal .slides > section.present.layout-impact,
.reveal .slides > section.present.layout-split,
.reveal .slides > section.present.layout-standard {
  display: flex !important;
}
```

Put `flex-direction`, padding, and other layout properties on `.reveal section.layout-*` without `display: flex`. Do **not** add `transform: none !important` on `.present`.

**Fragments:** use Reveal's built-in `class="fragment fade-in"` in HTML for bullet step-through only. Do not add custom `.reveal .fragment { transform: ... }` rules.

**Never use animated slide transitions** (`slide`, `zoom`, `fade`, `convex`) — use global `none` only.

---

## Reveal.js config defaults

```javascript
Reveal.initialize({
  width: 1920,
  height: 1080,
  margin: 0.04,
  controls: true,
  progress: true,
  slideNumber: 'c/t',
  hash: true,
  keyboard: true,
  transition: 'none',
  backgroundTransition: 'none',
  fragments: true,
  showNotes: false,
});
```

Do not override with per-slide `data-transition` — instant cuts for the whole deck.

---

## Anti-patterns (hard rules)

- Never use fractional rems below `1.875rem` for body text, bullets, callouts, or headings
- Never set `.reveal { font-size: Npx }` while body text uses mismatched `rem` values
- Never set bullet/list font-size below `1.875rem`
- Never shrink text to fit content — cut content or split slides instead
- Never use the same layout on consecutive slides
- Never put more than 4 bullets on one slide (max 3 when any bullet wraps to 2+ lines)
- Never use `h2 + hr + ul` as the only pattern across the deck
- Never ship without custom CSS that fully overrides the Reveal defaults
- Never set `display: flex !important` on `.reveal section.layout-*` without scoping to `.present`
- Never add `transform: none !important` on `.reveal .slides > section.present`
- Never use animated slide transitions (`slide`, `zoom`, `fade`, `convex`) — use global `none` only
- Never set per-slide `data-transition` unless there is a documented exception
- Never add entrance animations on slide change or hero load — static slides only
- Never use `fade-up` fragments — vertical movement stacks badly on slide changes; use `fade-in`
- Never add custom `.reveal .fragment { transform: ... }` rules — use `fragment fade-in` in HTML
- Never use hotlinked images — CSS/SVG atmosphere only
- Never use banned fonts
- Never use purple-on-white gradients or generic AI startup aesthetics
