# Design System Strategy: The Financial Architect

## 1. Overview & Creative North Star
This design system is built upon the Creative North Star of **"The Digital Ledger."** In an industry cluttered with complex data and anxiety-inducing interfaces, this system treats financial information with editorial prestige. We move away from the "app-like" density of traditional banking to a layout that feels like a high-end financial broadsheet—clean, authoritative, and spacious.

The system breaks the "template" look through **Intentional Asymmetry**. We pair expansive white space (using the `20` and `24` spacing tokens) with high-contrast typography scales. By overlapping surface containers and using non-traditional content alignments, we create a sense of bespoke craftsmanship that signals to the user: "Your data is being handled with precision and care."

---

## 2. Colors & Surface Philosophy
The palette is rooted in deep, authoritative teals (`primary: #003345`) and airy neutrals (`background: #f8f9fb`). 

### The "No-Line" Rule
To achieve a premium, modern feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined solely through background color shifts or tonal transitions.
- Use `surface_container_low` for secondary content areas.
- Use `surface_container_lowest` (#ffffff) to highlight the most critical data points.
- Evolution of depth is achieved by placing a `surface_container_lowest` card on top of a `surface_container` background.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—stacked sheets of fine paper. 
- **Base Layer:** `surface` (#f8f9fb)
- **Content Blocks:** `surface_container_low` (#f2f4f6)
- **Interactive Cards:** `surface_container_lowest` (#ffffff)
- **Deep Context:** `surface_container_highest` (#e1e2e5) for sidebars or recessed navigation.

### The "Glass & Gradient" Rule
For floating elements like "Quick Action" menus or "Total Balance" summaries, use **Glassmorphism**. Apply `surface_container_low` at 80% opacity with a `backdrop-blur` of 12px. To provide visual "soul," use a subtle linear gradient on primary CTAs transitioning from `primary` (#003345) to `primary_container` (#004b63) at a 135-degree angle.

---

## 3. Typography: Editorial Authority
We utilize a pairing of **Manrope** for structural impact and **Inter** for data clarity.

*   **Display & Headlines (Manrope):** These are the "anchors." Use `display-lg` (3.5rem) for hero balance statements. The geometric nature of Manrope conveys stability and modernism.
*   **Titles & Body (Inter):** Inter is used for all transactional data. Use `title-md` (1.125rem) for category headers to ensure high legibility.
*   **Labels (Inter):** Use `label-md` in `on_surface_variant` (#40484c) for metadata. The reduced size and shifted color create a clear hierarchy that doesn't compete with the primary financial figures.

---

## 4. Elevation & Depth
Hierarchy is conveyed through **Tonal Layering** rather than traditional structural lines.

*   **The Layering Principle:** Depth is achieved by "stacking" surface tiers. A `surface_container_lowest` card sitting on a `surface_container_low` section creates a soft, natural lift without the need for heavy shadows.
*   **Ambient Shadows:** When a "floating" effect is required (e.g., a modal or a floating action button), shadows must be extra-diffused. Use a blur value of 24px-40px with an opacity of 4%-6%. The shadow color should be a tinted version of `on_surface` (#191c1e) to mimic natural light.
*   **The "Ghost Border" Fallback:** If a container sits on an identical color (rarely recommended), use a "Ghost Border" using `outline_variant` at 15% opacity. Never use 100% opaque borders.

---

## 5. Components

### Cards & Lists (The Ledger Style)
**Forbid the use of divider lines.** Separate transactions using vertical white space (Spacing `3` or `4`). 
- **The Financial Row:** Use a `surface_container_lowest` background for the row, with `8.5rem` (Spacing `24`) horizontal padding to create an editorial "gutter" effect.

### Buttons
- **Primary:** High-contrast `primary` background with `on_primary` text. Use `rounded-md` (0.375rem) for a professional, sharp look.
- **Tertiary/Ghost:** No background. Use `primary` text color. These should be used for low-emphasis actions like "View All."

### Input Fields
- Avoid "box" inputs. Use a "Minimalist Tray" style: a `surface_container_highest` background with a `rounded-sm` (0.125rem) bottom edge. 
- **Focus State:** Transition the background to `primary_fixed` and add a subtle `on_primary_container` glow.

### Statement Progress Chips
- Use `tertiary_container` for "In Progress" and `secondary_container` for "Categorized." 
- Chips should use `rounded-full` to provide a soft contrast to the sharp-edged cards.

---

## 6. Do’s and Don’ts

### Do:
- **Do** use `20` (7rem) and `24` (8.5rem) spacing tokens for top-level page margins to create a "gallery" feel.
- **Do** use `surface_tint` at 5% opacity as an overlay on images to integrate them into the brand's teal-heavy palette.
- **Do** prioritize the `display-sm` typography for large monetary values to give them the importance they deserve.

### Don’t:
- **Don't** use pure black (#000000). Always use `on_surface` (#191c1e) for text to maintain a premium, softened contrast.
- **Don't** use standard `1px` dividers between list items. Use spacing or a subtle shift from `surface` to `surface_container_low`.
- **Don't** use "Alert Red" for non-critical errors. Use `error_container` for a more sophisticated, less alarming notification.