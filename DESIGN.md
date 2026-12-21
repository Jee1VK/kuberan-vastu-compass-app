# DESIGN.md — KUBERAN Vastu Compass Design System Specification
<!-- Specification Standard: Google Stitch (Google Labs open-source DESIGN.md standard) -->
<!-- Author: Kuberan Silks Heritage Engineering -->
<!-- Version: 5.9.2 -->
<!-- Status: Active & Enforced -->

## 1. Surface Classification (`design-studio`)
- **Mode:** **Hybrid** (precision directional instrument + Vedic architectural reference)
- **Signature Moment:** Live inertia-smoothed compass mandala needle driven by circular trigonometric EMA (`atan2(avgSin, avgCos)`) with continuous angle unwrapping across North (`359° ↔ 0°`).

## 2. Design Tokens
### Kuberan Brand & Accent Tokens (Shared Across Suite)
- Imperial Maroon: `#6B1D2F`
- Antique Temple Gold: `#C5A059` (UI highlight `#D4A359`)
- Warm Pearl Ivory: `#FAFAF7` (high-contrast reading accents / print certificate)
- Charcoal Slate: `#1C1917`
- Auspicious Temple Green: `#1B4D3E`

### Instrument Surface Tokens (Dark Precision Dial Mode)
- Primary Canvas: `#07090E` / `#08111E`
- Elevated Glass Card: `rgba(18, 24, 37, 0.78)`
- Hairline Divider: `rgba(255, 255, 255, 0.08)`
- Primary Text: `#F1F5F9`
- Secondary Text: `#CBD5E1`
- Muted Caption: `#8492A6`

### Semantic Feedback Tokens
- Auspicious / Aligned: `#4ADE80` / `#10B981`
- Caution / Moderate Tilt: `#FDE68A` / `#EAB308`
- Avoid / Magnetic Interference: `#FCA5A5` / `#EF4444`

## 3. Typography & Indic Script Rules
- **UI Sans:** `-apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, sans-serif`
- **Numerals:** `font-variant-numeric: tabular-nums` on all degree readouts, MILS, back azimuths, solar angles, and Ayadi metrics.
- **Indic Scripts (`hi`, `kn`, `ta`, `te`):** Minimum `line-height: 1.75` via `body.lang-indic` so stacked conjuncts (*ottakshara / vattakshara*) and vowel matras never clip vertically.

## 4. Layout, Motion & Touch Craft
- **8-point spacing grid:** `4, 8, 16, 24, 32, 48, 64px` with `env(safe-area-inset-*)` support for notches and home indicators.
- **Thumb-zone navigation:** 5-item floating bottom dock (`Room Finder`, `Plot Tilt`, `Ayadi Calc`, `Audit Report`, `Calibrate`) localized across all 5 languages.
- **Motion safety:** All pulses, transitions, and animations respect `@media (prefers-reduced-motion: reduce)`.
- **Concentric radii & optical balance:** Circular dark-glass modal close controls matching the instrument surface.

## 5. Accessibility Baseline (WCAG 2.2 AA)
- **Pinch-to-zoom enabled:** Never set `user-scalable=no` or `maximum-scale=1.0`.
- **Touch targets:** Minimum `44×44px` hit area on interactive buttons, steppers, and modal close icons.
- **Keyboard support:** Visible `:focus-visible` gold ring and `Escape` key dismissal for open modals.
- **Icon labels:** Every icon-only button carries an explicit `aria-label`.
- **Anti-slop copy:** Avoid generic SaaS buzzwords (`unlock`, `elevate`, `seamless`, `supercharge`, `revolutionize`, `empower`).
