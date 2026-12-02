---
name: Obsidian Lumina
colors:
  surface: '#0f131c'
  surface-dim: '#0f131c'
  surface-bright: '#353943'
  surface-container-lowest: '#0a0e17'
  surface-container-low: '#181b25'
  surface-container: '#1c1f29'
  surface-container-high: '#262a34'
  surface-container-highest: '#31353f'
  on-surface: '#dfe2ef'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#dfe2ef'
  inverse-on-surface: '#2c303a'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#d3fbff'
  on-secondary: '#00363a'
  secondary-container: '#00eefc'
  on-secondary-container: '#00686f'
  tertiary: '#ffb95f'
  on-tertiary: '#472a00'
  tertiary-container: '#ca8100'
  on-tertiary-container: '#3e2400'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#7df4ff'
  secondary-fixed-dim: '#00dbe9'
  on-secondary-fixed: '#002022'
  on-secondary-fixed-variant: '#004f54'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#0f131c'
  on-background: '#dfe2ef'
  surface-variant: '#31353f'
  surface-card: '#111728'
  text-contrast: '#F1F5F9'
typography:
  display-hero:
    fontFamily: Sora
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.03em
  display-hero-mobile:
    fontFamily: Sora
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Sora
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Sora
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.04em
  label-md:
    fontFamily: Sora
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.06em
  label-sm:
    fontFamily: Sora
    fontSize: 10px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 3rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
The design system establishes a visionary, high-precision aesthetic tailored for advanced creative technologists, next-generation engineers, and avant-garde digital creators. It fuses technical rigor with high-voltage expressive energy, evoking feelings of innovation, hyper-competence, and refined luxury.

Drawing inspiration from dark futuristic interfaces and neon-infused editorial layouts, the style merges deep ambient obsidian layers with sharp chromatic accents. Translucent glassmorphic surfaces, subtle luminous borders, and structured geometric typography create an immersive experience that feels bespoke, architectural, and cinematic.

## Colors
The palette balances an ultra-deep midnight foundation with intense, hyper-saturated spectral highlights:

- **Primary (`#8B5CF6`)**: Vivid electric violet, representing visionary intelligence, depth, and creative authority. Used for primary interactive triggers, focal glows, and energetic boundary accents.
- **Secondary (`#00F0FF`)**: High-luminance neon cyan, used for precise metrics, active indicators, live statuses, and technical data points.
- **Tertiary (`#F59E0B`)**: Radiant electric amber, reserved strictly for warnings, critical calls to attention, achievements, and milestone badges.
- **Neutral (`#090D16`)**: Pure midnight obsidian forming the base infinite canvas.
- **Named Colors**:
  - `surface-card` (`#111728`): Deep indigo-slate container background that lifts content off the abyss while maintaining high visual contrast.
  - `text-contrast` (`#F1F5F9`): Crisp silver-white for primary legible text, resisting eye strain across dark layouts.

Surfaces rely on semi-transparent tinting of the primary and secondary colors over deep slate containers to generate volumetric luminescence.

## Typography
The typographic hierarchy leverages **Sora** for structural commanding display roles and uppercase metadata, delivering geometric sharpness and futuristic poise. **Manrope** anchors prolonged reading environments, providing humanist clarity and frictionless optical flow.

- **Headlines & Titles**: Set in Sora with tighter negative tracking (`-0.01em` to `-0.03em`) to increase visual cohesion at scale.
- **Labels & Overlines**: Set in Sora uppercase with deliberate positive tracking (`+0.04em` to `+0.08em`) to mirror technical dashboard readouts and telemetry data.
- **Body Copy**: Set in Manrope with balanced line heights (1.5x) to maintain effortless legibility against dark slate surfaces.

## Layout & Spacing
The layout follows a modular 12-column grid anchored by a maximum desktop container width of 1440px.

- **Desktop (1024px+)**: 12 columns with `1.5rem` gutters and `3rem` canvas margins. Asymmetrical card spans (e.g., 8/4, 7/5) are encouraged to preserve visual tension.
- **Tablet (768px - 1023px)**: 8 columns with `1.25rem` gutters and `2rem` margins. Complex component clusters stack into dual-column grids.
- **Mobile (<768px)**: 4 columns with `1rem` gutters and `1.25rem` margins. All elevated panels expand to full column width with vertical spacing governed by `space-md` and `space-lg`.

Spacing tokens enforce consistent vertical rhythms across component margins, paddings, and flex stacks.

## Elevation & Depth
Depth is created through chromatic backlighting, surface layering, and translucent glassmorphic boundaries rather than traditional drop shadows:

- **Base Layer (Canvas)**: Solid `#090D16`.
- **Level 1 (Card / Container)**: `#111728` with 80% opacity and a `12px` backdrop blur (`backdrop-filter: blur(12px)`). Outlined by a crisp border: `1px solid rgba(241, 245, 249, 0.08)`.
- **Level 2 (Floating Popovers / Modals)**: Indigo slate at 90% opacity, bordered with `1px solid rgba(139, 92, 246, 0.3)`. Layered above an ambient glow: `box-shadow: 0 0 32px -8px rgba(139, 92, 246, 0.25)`.
- **Interactive State Elevation**: Hovering cards activates a neon edge shift (`1px solid rgba(0, 240, 255, 0.4)`) paired with a localized aura (`box-shadow: 0 0 24px -4px rgba(0, 240, 255, 0.2)`).

## Shapes
The shape language adheres to roundedness level `2`:
- Standard components (buttons, input fields, badges) employ `0.5rem` (8px) corner radii.
- Medium containers and dialogs scale to `rounded-lg` (`1rem` / 16px).
- Grand showcase display panels and major modal sheets use `rounded-xl` (`1.5rem` / 24px).

Pill forms are reserved solely for status chips, micro tags, and round icon containers to maintain a balanced contrast between sleek technological structures and organic ergonomics.

## Components

### Buttons
- **Primary**: Solid `#8B5CF6` fill with `#090D16` text (bold Sora). Subtle radial edge glow: `box-shadow: 0 0 16px rgba(139, 92, 246, 0.4)`. Transitions on hover to intensified illumination.
- **Secondary (Neon Accent)**: Transparent background with a `1px` border in `#00F0FF` and `#00F0FF` text. Hovering fills the background with `rgba(0, 240, 255, 0.12)`.
- **Ghost**: Transparent with `#F1F5F9` text; transforms to `rgba(241, 245, 249, 0.06)` background on hover with a `0.5rem` border radius.

### Input Fields
- Enclosed in `#111728` with `1px solid rgba(241, 245, 249, 0.12)`.
- Text colored `#F1F5F9` with placeholder rendered in `rgba(241, 245, 249, 0.4)`.
- Focus state activates an outline in `#00F0FF` paired with an inner and outer glow: `box-shadow: 0 0 12px rgba(0, 240, 255, 0.25)`.

### Cards & Panels
- Rendered in dark indigo slate (`#111728`) at 85% opacity with `1rem` corner rounding and `1px` translucent border (`rgba(241, 245, 249, 0.08)`).
- Hoverable cards transition their border to `rgba(139, 92, 246, 0.5)` with a deep ambient purple backlight.

### Chips & Badges
- Pill-shaped (`rounded-full`) tags using low-opacity fills:
  - **Standard**: `rgba(241, 245, 249, 0.06)` with `#F1F5F9` text.
  - **Live / Active**: `rgba(0, 240, 255, 0.12)` fill with `#00F0FF` text and a pulsing neon cyan beacon dot.
  - **Highlight**: `rgba(245, 158, 11, 0.12)` fill with `#F59E0B` text.

### Checkboxes & Radio Buttons
- Base state: `18px` geometric boxes with `0.25rem` radius (or full circle for radios) using `#111728` fill and `1px solid rgba(241, 245, 249, 0.2)`.
- Selected state: Filled with `#8B5CF6`, displaying crisp `#090D16` iconography backed by a subtle violet halo.

### Terminal & Code Blocks
- Nested containers featuring a pure `#090D16` background with a top accent rule tinted in gradient violet-to-cyan. Font dynamically switches to monospaced text with `#00F0FF` syntax highlights.