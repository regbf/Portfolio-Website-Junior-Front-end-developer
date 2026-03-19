# Design System Document

## 1. Overview & Creative North Star
### Creative North Star: "The Precision Curator"
This design system moves beyond the generic "developer template" to create a high-end, editorial experience. It treats code as craft and the portfolio as a digital gallery. By prioritizing high-contrast typography, intentional asymmetry, and deep tonal layering, we move away from "boxed-in" layouts.

The "Precision Curator" avoids rigid structural lines, instead using expansive whitespace and subtle shifts in surface color to guide the eye. It is minimalist but not empty; it is clean but possesses a "soul" through refined motion and glass-like textures.

---

## 2. Colors
The palette is rooted in sophisticated neutrals, using a spectrum of cool grays and crisp whites, punctuated by a singular, authoritative Electric Blue.

*   **Primary (#004fa8):** To be used as a "laser pointer"—highly intentional and sparingly applied to draw focus to primary calls-to-action or critical status indicators.
*   **The "No-Line" Rule:** We do not use 1px solid borders to define sections. Visual separation is achieved through background transitions. For example, a project gallery section should use `surface-container-low` to sit naturally against a `surface` background without the need for a "divider."
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers. 
    *   Base Layer: `surface` (#f8f9fb)
    *   Section Layer: `surface-container-low` (#f2f4f6)
    *   Interactive Components: `surface-container-highest` (#e0e3e5)
*   **The Glass & Gradient Rule:** For floating elements like navigation bars or hover cards, use Glassmorphism. Implement a semi-transparent `surface-container-lowest` with a `backdrop-blur(12px)`. To add "visual soul," apply a subtle linear gradient to primary buttons (transitioning from `primary` to `primary-container`).

---

## 3. Typography
The typography system balances the architectural feel of **Plus Jakarta Sans** with the functional clarity of **Inter**.

*   **Display & Headlines (Plus Jakarta Sans):** Used for high-impact editorial moments. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) to create a bold, "curated" aesthetic for hero sections.
*   **Title & Body (Inter):** Used for technical descriptions and content. Inter provides the "Developer" feel—rational, readable, and precise.
*   **Label & Detail:** Use `label-sm` (0.6875rem) in all-caps with increased letter-spacing (0.05em) for metadata like "Languages" or "Date," mimicking the look of an architectural blueprint.

---

## 4. Elevation & Depth
We eschew traditional drop shadows for **Tonal Layering**, creating a softer, more premium sense of depth.

*   **The Layering Principle:** Depth is "found," not "added." A card (using `surface-container-lowest`) placed on a section (using `surface-container-low`) creates a natural, soft lift.
*   **Ambient Shadows:** If a floating effect is required (e.g., a modal or mobile menu), use an expansive, low-opacity shadow. 
    *   *Spec:* `box-shadow: 0 20px 40px rgba(25, 28, 30, 0.06);` (using a tinted `on-surface` color).
*   **The Ghost Border:** If a boundary is required for accessibility, use the `outline-variant` token at 15% opacity. Never use 100% opaque borders.
*   **Glassmorphism:** Navigation components should feel like a pane of frosted glass floating above the content. Use `surface-container-lowest` at 80% opacity with a blur effect to maintain context of the content scrolling underneath.

---

## 5. Components

### Buttons
*   **Primary:** High-gloss. Use `primary` background with `on-primary` text. Apply `rounded-lg` (0.5rem). On hover, transition the background to a subtle gradient.
*   **Tertiary:** No background or border. Use `primary` text. On hover, apply a `surface-container-high` background shift with a `400ms` ease-in-out transition.

### Cards (Project Items)
*   **Styling:** Forbid all divider lines. Use `surface-container-low` as the card base. 
*   **Interaction:** On hover, the card should transition to `surface-container-highest` and "lift" slightly (2px Y-axis shift) with an ambient shadow. 

### Chips (Tech Stack Tags)
*   Use `surface-container-high` for the background with `on-surface-variant` text.
*   Shape: `rounded-full` for a soft, pill-like aesthetic that contrasts with the architectural grid.

### Input Fields
*   **Base:** `surface-container-low`. 
*   **Border:** Use a "Ghost Border" (15% opacity `outline`). 
*   **Focus State:** The border transitions to 100% opacity `primary`, and the label shifts to `primary` color.

### Navigation (The Signature Element)
*   A "floating" dock style navigation. Use a semi-transparent `surface-container-lowest` with a `rounded-xl` corner radius. This emphasizes the "mobile-first" approach even on desktop.

---

## 6. Do's and Don'ts

### Do
*   **Do** use the Spacing Scale `24` (6rem) for vertical separation between major sections to let the design "breathe."
*   **Do** use `on-surface-variant` for secondary text to create a clear visual hierarchy against the primary headlines.
*   **Do** ensure all interactive states (hover, focus, active) have a minimum transition time of `200ms` for a premium, liquid feel.

### Don't
*   **Don't** use pure #000000 for text. Use `on-surface` (#191c1e) to maintain a soft, professional tone.
*   **Don't** use 1px solid borders to wrap cards or separate header/footer. Use background tonal shifts or white space.
*   **Don't** cram content. If a section feels "busy," double the spacing token (e.g., move from `spacing-10` to `spacing-20`).
*   **Don't** use high-contrast shadows. If you can see the edge of the shadow, it is too dark. It should feel like a soft glow.