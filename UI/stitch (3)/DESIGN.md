# Design System Strategy: Wadha

## 1. Overview & Creative North Star: "The Architectural Anchor"
The visual identity for **Wadha** is rooted in the concept of *Architectural Anchor*. In a volatile financial landscape, Wadha represents the unwavering foundation—a space where clarity meets substance. We move beyond the "fintech-standard" of playful illustrations and thin lines, opting instead for a high-end editorial experience that feels curated and permanent.

The design breaks the traditional "template" look through **Intentional Asymmetry**. We utilize the `display-lg` typography to anchor layouts, often offset against generous whitespace to create a sense of breathing room and premium authority. By overlapping elements and utilizing high-contrast typography scales, we transform a functional tool into a sophisticated digital environment.

---

## 2. Colors & Atmospheric Depth
Wadha’s palette is dominated by the deep, authoritative `primary` (#003345) and the expansive `surface` (#f8f9fb). 

### The "No-Line" Rule
To achieve a signature, premium feel, **1px solid borders are strictly prohibited** for sectioning. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section sitting on a `surface` background provides all the structural definition required without the "cheapening" effect of a stroke.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine paper.
- **Base Layer:** `surface` (#f8f9fb).
- **Secondary Sectioning:** `surface-container-low` (#f2f4f6).
- **Interactive Cards:** `surface-container-lowest` (#ffffff).
- **Call-outs:** `primary-container` (#004b63) with `on-primary` (#ffffff) text.

### The "Glass & Gradient" Rule
To add "soul" to the financial data, main CTAs and hero backgrounds should utilize a subtle linear gradient transitioning from `primary` (#003345) to `primary-container` (#004b63). Floating navigation elements should utilize **Glassmorphism**: a semi-transparent `surface-container-lowest` with a 20px backdrop-blur to allow underlying data to bleed through softly.

---

## 3. Typography: Editorial Authority
We use **Manrope** across all scales, relying on weight and size—rather than different fonts—to create hierarchy.

- **Display (lg, md, sm):** These are our "Anchor" points. Use `display-lg` (3.5rem) for hero statements with tight letter-spacing. It should feel heavy and undeniable.
- **Headline & Title:** Use these to categorize data. `headline-lg` (2rem) provides a clear entry point for section content.
- **Body (lg, md, sm):** Information density is managed through `body-md` (0.875rem). In financial tables, use `body-sm` for secondary data to maintain a clean aesthetic.
- **Labels:** `label-md` (0.75rem) should be used for metadata and overlines, always in uppercase with a slight letter-spacing increase to denote a "system" voice.

---

## 4. Elevation & Depth: Tonal Layering
Wadha rejects the traditional drop-shadow-heavy "material" look in favor of **Tonal Layering**.

- **The Layering Principle:** Instead of shadows, achieve depth by placing a `surface-container-lowest` card on a `surface-container-low` background. This creates a soft, natural lift.
- **Ambient Shadows:** If a floating element (like a modal) requires a shadow, it must be an "Ambient Shadow": a large blur (30px-50px) at 4% opacity, using a tinted version of `on-surface` (#191c1e).
- **The "Ghost Border" Fallback:** If a border is required for accessibility in input fields, use the `outline-variant` (#c0c7cd) at **20% opacity**. Never use 100% opaque borders.

---

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary` to `primary-container`), `md` (0.375rem) roundedness, and `on-primary` text.
- **Secondary:** `surface-container-high` background with `on-surface` text. No border.
- **Tertiary:** Text-only using `primary-container` color, reserved for low-emphasis actions.

### Input Fields
- **Styling:** Use a `surface-container-lowest` fill with a "Ghost Border." 
- **Focus State:** Transition the Ghost Border to a 1px `primary` stroke to signal active intent.
- **Typography:** Labels use `label-md`; input text uses `body-md`.

### Cards & Data Lists
- **The Divider Ban:** Strictly forbid 1px dividers between list items. Use **Vertical White Space** (spacing scale `6` or `8`) to separate items.
- **Contextual Grouping:** Group related financial data within a `surface-container-low` wrapper to distinguish it from the main `surface`.

### Additional Component: The "Insight Rail"
A bespoke component for Wadha. A vertical, narrow container (`surface-container-highest`) used for real-time financial metrics or "Quick Actions," utilizing `glassmorphism` to feel docked yet light.

---

## 6. Do’s and Don’ts

### Do:
- **Use the Spacing Scale:** Rely on large gaps (`16` or `20`) to create an "Editorial" feel between major sections.
- **Embrace Asymmetry:** Align text to the left while keeping visual elements (like charts) floating with organic offsets.
- **Layer Surfaces:** Use the full range of `surface-container` tokens to build 3D depth without shadows.

### Don't:
- **Don't use "True Black":** Always use `on-surface` (#191c1e) for text to maintain a soft, premium feel.
- **Don't use 100% Opaque Borders:** This creates "boxiness" which contradicts the Wadha fluid aesthetic.
- **Don't use Standard Shadows:** Avoid the default "Drop Shadow" presets in design tools; they are too aggressive for this system.