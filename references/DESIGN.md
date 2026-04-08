# Design System Document: High-End Editorial

## 1. Overview & Creative North Star

### The Creative North Star: "Architectural Precision"
This design system is built for 'Aquelos' to evoke the unwavering authority of a premier law firm blended with the forward-thinking clarity of a venture lab. We are moving away from the "corporate template" and toward a high-end editorial experience. 

The system rejects the clutter of traditional UI in favor of **Architectural Precision**. Every element must feel intentional, as if etched into a physical space. We achieve this through:
*   **Intentional Asymmetry:** Breaking the expected 12-column center-aligned grid to create tension and visual interest.
*   **Tonal Depth:** Using light and shadow (rather than lines) to define the environment.
*   **Negative Space as a Component:** Treating whitespace not as "empty," but as a structural element that guides the eye and provides breathing room for complex legal concepts.

## 2. Colors

The palette is strictly monochrome, relying on a sophisticated range of greys to create a sense of timelessness and premium quality.

| Token | Value | Role |
| :--- | :--- | :--- |
| `background` | `#131313` | The primary canvas; deep, immersive, and prestigious. |
| `primary` | `#ffffff` | Absolute high-contrast for primary actions and headlines. |
| `surface-container-low` | `#1b1b1b` | Subtle nesting for secondary sections. |
| `surface-container-high` | `#2a2a2a` | Elevated surfaces for prominent cards or modals. |
| `outline-variant` | `#474747` | Reserved for "Ghost Borders" only. |

### The "No-Line" Rule
To maintain a high-end aesthetic, **do not use 1px solid borders to section off content.** Sectioning must be achieved through background shifts. For example, a legal case study module in `surface-container-low` should sit directly against a `background` page without a stroke separating them.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. 
*   **Base:** `surface` (#131313).
*   **Recessed:** Use `surface-container-lowest` (#0e0e0e) for footer or utility areas.
*   **Elevated:** Use `surface-container-high` (#2a2a2a) to draw attention to a specific insight or CTA.

### The "Glass & Gradient" Rule
To add visual "soul," primary CTAs or hero sections may use a subtle linear gradient from `primary` (#ffffff) to `primary-container` (#d4d4d4). For floating navigation or overlays, utilize **Glassmorphism**: use a semi-transparent surface color with a `backdrop-filter: blur(20px)`.

## 3. Typography

The typography strategy pairs the technical rigor of **Space Grotesk** with the clean, legible authority of **Inter**.

*   **Display (Space Grotesk):** Large-scale, high-contrast, and often all-caps. This is the firm's voice—authoritative and modern. Use `display-lg` (3.5rem) for hero statements with tight letter-spacing (-0.02em).
*   **Body (Inter):** Used for nuance and detail. `body-lg` (1rem) provides a comfortable reading experience for complex legal text.
*   **Labels (Inter):** All-caps, tracked out (+0.05em) at `label-sm` (0.6875rem) to mimic architectural blueprints or premium watch face markings.

## 4. Elevation & Depth

We eschew traditional drop shadows for **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by stacking tiers. A `surface-container-high` card placed on a `surface` background creates a natural lift.
*   **Ambient Shadows:** If a floating element is required (like a custom cursor or a mobile menu), use a shadow with a blur of 40px-60px at 6% opacity, using the `on-surface` color. It should feel like a soft glow rather than a shadow.
*   **The "Ghost Border" Fallback:** If a boundary is required for accessibility, use the `outline-variant` (#474747) at **15% opacity**. It should be barely perceptible—visible only when looking for it.

## 5. Components

### Buttons
*   **Primary:** Solid `primary` (#ffffff) with `on-primary` (#1a1c1c) text. Sharp 0px corners.
*   **Secondary:** Ghost style. Transparent background with a `primary` "Ghost Border" (20% opacity) and `primary` text.
*   **States:** On hover, primary buttons should shift to `primary-container` (#d4d4d4). Secondary buttons should increase border opacity to 100%.

### Input Fields
*   **Style:** No background. A single 1px line at the bottom using `outline-variant`.
*   **Focus:** The bottom line becomes `primary` (#ffffff). Label shifts to `label-sm` and moves above the field.

### Cards & Lists
*   **Strict Rule:** No dividers. Separate list items using the Spacing Scale (minimum 32px vertical gap) or subtle background shifts between `surface` and `surface-container-low`.
*   **Interactive Cards:** On hover, the background shifts from `surface` to `surface-container-highest` (#353535) with a 200ms ease-in-out transition.

### Signature Component: The "Aquelos" Reveal
For legal expertise sections, use large-scale imagery that partially overlaps text containers. Use `surface-bright` (#393939) for image overlays to keep photos within the monochrome spectrum.

## 6. Do's and Don'ts

### Do
*   **Do** use 0px border radius for everything. Sharp edges convey corporate discipline.
*   **Do** use extreme contrast. A white headline on a near-black background is the signature of this system.
*   **Do** use "Editorial Spacing." Give content 2x more whitespace than you think it needs.

### Don't
*   **Don't** use rounded corners. It breaks the architectural integrity of the brand.
*   **Don't** use standard "grey" shadows. They look muddy. Use ambient, low-opacity tints.
*   **Don't** use icons unless absolutely necessary. Rely on typography and "Fine Lines" (ghost borders) to direct the user.
*   **Don't** use center-alignment for long-form text. Stick to left-aligned editorial layouts.