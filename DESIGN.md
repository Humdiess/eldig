# DESIGN.md: Direction & Identity - Eldig 2

## 1. Identity & Purpose
- **Product**: Eldig 2 (Digital Electronics Learning Feed & Post-Test CBT Simulator)
- **Target Audience**: Students, laboratory assistants, and engineers studying sequential & combinational digital circuits (Modul 1 s/d 11).
- **Core Aesthetic**: Dark laboratory instrument / oscilloscope interface. Crisp signal traces, legible truth tables, and intentional hardware-inspired feedback.
- **Dials**: `ENERGY 2 / RHYTHM 2 / MOTION 2`

---

## 2. Dials Justification
- **ENERGY 2 (Balanced)**: Serious educational tool with high focus. Clear visual hierarchy without distracting rainbow glow or gratuitous decorative gradients.
- **RHYTHM 2 (Structured Variation)**: Consistent slide structure (Module Tag, Table, Circuit Diagram, Row Inspector, 4-Tab Analysis, Action Dock) with authentic schematic variation per module.
- **MOTION 2 (Intentional Motion)**: Animated signal flow along SVG circuit paths (`wire-flow`), subtle particle reward on correct answers, and instant keyboard snap navigation. All non-essential animations honor `prefers-reduced-motion`.

---

## 3. Color System (Strict Palette)
- **Background Core**: `#09090b` (Zinc 950)
- **Surface Elevation**: `#18181b` (Zinc 900) & `#27272a` (Zinc 800)
- **Border Hierarchy**: `#3f3f46` (Zinc 700) for active, `#27272a` for subtle
- **High-Contrast Typography**:
  - Primary text: `#fafafa` (Zinc 50, contrast ratio > 14:1)
  - Secondary text: `#a1a1aa` (Zinc 400, contrast ratio > 5.8:1, passes WCAG AA 4.5:1)
- **Logic Signals**:
  - Active / Logic 1: `#10b981` (Emerald)
  - Bus / Clock flow: `#38bdf8` (Sky)
  - Complement / Alert: `#f43f5e` (Rose)
  - Inactive / Logic 0: `#52525b` (Zinc 600)
  - XP / Mastery: `#f59e0b` (Amber)

---

## 4. Typography
- **Sans (`Inter`)**: Clean, objective, distraction-free reading for technical definitions, explanations, and exam questions.
- **Mono (`JetBrains Mono`)**: Strict tabular lining for truth table values (`0`, `1`, `X`), IC pin identifiers, and binary timing readouts.

---

## 5. Interaction & Craftsmanship Rules
- **No dead controls (R-26)**: Every button, toggle, and tab performs a concrete action or state change.
- **Keyboard First (R-32)**: Full hotkey navigation (`↑`/`↓`, `1`-`4`, `P`, `Q`, `C`, `Z`, `T`, `E`, `M`, `Esc`). Visible outline focus for all controls.
- **No Em Dashes (R-02)**: Copy uses standard colons, commas, or parentheses.
- **Accessibility (R-39)**: Interactive cursor pointer on enabled elements, not-allowed on disabled elements. Responsive mobile touch targets >= 44px. No viewport zoom blocking.
