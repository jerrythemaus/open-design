---
name: Momentsuite
description: The strategic brain for hospitality marketing — a violet-lit studio loft for owners and agencies.
colors:
  brand-violet: "oklch(0.5588 0.2882 302.09)"
  brand-green: "oklch(0.74 0.16 125)"
  magic-amber: "oklch(0.82 0.16 85)"
  canvas-pearl: "oklch(0.929 0.013 255.508)"
  card-paper: "oklch(1 0 0)"
  ink: "oklch(0.145 0.042 265)"
  ink-muted: "oklch(0.446 0.043 257)"
  rule: "oklch(0.869 0.022 253)"
  sidebar-graphite: "oklch(0.269 0.006 286)"
  sidebar-rule: "oklch(0.38 0.01 286)"
  status-success: "oklch(0.527 0.154 150)"
  status-warning: "oklch(0.666 0.179 58)"
  status-info: "oklch(0.546 0.215 262)"
  status-destructive: "oklch(0.577 0.245 27)"
typography:
  display:
    fontFamily: "Figtree, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "2.25rem"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Figtree, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Figtree, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "normal"
  body:
    fontFamily: "Figtree, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  label:
    fontFamily: "Figtree, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.01em"
  mono:
    fontFamily: "'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
rounded:
  sm: "0.25rem"
  md: "0.375rem"
  lg: "0.5rem"
  xl: "0.75rem"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  base: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
components:
  button-primary:
    backgroundColor: "{colors.brand-violet}"
    textColor: "{colors.card-paper}"
    rounded: "{rounded.lg}"
    height: "32px"
    padding: "4px 10px"
    typography: "{typography.body}"
  button-primary-hover:
    backgroundColor: "{colors.brand-violet}"
  button-outline:
    backgroundColor: "{colors.card-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    height: "32px"
    padding: "4px 10px"
    typography: "{typography.body}"
  button-ghost:
    backgroundColor: "{colors.canvas-pearl}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    height: "32px"
    padding: "4px 10px"
    typography: "{typography.body}"
  button-magic:
    backgroundColor: "{colors.magic-amber}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    height: "32px"
    padding: "4px 10px"
    typography: "{typography.body}"
  card:
    backgroundColor: "{colors.card-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "16px"
    typography: "{typography.body}"
  input:
    backgroundColor: "{colors.card-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    height: "32px"
    padding: "4px 10px"
    typography: "{typography.body}"
  badge-default:
    backgroundColor: "{colors.brand-violet}"
    textColor: "{colors.brand-violet}"
    rounded: "{rounded.md}"
    padding: "2px 8px"
    typography: "{typography.label}"
  sidebar:
    backgroundColor: "{colors.sidebar-graphite}"
    textColor: "{colors.card-paper}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    typography: "{typography.body}"
---

# Design System: Momentsuite

## 1. Overview

**Creative North Star: "The Studio Loft"**

Momentsuite is a violet-lit studio loft. The lights are on, the walls are pale and clean, the work tables are organized but not sterile, and an always-dark graphite sidebar runs along one wall like a tool rack — the same view every time you walk in, so you find what you need in a glance. A restaurant owner can drop in between covers, do one thing, and leave. A marketing agency manager can move in for the afternoon and ship a month of content. The room serves both without rearranging itself.

The system rejects three reflexes the category falls into: it is **not playful or childish** (no cartoon mascots, no toy gradients — operators are running businesses), **not cluttered enterprise** (no Hootsuite-style every-feature-at-once dashboards), and **not generic-AI-tool** (no dark navy gradients with sparkle icons signalling AI as marketing veneer). AI capability is real and earns its color: a warm amber, not a neon teal, deployed where the system is genuinely doing work for the user.

Depth comes from value contrast, not shadow. The dark sidebar against the pale canvas, the card lifted off the background by a single hairline ring — that's the entire elevation vocabulary at rest. Motion is reserved for state response: a sheet sliding in, a magic button's border beam waking up on hover, an AI glow pulsing while a draft is being generated. Nothing animates for ornament.

**Key Characteristics:**
- Violet brand at the surface, not at the seams. Used on primary actions, scheduled-state badges, and the sidebar's active row — never as a wallpaper gradient.
- Always-on dark graphite sidebar in both light and dark themes — the brand anchor.
- Flat surfaces with hairline rings (`ring-1 ring-foreground/10`). No drop shadows in the resting state.
- Amber is the AI signal. When you see it, the system is doing creative work for you.
- Figtree everywhere. One sans family, weight contrast carries the hierarchy.
- German-tolerant layouts — every label is allowed to be a long compound without breaking.

## 2. Colors: The Studio Loft Palette

A pale-pearl canvas, paper-white work surfaces, ink-and-graphite type, with a single committed violet for action and a warm amber that means "AI is doing work." The brand-green is a quiet accent, not a co-star.

### Primary

- **Brand Violet** (`oklch(0.5588 0.2882 302.09)` / `#9811FB`): The single primary action color. Lives on the primary button, scheduled-post badges, the active sidebar row, focus rings, and chart series #1. The full violet ramp (50–950) exists in `globals.css` for tinted backgrounds and dark-mode adjustments — the active token is `--color-violet-600`. In dark mode the active primary lifts to `violet-500` for legibility against dark surfaces.

### Secondary

- **Brand Green** (`oklch(0.74 0.16 125)` / `#96BD42`): A confirmatory accent, used sparingly. Read it as "good, on track" — never decorative.

### Tertiary

- **Magic Amber** (`oklch(0.82 0.16 85)` / `#FFBF47`): The AI signal. Lives on the `magic` button variant, the AI-glow border state, the magic badge, and any surface where the system is generating, drafting, or rewriting on the user's behalf. **Amber is load-bearing meaning, not decoration** — using it elsewhere dilutes the signal.

### Neutral

- **Canvas Pearl** (`oklch(0.929 0.013 255.508)`): The light-mode page background. A faintly-blue-tinted near-white, never `#fff`. The slightly lower lightness gives cards visible separation without needing shadow.
- **Card Paper** (`oklch(1 0 0)`): The card and popover surface in light mode. The only true white in the system, reserved for raised surfaces.
- **Ink** (`oklch(0.145 0.042 265)`): Foreground type. A very dark blue-tinted near-black, never `#000`.
- **Ink Muted** (`oklch(0.446 0.043 257)`): Secondary type — descriptions, captions, placeholders. The sole "soft" type color; do not invent intermediate greys.
- **Rule** (`oklch(0.869 0.022 253)`): Borders, input strokes, dividers. Hairline weight only.
- **Sidebar Graphite** (`oklch(0.269 0.006 286)`): The persistent dark sidebar surface. Identical in light and dark themes — this is the brand anchor.

### Status

- **Success** (`oklch(0.527 0.154 150)`), **Warning** (`oklch(0.666 0.179 58)`), **Info** (`oklch(0.546 0.215 262)`), **Destructive** (`oklch(0.577 0.245 27)`). Each has its own foreground and a soft-badge background for non-urgent contexts (the post-status tokens: draft / review / scheduled / published / failed).

### Platform

- **Facebook, Instagram, LinkedIn, WhatsApp, GBP, TikTok, Threads** — each platform has its own token (e.g. `--color-instagram` plus an Instagram gradient for surfaces that need it). Use these only on platform-attribution UI (channel chips, integration cards). Never as decorative accents.

### Named Rules

**The One Violet Rule.** The brand violet is used on ≤10% of any given screen. It marks the primary action, the active state, and scheduled posts — that's it. Two violet things competing on the same screen means one of them is wrong.

**The Amber Means Work Rule.** Amber appears only where the system is actively generating, suggesting, or rewriting on the user's behalf. Never on static UI. If amber is present, AI is doing something — that's the contract.

**The No-Pure-Black, No-Pure-White Rule.** Every neutral is tinted. `#000` and `#fff` are forbidden. The pale-blue tint on Ink and the warm-blue tint on Canvas Pearl are not optional — they are how the system reads as a designed object rather than a default browser surface.

**The Always-Dark Sidebar Rule.** The sidebar is `sidebar-graphite` in both light and dark themes. Theme switching never repaints the rail. The dark rail against the pale canvas is the single load-bearing contrast in the layout.

## 3. Typography

**Display Font:** Figtree (variable, 300–900) — self-hosted, GDPR-compliant.
**Body Font:** Figtree — same family, the entire UI runs on one type system.
**Mono Font:** JetBrains Mono (variable, 100–800) — for code, IDs, API keys, anything that needs to be exact.

**Character:** Figtree is a clean geometric sans with enough warmth at the curves to feel humane and enough rigor at the verticals to feel competent. One family across display and body keeps the loft feeling like one space, not a magazine spread. Hierarchy is built from weight contrast (400 → 500 → 600) and a clear scale ratio — never from font-family contrast.

### Hierarchy

- **Display** (Figtree 600, `2.25rem` / 36px, line-height 1.1, letter-spacing -0.02em): Page titles and major surface headers. One per screen, ideally.
- **Headline** (Figtree 600, `1.5rem` / 24px, line-height 1.2, letter-spacing -0.01em): Card titles in dense layouts, section heads.
- **Title** (Figtree 500, `1rem` / 16px, line-height 1.4): Card titles in default density, dialog headers.
- **Body** (Figtree 400, `0.875rem` / 14px, line-height 1.5): The default. Cap line length at 65–75ch in long-form contexts (post editor, content plan). Default tables, forms, lists all live here.
- **Label** (Figtree 500, `0.75rem` / 12px, line-height 1.4, letter-spacing 0.01em): Form labels, badges, captions, table column heads. Sentence case — never uppercase as a default.
- **Mono** (JetBrains Mono 400, `0.8125rem` / 13px): Code blocks, exact identifiers, AI prompt previews.

### Named Rules

**The One Family Rule.** Figtree carries the entire UI. Playfair Display and Caveat exist in the codebase for the marketing homepage (Astro app); they do not appear in the product. If a screen needs more "personality," it is the wrong screen for personality.

**The Weight-Not-Family Rule.** Hierarchy moves through weight (400 / 500 / 600), then size. Never through changing typeface. A 600-weight 14px line and a 400-weight 14px line read as a clear pair; two families competing read as visual noise.

**The German-Tolerant Rule.** Every label in a layout must survive a German compound noun without breaking the grid. No fixed-width columns for labels; no truncation that hides the second half of `Veröffentlichungsdatum`.

## 4. Elevation

The system is **flat by default**. Surfaces sit at one of two levels: the pale canvas, or a card lifted off the canvas by a single hairline ring (`ring-1 ring-foreground/10`). There are no drop shadows on resting cards, no layered cards-within-cards, no glassmorphism. Depth is communicated through value contrast — the dark graphite sidebar against the pale canvas, white card against canvas-pearl background, ink type against card paper.

Shadows and glows appear only as **state response**:
- Hover lifts a card or button via subtle background shift, not by applying a drop shadow.
- The `magic` button reveals an animated border-beam (conic gradient + rotating angle) on hover — meaning "AI is wakeable here."
- The `ai-glow` keyframe pulses a violet ring around surfaces that are actively generating or thinking.
- Sheets slide in with cubic-bezier ease-out (`cubic-bezier(0.32, 0.72, 0, 1)`, 380ms) and fade content children in 80–140ms behind the panel — depth-through-motion, not depth-through-shadow.

### Shadow Vocabulary (state-only)

- **Magic Border Beam** (`conic-gradient` from `--border-angle` with amber stops): Wakes on hover for the `magic` button variant. 2s linear rotation while hovered. Reduced motion stops the rotation; the static ring remains visible.
- **AI Glow** (`box-shadow: 0 0 0 1px violet/0.25, 0 0 12px 2px violet/0.15`): Pulses 3s ease-in-out on surfaces actively running AI work.

### Named Rules

**The Flat-At-Rest Rule.** No surface has a drop shadow at rest. Cards lift via a 1px ring on `foreground/10`. If a designer reaches for `shadow-md` to "make it pop," the layout is wrong, not under-shadowed.

**The Glow-Means-State Rule.** Any glow, beam, or shimmer animation is a response to state — hover, AI-thinking, focus. Decorative ambient glow is forbidden. The user should be able to read every animated element as a sentence: "this thing is doing this now."

## 5. Components

Every component leads with a flat, ringed, or stroked surface. Hover and focus changes are subtle — the resting state is the canonical state, and the user should still recognize the element when the cursor moves away.

### Buttons

- **Shape:** Rounded-lg corners (8px radius). 32px default height (`h-8`), 24px (`h-6`) for `xs`, 28px (`h-7`) for `sm`, 36px (`h-9`) for `lg`. Touch targets on mobile / icon buttons stay ≥44px via padded hit area when needed.
- **Primary:** Violet fill (`bg-primary`), white foreground, no border. Hover dims to `primary/90`. Focus shows a 3px ring at `ring/50`.
- **Outline:** Card-paper fill, ink foreground, hairline `border-border`. Hover swaps fill to `bg-muted`. The default for non-primary actions in dense forms.
- **Ghost:** No fill at rest, ink foreground. Hover applies `bg-muted`. For inline actions where chrome would compete with content.
- **Secondary:** Soft `bg-secondary` fill (`oklch(0.968 0.007 248)`). Lower-weight visual than outline; for tertiary affordances in already-loud areas.
- **Destructive:** Soft tinted fill (`bg-destructive/10`), destructive foreground. Never solid red — destructive actions should read as serious without screaming.
- **Link:** Violet text, underline-on-hover. No chrome.
- **Magic:** Amber gradient fill (`from-amber-400 via-amber-300 to-amber-400`), amber-950 foreground, optional border-beam wakes on hover. Used **only** when the click triggers AI generation. If the click does anything else, this variant is wrong.

### Badges

- **Shape:** Rounded-md (6px radius), 1px border, soft tinted background, label-weight type.
- **Default:** Violet/10 fill, violet/30 border, violet text.
- **Post status (draft / review / scheduled / published / failed):** Each has its own dedicated soft-badge token trio (background / foreground / border) tuned for both themes — these are the canonical visual representation of post lifecycle and should never be re-skinned per page.
- **Magic:** Amber gradient (`from-amber-100 to-amber-50`), amber border, amber-800 text. Same load-bearing meaning as the magic button.
- **Status (success / warning / info / destructive):** Tinted backgrounds, no full-saturation fills.

### Cards

- **Corner Style:** Rounded-xl (12px radius). Slightly larger than buttons — cards are surfaces, buttons are objects on surfaces.
- **Background:** `card-paper` (true white in light mode, `card` token in dark mode).
- **Elevation:** `ring-1 ring-foreground/10` — a single hairline at 10% foreground opacity. No drop shadow.
- **Internal Padding:** 16px default (`py-4`), 12px (`py-3`) for `size="sm"`. Header and footer respect the same scale.
- **Footer:** When present, gets `bg-muted/50` and a top border — the card's own bottom rail, never floating.
- **No nested cards.** A card never contains another card. If the content needs hierarchy, use a divider, a heading, or a section — not a second ring.

### Inputs

- **Shape:** Rounded-lg (8px), 32px height, 1px border at `border-input`, transparent background in light mode (the canvas reads through), `input/30` tint in dark mode.
- **Focus:** Border shifts to `ring`, plus a 3px `ring/50` halo. No glow — the ring halo is enough.
- **Invalid:** Border + 3px halo at `destructive/20` (light) or `destructive/40` (dark). Never combined with a global red-shake.
- **Disabled:** `bg-input/50` fill, 50% opacity, no pointer events.

### Sidebar (the signature component)

- **Always graphite.** `oklch(0.269 0.006 286)` in both themes. The single deviation from light/dark theming, by design.
- **Foreground:** Near-white at full opacity for active rows, 85% opacity for resting rows.
- **Active row:** `sidebar-accent` background (a slightly lighter graphite), white foreground. The active row is darker than resting, never violet — violet is reserved for primary actions, not navigation.
- **Hover:** Same `sidebar-accent` fill as active, used as a preview state.
- **Border / divider:** `sidebar-border` at `oklch(0.38 0.01 286)` — barely-visible internal rules.
- **Primary accent (when used):** `violet-400`, lifted from the standard `violet-600` so it remains legible against the dark surface.

### Sheet (slide-over)

- **Enter:** 380ms `cubic-bezier(0.32, 0.72, 0, 1)` (Apple-style ease-out). Translate from offscreen to 0, opacity 0.6 → 1. Inner content (header, body) staggers in with 80ms / 140ms delays, 250–280ms duration.
- **Exit:** 240ms `cubic-bezier(0.4, 0, 0.2, 1)`. Slightly faster than entry, ease-in-out, opacity dips to 0.6.
- **Reduced motion:** All animation durations collapse to 0.01ms via the global `prefers-reduced-motion` rule. The sheet still appears and disappears — it just doesn't slide.

## 6. Do's and Don'ts

### Do:

- **Do** use semantic tokens (`text-foreground`, `bg-card`, `border-border`) and never raw palette colors. The token layer is where dark mode and theming work — bypassing it breaks the system.
- **Do** keep the violet under 10% of any screen's surface. The brand violet earns its weight by being rare.
- **Do** use the `magic` button and amber surfaces only when AI is generating. Amber is the contract that says "the system is working for you."
- **Do** lift cards with `ring-1 ring-foreground/10`. Never `shadow-md` or `shadow-lg`.
- **Do** keep the sidebar dark-graphite in both themes. The always-dark rail is the brand anchor.
- **Do** size touch targets to 44px on mobile, even if the visual element is 32px — pad the hit area, don't enlarge the chrome.
- **Do** let German labels run. Layouts must tolerate `Veröffentlichungsdatum` next to "Date" without breaking grid.
- **Do** route every user-facing string through `react-i18next`. No hardcoded strings, including in error states and empty states.
- **Do** respect `prefers-reduced-motion`. The sheet still works without sliding; the magic beam still reads without rotating.
- **Do** use the post-status tokens (`status-draft`, `status-review`, `status-scheduled`, `status-published`, `status-failed`) as the canonical visual representation of post lifecycle, everywhere.
- **Do** keep type to a single family (Figtree). Hierarchy moves through weight (400 / 500 / 600), then size.

### Don't:

- **Don't** use cartoon mascots, toy gradients, or excessive illustrations. The product is a marketing platform, not a toy.
- **Don't** build Hootsuite-style dashboards that surface every feature at once. Each screen has one primary job.
- **Don't** ship the generic-AI-tool look — dark navy gradients with sparkle icons. Amber is the AI signal here, deployed only where AI is genuinely working.
- **Don't** use pure `#000` or `#fff`. Ink is blue-tinted near-black; pearl and paper are tinted near-whites.
- **Don't** apply drop shadows to resting cards. Flat-at-rest is non-negotiable. If a card needs to "pop," reconsider the layout.
- **Don't** nest cards. A card inside a card is always wrong — use dividers, headings, or sections instead.
- **Don't** use `border-left` greater than 1px as a colored stripe on cards, list items, or alerts. Use full borders or background tints.
- **Don't** use `background-clip: text` gradient text. Solid color, weight contrast for emphasis.
- **Don't** apply glassmorphism (heavy blur + translucent surface) as a default. The `glass-effect` utility exists for rare overlays only.
- **Don't** repaint the sidebar in light mode. Always-dark-graphite is the rule, not a suggestion.
- **Don't** use violet for navigation active states. Violet is for primary actions and scheduled-post badges. The active sidebar row is graphite-on-graphite.
- **Don't** use amber decoratively. If amber is on the screen, AI is working. Otherwise it's a lie.
- **Don't** add a second typeface "for personality." Personality moves through weight and rhythm, not family.
- **Don't** truncate German labels or set fixed-width label columns.
- **Don't** chase Malou's listing-card aesthetic. Momentsuite is the strategic brain — design must feel like it cares about story, not just discovery.

## Provenance

Formalized by Open Design from candidate c12a1390-20e8-4387-adff-b99fb9451e5d.
