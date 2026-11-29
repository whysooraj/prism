# Design System: Prism

## 1. Visual Theme & Atmosphere

**Prism** is an infrastructure-grade MCP server and verification engine engineered for AI coding agents. The design embodies optical laboratory precision, structural transparency, and exact measurement physics.

- **Atmosphere Spectrum**:
  - **Creativity**: `9 / 10` (High Agency — bespoke optical refraction hairline dispersion, zero template cliches, diagnostic telemetry layout).
  - **Variance**: `8 / 10` (Offset Asymmetric — dual-pane inspection view, interactive live web preview stage, tabular telemetry streams).
  - **Motion**: `7 / 10` (Fluid CSS & Spring Dynamics — spectral refraction reveals, mechanical tab shifts, zero geometry animation).
  - **Density**: `8 / 10` (Cockpit Dense — precise telemetry readouts, box-model diagnostic overlays, AST node relationship matrices).
- **Core Philosophy**: Optical refraction as structural language. Subtle, razor-sharp 1px chromatic dispersion hairlines separate inspection layers without heavy drop shadows or decorative gradients.

## 2. Color Palette & Roles

Deep neutral base anchored in Obsidian (`#09090B`) and Zinc tones, paired with a singular Electric Blue accent (`#3B82F6`) and restrained spectral indicators for AST nodes and box-model dimensions. Pure black (`#000000`), purple neon orbs, and multi-layer frosted glass are strictly banned.

### Base & Surfaces
- **Obsidian Canvas** (`#09090B`) — Base viewport background (never `#000000`).
- **Surface Dark** (`#0F0F12`) — Primary card, container, and workbench canvas.
- **Surface Elevated** (`#16161A`) — Inspection toolbars, headers, and active state panels.
- **Surface Subtle** (`#1C1C22`) — Tab wells, code containers, and telemetry strips.
- **Overlay Backdrop** (`rgba(9, 9, 11, 0.85)`) — Dialog and modal backdrops with high opacity.

### Hairline Borders & Rules
- **Subtle Hairline** (`#1F1F24`) — `1px` crisp structural boundary and section dividers.
- **Medium Border** (`#27272A`) — Default interactive component border.
- **Prominent Border** (`#3F3F46`) — Hover and emphasized container boundary.
- **Focus Ring** (`rgba(59, 130, 246, 0.6)`) — High-contrast keyboard accessibility outline.

### Typography Contrast
- **Primary Ink** (`#F4F4F6`) — Display headlines, telemetry metrics, and active labels.
- **Secondary Slate** (`#A1A1AA`) — Explanatory copy, documentation, and property descriptions.
- **Muted Steel** (`#71717A`) — Metadata keys, line numbers, and telemetry units.
- **Disabled Text** (`#52525B`) — Inactive states and placeholder prompts.

### Optical Brand Accents & Spectral Dispersion
- **Prism Electric Blue** (`#3B82F6`) — Primary action, focus outlines, and active state (HSL `217 91% 60%`).
- **Prism Blue Hover** (`#2563EB`) — Interactive hover state.
- **Prism Blue Dim** (`rgba(59, 130, 246, 0.12)`) — Active pill background.
- **Spectral Violet** (`#8B5CF6`) — AST function / symbol nodes (`rgba(139, 92, 246, 0.12)` background).
- **Spectral Emerald** (`#10B981`) — Verified WCAG AAA, zero drift state (`rgba(16, 185, 129, 0.12)` background).
- **Spectral Amber** (`#F59E0B`) — Box-model margin indicator, warning threshold (`rgba(245, 158, 11, 0.12)` background).
- **Spectral Rose** (`#F43F5E`) — Critical regression, layout mismatch (`rgba(244, 63, 94, 0.12)` background).
- **Refraction Hairline Line**:
  `linear-gradient(90deg, #3B82F6 0%, #8B5CF6 50%, #10B981 100%)` (rendered as a `1px` absolute line via `.hairline-border-top` / `.hairline-top::before`).

## 3. Typography Rules

- **Display**: `Plus Jakarta Sans` — Tight tracking (`-0.03em` for H1, `-0.02em` for H2), weights 600–700, fluid scale via `clamp()`.
- **Body**: `Plus Jakarta Sans` — Relaxed leading (`1.6`), max line length `65ch`. Minimum body `15px` (`0.9375rem`), metadata `13.5px`.
- **Mono**: `JetBrains Mono` — AST node identifiers, CSS selector tokens, box-model coordinates, JSON responses, and telemetry values with `font-variant-numeric: tabular-nums`.
- **Banned**: `Inter`, generic serif typefaces (`Times New Roman`, `Georgia`, `Garamond`), serif headings in developer tools, heavy gradient text fills.

## 4. Hero Section Architecture

- **Asymmetric Split**: Left side (5 columns) presents the razor-sharp value proposition, verified runtime facts, and a single copyable installation snippet (`npx prism-mcp`). Right side (7 columns) embeds the interactive live AST & Box-Model Refraction Inspector.
- **Inline Image Typography**: A compact type-height triangular refraction prism glyph is embedded directly inline with the headline text, uniting the brand mark with the typographic flow.
- **CTA Restraint**: Exactly one primary CTA (`Install MCP Server`). No secondary "Learn more" buttons, no bouncing chevrons, no filler scroll prompts.
- **Zero Overlap**: Content and telemetry readouts never overlap text or interface frames.

## 5. Component Stylings

- **Buttons**:
  - Primary: Solid Prism Blue (`#3B82F6`) with white text, `6px` corner radius, `44px` minimum tap height, tactile `translateY(1px)` active press, zero outer glow.
  - Secondary: Surface Elevated (`#16161A`) with `1px solid var(--border-medium)` border, hover border `#3F3F46`, tactile active feedback.
- **Telemetry Rows**:
  - Key-value tabular format replacing floating pill cards: left-aligned Muted Steel label, right-aligned high-contrast monospaced tabular value.
- **Interactive Refraction Workbench**:
  - Live inspection viewport displaying interactive DOM element selection, live box-model breakdown (margin, border, padding, content in semantic spectral colors), and AST symbol trace tree.
- **Focus Indicators**:
  - High-contrast `2px solid var(--prism-blue)` outline with `2px` offset on all keyboard-navigable elements (`:focus-visible`).
- **States**:
  - Loading: Skeletal pulse matching component layout.
  - Empty: Structured telemetry guide on connecting target repositories or websites.

## 6. Layout Principles

- **Grid Architecture**: Strict CSS Grid layout structure; no Flexbox percentage calculations or `calc()` hacks.
- **Container Max-Width**: `1280px` maximum width with responsive side padding `clamp(1.25rem, 4vw, 3rem)`.
- **Vertical Rhythm**: Modular spacing `clamp(3.5rem, 7vw, 6rem)` with `1px` refraction boundary lines between major sections.
- **Asymmetric Layouts**: Banned 3-equal-card rows. Employ 2-column comparative stages, full-width diagnostic tables, and asymmetric inspection panes.
- **Mobile Collapsibility (`< 768px`)**: Single-column vertical stacking, `44px` minimum touch targets, code and telemetry table scroll isolated horizontally without viewport bleed.

## 7. Motion & Interaction

- **Spring Transitions**: `cubic-bezier(0.22, 1, 0.36, 1)` (spring `stiffness: 100, damping: 20`), duration `200ms–350ms`. Linear transitions are forbidden.
- **Transform / Opacity Only**: GPU-accelerated properties strictly animated (`transform`, `opacity`). Never animate layout dimensions (`width`, `height`, `padding`).
- **Spectral Refraction Reveal**: Staggered upward entrance (`translateY(8px)` -> `0`, `opacity: 0` -> `1`) on scroll entry via `IntersectionObserver`.
- **Reduced Motion**: All animations automatically disabled under `@media (prefers-reduced-motion: reduce)`.

## 8. Anti-Patterns (Banned)

- No emojis anywhere in the interface or documentation.
- No `Inter` or generic serif fonts.
- No pure black (`#000000`).
- No neon drop shadows or multi-layer frosted glassmorphism.
- No 3-column equal card layouts ("card soup").
- No generic AI placeholder names (`John Doe`, `Acme`).
- No fabricated telemetry benchmarks or invented user testimonials.
- No `LABEL // YEAR` decorative formatting.
- No AI marketing cliches ("Seamless", "Next-Gen", "Elevate", "Supercharge").
- No filler prompts ("Scroll down", "Swipe to explore").
- No custom mouse cursors.
