# Prism Design System Specification (`DESIGN.md`)

## 1. Visual Identity & Design Philosophy

Prism is an infrastructure-grade MCP server and verification engine engineered for AI coding agents. The design language directly reflects its architectural role:

- **Optical Refraction**: Drawing inspiration from classical optics—where white light is decomposed deterministically into pure spectral wavelengths without distortion. Visual indicators leverage restrained chromatic dispersion (subtle refraction lines) to denote boundaries, precision layers, and inspection states.
- **Precise Measurement Instrument**: UI surfaces resemble high-precision laboratory and telemetry instruments. Layouts emphasize exact numbers, tabular figures, deterministic bounding geometries, and unambiguous hierarchy over ornamental decoration.
- **Deep Neutral Base**: A zero-distraction foundation anchored in obsidian (`#09090b`) and deep zinc tones (`#0f0f12`, `#16161a`), providing contrast and reading comfort for sustained technical analysis.
- **Monochrome Hairline Borders**: 1px crisp, non-blurry borders (`#1f1f24`, `#27272a`) defining structural containment without card clutter or excessive elevation drop-shadows.
- **Restrained Electric Accent**: Controlled application of optical blue (`#3b82f6` / `#60a5fa`) and spectral accents (violet `#8b5cf6`, emerald `#10b981`, amber `#f59e0b`, rose `#f43f5e`) reserved exclusively for semantic statuses, active selections, and telemetry cues.
- **Mathematical Precision**: Explicit 8pt/4pt modular grids, monospaced data alignment, tabular numerals (`font-variant-numeric: tabular-nums`), and strict layout boundaries.

---

## 2. Design Tokens

### 2.1 Color System

#### Base & Surface Palette
| Token | Hex / Value | Description / Usage |
|---|---|---|
| `--bg-canvas` | `#09090b` | Base canvas background |
| `--bg-surface` | `#0f0f12` | Primary container & card background |
| `--bg-surface-elevated` | `#16161a` | Elevated surface (headers, tables, active states) |
| `--bg-surface-subtle` | `#1c1c22` | Subtle secondary container background |
| `--bg-overlay` | `rgba(9, 9, 11, 0.85)` | Modal / overlay backdrop with high opacity |

#### Hairline Borders & Rules
| Token | Hex / Value | Description / Usage |
|---|---|---|
| `--border-subtle` | `#1f1f24` | 1px hairline structural boundary & section borders |
| `--border-medium` | `#27272a` | Interactive default border & divider |
| `--border-prominent` | `#3f3f46` | Hover & emphasized container borders |
| `--border-focus` | `rgba(59, 130, 246, 0.6)` | Keyboard focus ring & target selection |

#### Typography & Content Neutral Contrast
| Token | Hex / Value | Description / Usage |
|---|---|---|
| `--text-primary` | `#f4f4f6` | Primary headings, prominent values, active copy |
| `--text-secondary` | `#a1a1aa` | Body copy, descriptions, secondary labels |
| `--text-tertiary` | `#71717a` | Metadata labels, telemetry keys |
| `--text-muted` | `#52525b` | Disabled labels, subtle prompts |
| `--text-inverse` | `#09090b` | Inverted text on vibrant accent surfaces |

#### Optical Brand Accents & Spectral Dispersion
| Token | Hex / Value | Usage |
|---|---|---|
| `--prism-blue` | `#3b82f6` | Primary action, focus outlines, brand mark |
| `--prism-blue-hover` | `#2563eb` | Primary action hover |
| `--prism-blue-light` | `#60a5fa` | Eyebrow badges, active target highlights |
| `--prism-blue-dim` | `rgba(59, 130, 246, 0.12)` | Tinted accent badge & table background |
| `--prism-blue-border`| `rgba(59, 130, 246, 0.35)` | Accent border |
| `--prism-violet` | `#8b5cf6` | AST function nodes, secondary refraction line |
| `--prism-violet-dim`| `rgba(139, 92, 246, 0.12)` | AST function badge background |
| `--prism-emerald` | `#10b981` | Success state, verified WCAG AAA, zero drift |
| `--prism-emerald-dim`| `rgba(16, 185, 129, 0.12)` | Success badge background |
| `--prism-amber` | `#f59e0b` | Margin box-model marker, warnings |
| `--prism-amber-dim` | `rgba(245, 158, 11, 0.12)` | Warning badge background |
| `--prism-rose` | `#f43f5e` | Critical errors, layout regression flags |
| `--prism-rose-dim` | `rgba(244, 63, 94, 0.12)` | Danger badge background |

#### Optical Refraction Gradients
- **Hairline Refraction Rule**:
  `--prism-refraction-line`: `linear-gradient(90deg, #3b82f6 0%, #8b5cf6 50%, #10b981 100%)`
  *(Applied as a 1px absolute hairline via `.hairline-border-top` / `.hairline-top::before`)*
- **Refraction Surface Tint**:
  `--prism-gradient-subtle`: `linear-gradient(135deg, rgba(59, 130, 246, 0.08) 0%, rgba(139, 92, 246, 0.04) 50%, transparent 100%)`

---

### 2.2 Typography Scale & Font Families

#### Font Families
- **Sans (Interface & Headings)**:
  `--font-sans`: `'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', Roboto, sans-serif`
- **Monospace (Code, Telemetry, Numbers)**:
  `--font-mono`: `'JetBrains Mono', 'Fira Code', Menlo, Monaco, Consolas, monospace`

#### Type Scale
| Token | Rem | Px Equiv | Line Height | Letter Spacing |
|---|---|---|---|---|
| `--text-xs` | `0.75rem` | 12px | 1.4 | `0.04em` / `var(--tracking-wide)` |
| `--text-sm` | `0.84375rem` | 13.5px | 1.5 | `var(--tracking-mono)` on code |
| `--text-base` | `0.9375rem` | 15px | 1.6 | `var(--tracking-normal)` |
| `--text-lg` | `1.0625rem` | 17px | 1.4 | `var(--tracking-tight)` |
| `--text-xl` | `1.25rem` | 20px | 1.3 | `var(--tracking-tight)` |
| `--text-2xl` | `1.5rem` | 24px | 1.25 | `var(--tracking-tight)` |
| `--text-3xl` | `2.0rem` | 32px | 1.2 | `var(--tracking-tight)` |
| `--text-4xl` | `2.5rem` | 40px | 1.15 | `var(--tracking-tight)` |
| `--text-5xl` | `3.25rem` | 52px | 1.1 | `var(--tracking-tighter)` |
| `--text-6xl` | `4.0rem` | 64px | 1.05 | `var(--tracking-tighter)` |

---

### 2.3 Modular Spacing & Grid

Built upon a strict 8px grid with 4px half-step for micro-alignment:

| Token | Value | Token | Value |
|---|---|---|---|
| `--space-1` | 4px | `--space-10` | 40px |
| `--space-2` | 8px | `--space-12` | 48px |
| `--space-3` | 12px | `--space-16` | 64px |
| `--space-4` | 16px | `--space-20` | 80px |
| `--space-5` | 20px | `--space-24` | 96px |
| `--space-6` | 24px | `--space-32` | 128px |
| `--space-8` | 32px | | |

---

### 2.4 Border Radii & Hairline Rules

- `--radius-xs`: `3px` *(badges, telemetry tags, micro-buttons)*
- `--radius-sm`: `6px` *(buttons, input fields)*
- `--radius-md`: `8px` *(cards, comparison table containers, CLI blocks)*
- `--radius-lg`: `12px` *(workbench viewport)*
- `--radius-xl`: `16px` *(dialog / floating sheets)*
- `--radius-pill`: `9999px` *(status pills, agent ecosystem badges)*

#### Hairline Rules Specification
- **1px Crisp Dividers**: Standard border thickness is strictly `1px solid var(--border-subtle)` to avoid fuzzy anti-aliasing.
- **Top Refraction Hairline**:
  ```css
  .hairline-border-top,
  .hairline-top::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: var(--prism-refraction-line);
    opacity: 0.8;
    pointer-events: none;
  }
  ```

---

## 3. Anti-Slop Audit Principles

1. **No Gratuitous Glassmorphism**: Blurred translucent backgrounds are strictly restricted to the sticky navigation bar (`rgba(9, 9, 11, 0.8)` with `backdrop-filter: blur(12px)`) for content legibility during scroll. No multi-layer nested frosted glass.
2. **No Neon Rainbow Gradients**: Vibrant linear gradients across content surfaces are prohibited. All background containers use opaque or subtle monochrome foundations (`--bg-canvas`, `--bg-surface`).
3. **No Card-Soup Overkill**: Cards are structured around content necessity. Telemetry values sit in compact key-value tabular rows (`.telemetry-row`), avoiding individual floating pill cards for every metric.
4. **Accessible Focus Rings**: All interactive elements (`.btn`, `.nav-link`, `.cli-copy-btn`, `.workbench-tab`) provide explicit, high-contrast `:focus-visible` outlines (`2px solid var(--prism-blue)` with offset).
5. **Deterministic Contrast**: WCAG 2.1 AA/AAA contrast adherence across all body and telemetry text. Tabular numerals enabled for drift-free metric comparison.
