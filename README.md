# Akhil's Front End Design Skill

A Claude Code skill for generating distinctive, production-grade frontend interfaces that avoid generic AI aesthetics.

This is the skill I used while designing the [ETH NS website](https://github.com/akhilbhima/eth-ns-website) — building the editorial Luma calendar card, the "Life at Network School" 4-tab folio, the "Field Manual" FAQ with hover-to-expand, the partner logo grid, and the cinematic hero.

## What it does

Claude uses this skill automatically for frontend work and produces production-ready code with:

- Bold aesthetic choices (brutalist, editorial, retro-futuristic, refined-minimal — committing to one direction rather than splitting the difference)
- Distinctive typography pairings (display + body) instead of defaulting to Inter / Roboto
- Cohesive color systems with sharp accents over timid, evenly-distributed palettes
- High-impact motion (orchestrated page-loads, scroll triggers, surprising hover states) — CSS-only when it can be, Motion when React is involved
- Spatial composition that breaks the grid: asymmetry, overlap, diagonal flow, controlled density
- Atmospheric backgrounds — gradient meshes, noise textures, dramatic shadows, grain overlays — instead of flat fills

## Install

Copy the `skills/frontend-design/` folder into your `~/.claude/skills/` directory (or any project's `.claude/skills/`):

```bash
git clone https://github.com/akhilbhima/akhils-frontend-design-skill.git
cp -r akhils-frontend-design-skill/skills/frontend-design ~/.claude/skills/
```

Claude Code will pick up the skill automatically the next time you ask it to build UI.

## Usage

Just describe what you want:

```
"Build a landing page for a Web3 community node"
"Design a Field Manual style FAQ with hover-to-expand"
"Create a partner logo grid with editorial corner brackets"
```

Claude will pick a clear aesthetic direction and execute it with precision instead of producing the same purple-gradient-on-white SaaS template.

## Reference Aesthetics

This fork adds opt-in aesthetic presets distilled from real builds. Each preset is a single Markdown file Claude can load on demand — they're not auto-included on every invocation, so the base skill stays lean.

- [`skills/frontend-design/aesthetics/monochrome-editorial.md`](skills/frontend-design/aesthetics/monochrome-editorial.md) — **Monochrome Editorial Field Manual.** The exact aesthetic used on the ETH NS site: strict black/white/grey, Special Gothic Condensed One display, corner-bracket card trim, dashed editorial rules, sticky glass nav with flush edges, IntersectionObserver scroll reveal, hero typewriter, hover-to-expand FAQ with tap-accordion fallback on touch, hover-grow flex amenity cards, marquee with mask-image edge fades. Includes a complete iOS Safari autoplay video fallback recipe. Use when the brief is editorial, technical, archival, or research-toned.

To invoke a preset, just say so:

```
"Build the landing page in the monochrome editorial style"
"Apply the field-manual aesthetic from the skill's reference presets"
```

Claude will read the preset file before designing.

## Credits

Original skill authored by Anthropic (Prithvi Rajasekaran, Alexander Bricken). Repackaged with additional reference aesthetics by Akhil. See [LICENSE](LICENSE) for terms.
