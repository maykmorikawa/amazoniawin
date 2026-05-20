---
name: Silvan Scholar
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#414844'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#717973'
  outline-variant: '#c1c8c2'
  surface-tint: '#3f6653'
  primary: '#012d1d'
  on-primary: '#ffffff'
  primary-container: '#1b4332'
  on-primary-container: '#86af99'
  inverse-primary: '#a5d0b9'
  secondary: '#006c48'
  on-secondary: '#ffffff'
  secondary-container: '#92f7c3'
  on-secondary-container: '#00734d'
  tertiary: '#322319'
  on-tertiary: '#ffffff'
  tertiary-container: '#4a382d'
  on-tertiary-container: '#baa193'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c1ecd4'
  primary-fixed-dim: '#a5d0b9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#274e3d'
  secondary-fixed: '#92f7c3'
  secondary-fixed-dim: '#75daa8'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005235'
  tertiary-fixed: '#f9ddce'
  tertiary-fixed-dim: '#dcc1b2'
  on-tertiary-fixed: '#27180f'
  on-tertiary-fixed-variant: '#554338'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Lexend
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Lexend
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Lexend
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Literata
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: Literata
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  caption:
    fontFamily: Literata
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is rooted in the intersection of scientific rigor and environmental stewardship. It is designed to serve as a digital herbarium—an educational platform that balances the urgency of rainforest preservation with the hope of sustainable cultivation.

The visual style is **Modern-Organic**. It utilizes a clean, systematic layout inspired by contemporary scientific journals but softens the edges with tactile textures and botanical influences. The goal is to evoke a "field notebook" aesthetic that feels premium, professional, and deeply connected to the Amazonian ecosystem.

**Key Principles:**
- **Academic Clarity:** Information is prioritized through clear hierarchies and generous whitespace.
- **Organic Precision:** While the grid is structured, shapes remain soft and natural.
- **Tactile Depth:** Subtle paper grains and botanical overlays prevent the UI from feeling sterile.

## Colors
The palette is derived directly from the rainforest strata. 

- **Primary (#1B4332):** Represents the deep shadows of the forest floor and dense canopy. Used for primary navigation, headings, and high-impact UI elements.
- **Secondary (#52B788):** Represents new growth and vitality. Used for calls to action, progress indicators, and highlighting key data points.
- **Tertiary (#6C584C):** An earthy brown used for structural elements, borders, and secondary text to provide a grounded, archival feel.
- **Neutral (#F8F9FA):** A soft cream background that reduces eye strain compared to pure white and mimics high-quality recycled paper.

Backgrounds should primarily use the neutral cream, while deep green is reserved for dark-mode-style "Soil" sections or footer areas to provide visual grounding.

## Typography
This design system employs a dual-typeface strategy to balance modern accessibility with traditional authority.

**Lexend** is used for all functional and display elements. Its hyper-legible, geometric structure ensures that scientific data and headings are digestible at any size.

**Literata** is used for all long-form narrative content. As a typeface designed for extended reading, its warm, bookish characteristics evoke the feeling of a naturalist’s diary or a botanical encyclopedia. 

Line heights are intentionally generous (1.6x - 1.7x for body) to ensure a comfortable reading experience for educational material.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy to maintain the structured look of a scientific poster. On desktop, content is contained within a 12-column grid with a maximum width of 1280px.

- **Margins:** Large outer margins (80px on desktop) create a "frame" effect, emphasizing the content as a curated exhibition.
- **Vertical Rhythm:** A strict 8px baseline grid ensures alignment between text blocks and illustrations.
- **Adaptation:** On mobile devices, the 12-column grid collapses to a single column with 24px side margins. Large display headings should scale down to 36px to maintain readability.
- **Negative Space:** Whitespace should be treated as a functional element—use it to separate different "specimens" or chapters of data.

## Elevation & Depth
This design system avoids heavy shadows in favor of **Tonal Layering** and **Subtle Textures** to maintain its "natural" aesthetic.

- **Surface Tiers:** Use subtle shifts in color (e.g., a slightly darker cream or a very pale leaf green) to distinguish between the background and container elements.
- **Organic Shadows:** Where depth is required (such as on primary action buttons or floating cards), use a very soft, diffused shadow tinted with the primary forest green rather than pure black (`rgba(27, 67, 50, 0.08)`).
- **Tactile Grain:** A low-opacity noise or paper-grain texture should be applied to the primary background to give the digital surface a physical, parchment-like quality.
- **Botanical Overlays:** High-quality botanical illustrations should appear to "grow" from the edges of the screen, occasionally overlapping text containers to break the rigidity of the grid.

## Shapes
The shape language is primarily **Rounded**, reflecting the soft contours of leaves and riverbeds. 

- **Primary UI Elements:** Buttons, input fields, and cards use a 0.5rem (8px) corner radius.
- **Specimen Cards:** Images of flora and fauna should use a larger 1.5rem (24px) radius or, where possible, organic "blob" masks to emphasize the natural theme.
- **Dividers:** Instead of harsh horizontal lines, use subtle organic flourishes or "torn paper" edge effects to separate major sections.

## Components
- **Buttons:** Primary buttons are solid Forest Green with White Lexend text. Secondary buttons use an Earth Brown outline. Hover states should involve a subtle shift to Vibrant Leaf Green.
- **Data Cards:** Cream-colored containers with a 1px Earth Brown border. Header areas within cards should use a light green tint to categorize information.
- **Input Fields:** Grounded with a solid Earth Brown bottom border and a soft cream fill. Focus states should highlight the entire border in Forest Green.
- **Progress Bars (Growth Indicators):** Used for educational milestones. These should use a "vine" metaphor, with the progress bar filling in Vibrant Leaf Green and a small leaf icon at the leading edge.
- **Botanical Chips:** Used for tagging plant species or conservation status. These should be pill-shaped with light green backgrounds and Forest Green text.
- **Sidebars:** Fixed "Field Notes" panels that provide definitions or citations, styled with a distinct paper texture background.