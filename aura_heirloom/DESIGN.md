# Design System: The Heirloom Editorial

This design system is a sophisticated framework crafted specifically for a high-end wedding photo-sharing experience. It moves away from the clinical feel of standard social apps, instead adopting the visual language of a luxury bridal editorial. Designed with a native Right-to-Left (RTL) mindset, it prioritizes elegant typography, tonal depth, and a sense of "breathtaking space" to honor the memories it hosts.

---

## 1. Overview & Creative North Star

### Creative North Star: "The Digital Curator"
The system should feel like a bespoke physical wedding album—tactile, precious, and intentional. We reject the "infinite feed" aesthetic in favor of curated moments. 

**Key Design Principles:**
*   **Intentional Asymmetry:** Break the grid. Place a large vertical image slightly offset from a text block to create a high-fashion layout.
*   **The Breath of the Page:** Use generous white space (surface-container-lowest) to ensure the UI never feels crowded. Every photo should feel like it has room to "breathe."
*   **RTL-First Elegance:** Every transition, gesture, and alignment is optimized for Hebrew. The flow moves naturally from right to left, ensuring the eye lands first on the most emotional content.

---

## 2. Colors & Surface Philosophy

The palette is anchored in **Champagne Gold (`primary`)** and **Soft Whites (`background`)**, with **Deep Terracotta (`tertiary`)** accents to provide a "floral" warmth.

### The "No-Line" Rule
To maintain an ethereal, high-end feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined solely through background color shifts. 
*   *Example:* A user’s profile header sits on `surface`. The photo gallery below it begins on a `surface-container-low` section to create a soft, natural break.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked fine papers. 
*   **Base:** `surface` (#fbf9f5)
*   **Secondary Sections:** `surface-container-low` (#f5f3ef)
*   **Interactive Cards:** `surface-container-lowest` (#ffffff) to create a subtle "lift" against the creamier backgrounds.

### The Glass & Gradient Rule
For floating elements (like an "Upload" button or a "Share" modal), use **Glassmorphism**. Apply `surface-variant` at 60% opacity with a `backdrop-blur` of 12px. Main CTAs should utilize a subtle linear gradient from `primary` (#775a19) to `primary-container` (#d4ad65) at a 135-degree angle to simulate the shimmer of gold silk.

---

## 3. Typography

The typography strategy pairs the timeless weight of **Noto Serif** with the modern, clean legibility of **Be Vietnam Pro**.

*   **Display (Noto Serif):** Used for couple names, event dates, and major emotional hooks. The large scale (`display-lg` at 3.5rem) emphasizes the celebratory nature.
*   **Headline & Title (Noto Serif / Be Vietnam Pro):** Headlines use the serif for a romantic feel, while Titles use the sans-serif for functional clarity.
*   **Body & Labels (Be Vietnam Pro):** These are kept clean and understated. In an RTL context, ensure the line height for Hebrew characters is increased by 1.2x compared to Latin defaults to prevent the "crowding" of diacritics.

---

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved through **Tonal Layering**. Instead of shadows, use `surface-container` tiers. A notification popup should be `surface-container-highest` placed atop a `surface-dim` overlay to create focus without artificial harshness.

### Ambient Shadows
Where floating is essential (e.g., a "Send Gift" button), use a "Champagne Shadow":
*   **Blur:** 24px
*   **Opacity:** 6%
*   **Color:** `#775a19` (a tint of the primary gold rather than grey).

### The "Ghost Border" Fallback
If an element (like an input field) requires a container on a matching background, use a **Ghost Border**: `outline-variant` (#d0c5af) at 15% opacity. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Rounded-xl, Gold Gradient, white text (`on-primary`). No shadow; use a subtle scale-up (1.02x) on interaction.
*   **Secondary:** `surface-container-lowest` background with a Ghost Border. Text in `primary`.
*   **Tertiary:** Text-only in `tertiary` (#7c5639). Ideal for "Cancel" or "Skip" actions.

### Cards & Lists
*   **Photo Cards:** No borders. Use `rounded-lg` (1rem). Images should have a 4% inner-glow to make them feel "set" into the page.
*   **The "No-Divider" Rule:** Never use horizontal lines to separate list items. Use 24px of vertical padding and a subtle shift to `surface-container-low` for every second item (zebra striping, but sophisticated).

### Signature Component: The "Memory Bloom"
A custom chip for photo tags. Use `tertiary-container` with a `rounded-full` shape. When selected, it should transition to a soft gradient of `tertiary` to `tertiary-fixed-dim`.

### Input Fields (RTL)
*   Labels must be right-aligned using `label-md`. 
*   The focus state should not be a thicker border, but a change in background to `primary-fixed` (#ffdea5) at 20% opacity and a `primary` gold cursor.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use asymmetrical margins. A photo on the right can have a 16px margin, while the text on the left has 32px.
*   **Do** use `notoSerif` for numbers (dates, times) to make them feel like a formal invitation.
*   **Do** ensure all icons are mirrored for RTL (e.g., the "back" arrow points right).

### Don't
*   **Don't** use pure black (#000000) for text. Always use `on-surface` (#1b1c1a) to maintain the soft, romantic contrast.
*   **Don't** use hard-edged corners. Stick to the `md` (0.75rem) and `lg` (1rem) roundedness scale to keep the interface "soft."
*   **Don't** use standard blue for links. Every interactive element must stay within the champagne and terracotta spectrum.