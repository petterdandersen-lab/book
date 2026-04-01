# Design System Strategy: The Architectural Curated Interface

## 1. Overview & Creative North Star
**Creative North Star: "The Orchestrated Workspace"**

This design system rejects the "utilitarian spreadsheet" aesthetic common in asset management. Instead, we move toward a "High-End Editorial" experience. We treat office assets—desks, monitors, conference rooms—not as inventory line items, but as premium destinations. 

By leveraging **Intentional Asymmetry** and **Tonal Depth**, we break the rigid, boxed-in grid. The interface should feel like a high-end architectural magazine: airy, authoritative, and sophisticated. We replace harsh structural lines with "breathing zones" (whitespace) and layered surfaces to guide the user’s eye naturally through the booking flow.

---

## 2. Colors: Depth Over Definition

Our palette utilizes corporate blues (`primary`) and sophisticated teals (`secondary`) to establish trust, but we apply them through a lens of environmental layering.

### The "No-Line" Rule
**Borders are a failure of hierarchy.** In this system, 1px solid borders are strictly prohibited for sectioning. Boundaries must be defined solely through background color shifts.
*   **Implementation:** Place a `surface-container-lowest` card (Pure White) onto a `surface-container-low` (#f1f4f6) section. The contrast is felt, not seen.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of fine paper. 
*   **Base:** `background` (#f8f9fa).
*   **Structural Zones:** `surface-container` (#eaeff1) for sidebars or secondary navigation.
*   **Active Workspaces:** `surface-container-lowest` (#ffffff) for the primary content area.

### The "Glass & Gradient" Rule
To elevate the experience from "tool" to "premium service," use **Glassmorphism** for floating overlays (e.g., booking confirmation modals). 
*   **Spec:** `surface-variant` at 70% opacity with a `24px` backdrop-blur. 
*   **Signature Textures:** Apply a subtle linear gradient from `primary` (#0056d2) to `primary-dim` (#004bb9) on main booking CTAs to give them a tactile, "clickable" soul.

---

## 3. Typography: The Editorial Scale

We utilize two distinct sans-serifs to balance personality with high-speed legibility.

*   **Display & Headlines (Manrope):** This is our "Editorial Voice." Manrope’s geometric yet warm curves provide a modern, premium feel. Use `display-lg` and `headline-md` for page titles and asset names to create an authoritative focal point.
*   **Body & Labels (Inter):** This is our "Functional Voice." Inter is optimized for the high-density information required in booking calendars and asset specs. 

**Hierarchy Strategy:** 
Use extreme scale contrast. Pair a `headline-lg` title with a `label-md` uppercase subtitle (using `on-surface-variant`) to create a professional, "designed" look that standard "16px body text" layouts lack.

---

## 4. Elevation & Depth: Tonal Layering

Traditional drop shadows often feel "muddy." We achieve lift through light physics.

*   **The Layering Principle:** Avoid shadows for static elements. Instead, use the **Spacing Scale** (specifically `spacing-8` or `spacing-10`) combined with a transition from `surface` to `surface-container-high` to denote a change in information priority.
*   **Ambient Shadows:** For floating elements (Modals, Dropdowns), use an "Air Shadow":
    *   `Box-shadow: 0 12px 40px rgba(43, 52, 55, 0.06);` 
    *   The shadow color is a tinted version of `on-surface` (#2b3437), never pure black.
*   **The "Ghost Border" Fallback:** If accessibility requires a container edge, use a "Ghost Border": `outline-variant` (#abb3b7) at **15% opacity**. It provides a suggestion of a boundary without cluttering the visual field.

---

## 5. Components: The Primitive Set

### Buttons
*   **Primary:** Gradient of `primary` to `primary-dim`. `Rounded-md` (0.375rem). No border.
*   **Secondary:** `surface-container-highest` background with `on-surface` text.
*   **Tertiary:** No background. Text uses `primary` tokens.

### Cards & Asset Lists
*   **Strict Rule:** No dividers. Use `spacing-6` (1.5rem) of vertical whitespace to separate list items.
*   **Interaction:** On hover, a card should shift from `surface-container-lowest` to `surface-bright`, accompanied by the "Ambient Shadow" defined above.

### Input Fields
*   **State:** Use `surface-container-low` for the input background. On focus, transition the background to `surface-container-lowest` and apply a 1px "Ghost Border" using `primary`.
*   **Labels:** Always use `label-md` in `on-surface-variant` positioned precisely `spacing-1.5` above the input.

### Asset Chips (Status)
*   **Available:** `secondary-container` background with `on-secondary-container` text.
*   **Booked:** `surface-variant` background with `outline` text.
*   **Shape:** `Rounded-full` for a "pill" look that contrasts against the `rounded-md` cards.

---

## 6. Do’s and Don'ts

### Do
*   **Do** embrace asymmetry. Align a large `display-md` headline to the left while keeping your booking CTA floating on a `surface-container` panel on the right.
*   **Do** use `primary-fixed-dim` for subtle background highlights behind important asset icons.
*   **Do** treat white space as a first-class citizen. If a layout feels "crowded," double the spacing token rather than adding a divider line.

### Don't
*   **Don't** use 100% black text. Always use `on-surface` (#2b3437) to maintain a soft, premium contrast.
*   **Don't** use standard "Blue" links. Use the `primary` token with an underline offset by `spacing-0.5`.
*   **Don't** use `rounded-none` (0px). Even the most professional office tool needs the "softness" of the `rounded-sm` or `rounded-md` scale to feel modern.