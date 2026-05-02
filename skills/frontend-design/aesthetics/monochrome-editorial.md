# Monochrome Editorial — Field Manual

A reference aesthetic distilled from a real production site (ETH NS at Network School). Use this preset when the brief calls for: editorial, magazine-quality, technical, archival, "field manual", developer tool, research lab, or any context where a refined paper-like seriousness beats playful color.

> **When NOT to use this preset**: consumer apps that need warmth and color; brands whose identity is built on a specific accent hue; anything kid-/game-/celebration-themed. This is a serious, restrained aesthetic.

---

## 1. Palette — strict greyscale

Use these tokens as CSS custom properties. **No saturated colors anywhere.** Gradients are grayscale.

```css
:root {
  --bg:          #ffffff;
  --surface:    #ffffff;     /* card surface — same as bg, separated by border */
  --surface-2:  #fafafa;     /* subtle alt */
  --text:       #1f1d29;     /* body */
  --text-strong:#0a0a0a;     /* headings, primary CTAs */
  --muted:      #56525f;     /* secondary copy */
  --muted-2:    #5b566e;     /* alt secondary */
  --border:     #ececf0;     /* hairlines */
  --border-2:   #e5e5ea;     /* dashed rules */
  --shadow-paper:
    inset 0 1px 0 rgba(255,255,255,.9),
    0 1px 0 rgba(15,15,25,.03),
    0 30px 60px -40px rgba(15,15,25,.14),
    0 60px 120px -60px rgba(15,15,25,.12);
}
```

Gradient recipes (always grayscale):
- **Primary CTA hover/active**: `linear-gradient(135deg, #0a0a0a 0%, #3a3a44 100%)`
- **SVG logo / brand mark**: `linear-gradient(0%: #0a0a0a, 55%: #2a2a32, 100%: #7a7a85)`
- **Card atmospheric wash**: `radial-gradient(120% 80% at 100% 100%, rgba(15,15,25,.055) 0%, transparent 55%)`

**Forbidden**: purple gradients, neon, "AI lavender", any saturated brand color. If the user demands an accent, use a single muted ink (deep navy `#0f1330` or oxblood `#3a0e16`) and use it sparingly (≤5% of the surface).

---

## 2. Typography — condensed display + neutral body

The whole identity rests on one tension: a **distinctive condensed display face** uppercase against a **neutral body face** at small sizes.

```css
/* Display — pick ONE: */
font-family: "Special Gothic Condensed One", sans-serif;
/* alternates: "Anton", "Bebas Neue", "Druk Wide Bold", "Oswald" — all condensed, high-impact */

/* Body */
font-family: Inter, "Helvetica Neue", Helvetica, Arial, sans-serif;
```

Heading recipe (always uppercase, always tight tracking, always two-line stacked via `<br>`):

```css
.sectionTitle {
  font-family: "Special Gothic Condensed One", sans-serif;
  font-size: clamp(2rem, 5vw, 5rem);
  font-weight: 700;
  line-height: 1.02;
  letter-spacing: -.005em;
  text-transform: uppercase;
  color: var(--text-strong);
}
```

```html
<!-- two-line stacked stanza -->
<h2 class="sectionTitle">Frequently<br />Asked</h2>
<h2 class="sectionTitle">Our<br />Partners</h2>
<h2 class="sectionTitle">Life at<br />Network School</h2>
```

**Eyebrow / meta chip** (the small-caps marker above sections):

```css
.eyebrow {
  font-family: Inter, sans-serif;
  font-size: .68rem;
  font-weight: 600;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: var(--text-strong);
}
```

**Body**: `Inter` at .9–1rem, line-height 1.5–1.65, color `var(--muted)` for secondary, `var(--text)` for primary.

---

## 3. Editorial trim — what makes it unmistakable

These four elements show up across every section. They are the aesthetic's signature.

### A. Corner brackets (L-shaped 1.5px borders)

Used on cards, hero, and major frames. Not closed boxes — just the four corner Ls.

```css
.frame {
  position: relative;
}
.frame::before,
.frame::after {
  content: "";
  position: absolute;
  width: 22px;
  height: 22px;
  border: 1.5px solid #c8c8d0;
  pointer-events: none;
}
.frame::before {
  top: 14px; left: 14px;
  border-right: none; border-bottom: none;
  border-radius: 5px 0 0 0;
}
.frame::after {
  top: 14px; right: 14px;
  border-left: none; border-bottom: none;
  border-radius: 0 5px 0 0;
}
/* Add 4-corner version with two extra spans positioned at bottom corners */
```

On hover, fade them up to full opacity and translate inward by 2px — gives a "locking in" feel.

### B. Dashed editorial rules

Between meta strip and content, between sections within a card.

```css
.divider { border-bottom: 1px dashed var(--border-2); }
```

### C. Live status meta with pulsing dot

```html
<span class="meta">
  <span class="metaDot" aria-hidden="true"></span>
  <span class="metaLabel">LIVE</span>
  <span class="metaSep">·</span>
  <span class="metaText">Synced from Luma</span>
</span>
```

```css
.metaDot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: var(--text-strong);
  animation: metaPulse 2.2s cubic-bezier(.22,1,.36,1) infinite;
}
@keyframes metaPulse {
  0%   { box-shadow: 0 0 0 0 rgba(15,15,25,.55); }
  70%  { box-shadow: 0 0 0 10px rgba(15,15,25,0); }
  100% { box-shadow: 0 0 0 0 rgba(15,15,25,0); }
}
```

### D. Editorial copy vocabulary

Replace generic UI labels with magazine vocabulary:

| Generic | Editorial |
|---|---|
| Tabs | Folio / Sections / Notes |
| FAQ | Field Manual / Frequently Asked / Dossier |
| Card | Entry / Plate |
| Section | Stanza / Spread |
| Latest news | Filing / Bulletin |
| About | Masthead |
| Live | Live · Synced from X |

Prefix the section's eyebrow chip with this vocabulary: `FIELD MANUAL · 09 ENTRIES`.

---

## 4. Layout primitives

### Sticky glass nav (NOT a floating capsule)

Flat sticky block with a hairline bottom border, translucent white, blur backdrop. Logo pinned far-left, CTA pinned far-right.

```css
.siteHeader {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, .85);
  backdrop-filter: blur(14px) saturate(180%);
  -webkit-backdrop-filter: blur(14px) saturate(180%);
  border-bottom: 1px solid var(--border);
}
.siteHeaderInner {
  display: grid;
  grid-template-columns: 1fr auto 1fr;  /* logo · nav · cta — edges are flush */
  padding: .85rem 1.5rem;
  align-items: center;
}
.siteHeaderInner > .siteLogo { justify-self: start; }
.siteHeaderInner > .applyCta { justify-self: end; }
```

> Detail: do NOT center the header inside a `max-width: 1280px` container — let the logo and CTA hit the actual viewport edges. The user explicitly asked for this on the reference build.

### Anchor offsets (sticky nav must not cut headings)

```css
html { scroll-behavior: smooth; }
#section-id-1, #section-id-2 { scroll-margin-top: 96px; }
```

### Hero — video card with corner brackets

The hero is a self-contained rounded card (NOT bleeding to the viewport edge) holding a muted looping video, dark overlay, and editorial corner trim. CTAs sit at the bottom-left.

```css
.heroCard {
  position: relative;
  width: 100%;
  height: calc(100dvh - 80px);
  min-height: 480px;
  max-height: 820px;
  background: #0a0a0a;
  border-radius: 18px;
  overflow: hidden;
  box-shadow:
    inset 0 0 0 1px rgba(255,255,255,.06),
    0 30px 60px -40px rgba(0,0,0,.5);
}
.heroVideo { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; filter: saturate(.92); }
.heroOverlay {
  position: absolute; inset: 0;
  background:
    linear-gradient(105deg, rgba(0,0,0,.78) 0%, rgba(0,0,0,.55) 38%, rgba(0,0,0,.18) 70%, rgba(0,0,0,.42) 100%),
    linear-gradient(180deg, rgba(0,0,0,.18) 0%, rgba(0,0,0,.32) 70%, rgba(0,0,0,.55) 100%);
}
```

**iOS autoplay caveat**: always include `autoplay muted loop playsinline webkit-playsinline disableRemotePlayback preload="auto"` on the `<video>` AND a JS fallback that calls `.play()` on first `touchstart`/`click` (Low Power Mode blocks autoplay).

### Card with corner trim + atmospheric wash

```css
.card {
  position: relative;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 2rem 1.6rem 1.5rem;
  isolation: isolate;
  transition: transform .45s cubic-bezier(.22,.61,.36,1),
              box-shadow .45s ease, border-color .45s ease;
}
.card::after {
  content: "";
  position: absolute; inset: 0;
  background: radial-gradient(110% 80% at 100% 100%, rgba(15,15,25,.14) 0%, rgba(15,15,25,.04) 35%, transparent 65%);
  opacity: 0;
  transition: opacity .55s ease;
  pointer-events: none;
  z-index: -1;
}
.card:hover {
  transform: translateY(-4px);
  border-color: #cfcfd6;
  box-shadow:
    0 1px 0 rgba(15,15,25,.03),
    0 18px 38px -22px rgba(15,15,25,.35),
    0 36px 60px -30px rgba(15,15,25,.18);
}
.card:hover::after { opacity: 1; }
```

---

## 5. Motion recipes

### Scroll reveal (IntersectionObserver fade + lift + scale)

```css
.scrollReveal {
  opacity: 0;
  transform: translateY(28px) scale(.985);
  transition:
    opacity .9s cubic-bezier(.22,1,.36,1),
    transform .9s cubic-bezier(.22,1,.36,1);
}
.scrollReveal.is-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
}
@media (prefers-reduced-motion: reduce) {
  .scrollReveal { opacity: 1; transform: none; transition: none; }
}
```

```js
var io = new IntersectionObserver(function (entries) {
  entries.forEach(function (e) {
    if (e.isIntersecting) {
      var delay = parseInt(e.target.getAttribute("data-reveal-delay") || "0", 10);
      setTimeout(function () { e.target.classList.add("is-visible"); }, delay);
      io.unobserve(e.target);
    }
  });
}, { threshold: 0.15, rootMargin: "0px 0px -8% 0px" });
document.querySelectorAll(".scrollReveal").forEach(function (el) { io.observe(el); });
```

### Hero headline typewriter (character-by-character, line-by-line)

```html
<h1 class="heroHeadline">
  <span class="heroHeadlineLine" data-text="First line here"></span>
  <span class="heroHeadlineLine" data-text="Second line here"></span>
</h1>
```

```js
var lines = document.querySelectorAll(".heroHeadlineLine");
var charDelay = 38, lineGap = 220, startDelay = 280;
var elapsed = startDelay;
lines.forEach(function (line, idx) {
  var full = line.getAttribute("data-text") || "";
  line.textContent = "";
  setTimeout(function () {
    line.classList.add("is-typing");
    var i = 0;
    (function step() {
      if (i <= full.length) {
        line.textContent = full.slice(0, i++);
        setTimeout(step, charDelay);
      } else {
        line.classList.remove("is-typing");
        if (idx === lines.length - 1) line.classList.add("is-active");
      }
    })();
  }, elapsed);
  elapsed += full.length * charDelay + lineGap;
});
```

Caret CSS:

```css
.heroHeadlineLine.is-typing::after,
.heroHeadlineLine.is-active::after {
  content: "";
  display: inline-block;
  width: .08em; height: .9em;
  margin-left: .08em;
  vertical-align: -.05em;
  background: currentColor;
  animation: caretBlink 1s steps(2, end) infinite;
}
@keyframes caretBlink { 0%, 100% { opacity: 1 } 50% { opacity: 0 } }
```

### Hover-to-expand FAQ (with tap-accordion fallback on touch)

Use native `<details>`/`<summary>`. On hover-capable devices, mouseenter opens and closes others; on touch, listen for `toggle` and close siblings.

```js
var entries = document.querySelectorAll(".faqEntry");
var list = document.querySelector(".faqList");
var canHover = window.matchMedia("(hover: hover)").matches;
if (canHover) {
  entries.forEach(function (entry) {
    entry.addEventListener("mouseenter", function () {
      entries.forEach(function (e) { if (e !== entry) e.removeAttribute("open"); });
      entry.setAttribute("open", "");
    });
  });
  list.addEventListener("mouseleave", function () {
    entries.forEach(function (e) { e.removeAttribute("open"); });
  });
} else {
  entries.forEach(function (entry) {
    entry.addEventListener("toggle", function () {
      if (entry.open) entries.forEach(function (e) {
        if (e !== entry && e.open) e.removeAttribute("open");
      });
    });
  });
}
```

Visual: a vertical 2px gradient bar slides in from the top on `[open]`, padding-left increases by .35rem (subtle "indent on open" effect).

### Hover-grow flex cards (amenity grid)

Cards in a `flex-wrap: wrap` row each take `flex-basis: calc(22% - 9px)` with `flex-grow: 1`. On hover, `flex-grow: 6` — that card swallows the slack and expands smoothly. The other cards shrink proportionally without `transform`.

```css
.amenityGrid { display: flex; flex-wrap: wrap; gap: 12px; }
.amenityCard {
  flex: 1 1 calc(22% - 9px);
  min-width: 180px;
  height: 180px;
  border-radius: 14px;
  overflow: hidden;
  transition:
    flex-grow .55s cubic-bezier(.22,.61,.36,1),
    flex-basis .55s cubic-bezier(.22,.61,.36,1),
    box-shadow .35s ease;
}
.amenityCard:hover { flex-grow: 6; box-shadow: 0 22px 44px -20px rgba(15,15,25,.28); }
```

### Marquee with mask-image edge fade

```css
.marquee {
  width: 100vw;
  margin-left: calc(50% - 50vw);
  overflow: hidden;
  -webkit-mask-image: linear-gradient(90deg, transparent 0, #000 6%, #000 94%, transparent 100%);
          mask-image: linear-gradient(90deg, transparent 0, #000 6%, #000 94%, transparent 100%);
}
.marqueeTrack {
  display: flex;
  width: max-content;
  animation: marqueeScroll 60s linear infinite;
}
.marqueeTrack:hover { animation-play-state: paused; }
@keyframes marqueeScroll { from { transform: translate3d(0, 0, 0); } to { transform: translate3d(-50%, 0, 0); } }
```

---

## 6. Mobile considerations specific to this aesthetic

- Tabs in a folio: convert wrapping `flex-wrap: wrap` to a horizontally scrolling `flex-wrap: nowrap; overflow-x: auto; scroll-snap-type: x mandatory` so they read as a single editorial row, not a ragged grid.
- Hide corner brackets (`::before/::after`) on tightly-padded mobile cards — they look cluttered at small widths.
- Section headings: cap at `clamp(2rem, 11vw, 3.25rem)` on `<480px`. The condensed display face holds up well at 32–52px; below that it loses character.
- Hero CTAs: stack `flex-direction: column` and `align-items: stretch` so each is full-width — feels intentional rather than cramped.
- Amenity grid: 2 cards per row at <600px (height 140), shrink to 120 at <380.
- Marquee: shorten card width 230 → 170 → 140 across 720/480 breakpoints.

---

## 7. Implementation checklist (apply this preset to a new build)

1. **Tokens**: drop the palette CSS variables at the root of stylesheet.
2. **Fonts**: load Special Gothic Condensed One + Inter from Google Fonts. Apply `.sectionTitle` recipe to every H2.
3. **Sticky glass nav**: 3-col grid, edges flush, blur backdrop. Add `scroll-margin-top: 96px` to anchor IDs.
4. **Hero**: video card with corner brackets + typewriter headline. Include iOS autoplay JS fallback.
5. **Cards**: corner-bracket pseudo-elements, atmospheric radial wash on hover, grayscale gradient on primary CTAs.
6. **Editorial chrome**: pulsing-dot live status, dashed rules between meta strips and content, eyebrows in tracked uppercase.
7. **Motion**: IntersectionObserver scroll reveal applied to sections; `prefers-reduced-motion` respected.
8. **Folio / FAQ / amenity components**: pick whichever fits the brief, but keep the recipes' specific motion (hover-to-expand, hover-grow flex, etc.) — those are the "wow" moments.
9. **Vocabulary pass**: replace generic UI labels with editorial vocabulary throughout (Folio, Field Manual, Filing, etc.).
10. **Mobile**: implement tab horizontal scroll, stacked CTAs, hidden corner trim on tight mobile cards.

If a build follows steps 1–10, it lands in this aesthetic — restrained, technical, magazine-quality, instantly recognizable.
