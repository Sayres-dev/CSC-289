# Design System Specification: Clinical Precision & Human Vitality

## 1. Overview & Creative North Star: "The Digital Clinician"
The creative north star for this design system is **"The Digital Clinician."** This isn't just a dashboard; it is a high-end, editorial-grade medical tool that balances the cold precision of laboratory data with the warmth of human wellness. 

To move beyond the "standard SaaS" look, we reject the rigid, boxed-in grid. Instead, we utilize **Intentional Asymmetry** and **Tonal Depth**. Imagine a physical desk in a modern clinic: stacks of high-quality paper, glass slides, and soft light. We use overlapping elements and breathing room to create a sense of calm authority. We don't use lines to separate ideas; we use space and light.

---

## 2. Colors & Surface Philosophy
Our palette is rooted in the authority of `primary` (#041839) but softened by a clinical ecosystem of greys and blues.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. 
*   **How to define boundaries:** Use background shifts. A `surface-container-low` should sit on a `surface` (#F7F9FC) background. 
*   **The Goal:** Eliminate visual noise. The UI should feel seamless, like a single continuous piece of frosted glass.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the `surface-container` tiers to create depth:
1.  **Level 0 (Base):** `surface` (#F7F9FC) - The primary canvas.
2.  **Level 1 (Sections):** `surface-container-low` - For large secondary areas.
3.  **Level 2 (Active Cards):** `surface-container-lowest` (#FFFFFF) - For primary data points.
4.  **Level 3 (Pop-overs):** `surface-bright` (#F7F9FC) - For elevated interaction.

### The "Glass & Gradient" Rule
To evoke a "Medical-Grade" feel, use **Glassmorphism**. For floating navigation or modal overlays, use `surface-container-lowest` at 80% opacity with a `backdrop-filter: blur(12px)`. 
*   **Signature Textures:** Main CTAs and Hero backgrounds must use a subtle linear gradient: `primary` (#041839) to a supporting shade at a 135-degree angle. This adds a "weighted" professional polish.

---

## 3. Typography: Editorial Authority
We utilize a dual-typeface system (Manrope and Inter) to distinguish between **Clinical Data** and **Human Narrative.**

*   **The Display Scale (Manrope):** Used for `display-lg` through `headline-sm`. Manrope’s geometric but open curves feel modern and trustworthy. Use `headline-lg` (2rem) for patient names and primary biometric headings.
*   **The Functional Scale (Inter):** Used for `title-lg` down to `label-sm`. Inter is the industry standard for legibility. 
*   **Hierarchy Note:** Use muted contrast for secondary labels. The contrast between a bold `display-md` value (e.g., "72 BPM") and a small, muted `label-md` ("Resting Heart Rate") creates an editorial, high-end feel.

---

## 4. Elevation & Depth
Traditional drop shadows are forbidden. We use **Tonal Layering** and **Ambient Light.**

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. The slight shift from white to light grey provides "soft lift."
*   **Ambient Shadows:** If an element must float (e.g., a critical alert), use a shadow with a 32px blur, 0px offset, and 4% opacity using the `primary` color (#041839) as the shadow tint. This mimics natural light passing through medical glass.
*   **The "Ghost Border":** For input fields or where accessibility requires a boundary, use a faint outline at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Clinical Cards
*   **Constraint:** No borders. No dividers.
*   **Styling:** Use `surface-container-lowest` (#FFFFFF) with moderate (`2`) corner radius. 
*   **Content:** Group data points using vertical white space (24px - 32px). Use a `secondary` (#006398) accent bar (2px width) on the left side of a card to indicate an "active" or "selected" biometric stream.

### Action Elements (Buttons)
*   **Primary:** A gradient using `primary` (#041839). White text. Pill-shaped (`3`) roundedness for maximum interactability.
*   **Accent (Individual/Critical):** Use `tertiary` (#E63329) for high-alert "Red" actions. This avoids "Emergency Room" panic while maintaining urgency.
*   **Tertiary:** No background. Use `on_surface` text with a subtle ghost border on hover.

### Biometric Data Visuals (Charts)
*   **Visual Soul:** Data lines should be `secondary` (#006398) with a soft glow beneath the line. 
*   **Interaction:** Tooltips must use Glassmorphism (`surface-container-highest` at 90% opacity + blur) to avoid obscuring underlying data.

### Input Fields
*   **Styling:** `surface-container-low` background, no border. On focus, shift background to `surface-container-lowest` and add a 1px primary ghost border (20% opacity).

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts. A large metric on the left balanced by three small labels on the right creates a premium "magazine" feel.
*   **Do** use `tertiary` for individual account types to signify personalized, high-touch care.
*   **Do** prioritize white space. With a `spacing` scale of 3, medical apps must feel "breathable" and editorial.

### Don't:
*   **Don't** use 100% black text. Always use high-contrast dark neutrals to reduce eye strain.
*   **Don't** use "Card Dividers." If you need to separate content within a card, use a height gap or a subtle background tint change.
*   **Don't** use sharp corners. All elements must maintain at least a moderate (`2`) radius to feel approachable and "human-centric."