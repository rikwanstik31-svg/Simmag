---
name: Academic Precision
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf2'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fb'
  on-surface: '#111c2d'
  on-surface-variant: '#434655'
  inverse-surface: '#263143'
  inverse-on-surface: '#ecf1ff'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f9f9ff'
  on-background: '#111c2d'
  surface-variant: '#d8e3fb'
  bg-subtle: '#F8FAFC'
  status-success: '#10B981'
  status-warning: '#F59E0B'
  status-danger: '#EF4444'
  status-info: '#3B82F6'
  border-subtle: '#E2E8F0'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 60px
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  code-sm:
    fontFamily: monospace
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  sidebar-width: 260px
  container-max: 1440px
  gutter: 1.5rem
  margin-mobile: 1rem
  stack-gap: 1rem
---

## Brand & Style
The design system is engineered for **SIMMAG STIK Indonesia Jaya**, prioritizing an institutional, high-integrity aesthetic that balances academic rigor with modern efficiency. The brand personality is professional, authoritative, and data-driven, designed to instill trust among seven distinct user roles, from students to administrators.

The visual style is **Corporate / Modern**, characterized by:
- **Clarity over Decoration:** Every pixel serves a functional purpose, with a focus on data density and legibility.
- **High-Contrast Precision:** A clear distinction between backgrounds, interactive elements, and information tiers.
- **Institutional Reliability:** A structured layout that feels stable and dependable, mirroring the formal nature of academic management and geofenced attendance.
- **Workflow-Centricity:** Component patterns are optimized for "Happy Path" navigation, ensuring complex administrative tasks feel systematic rather than overwhelming.

## Colors
The palette leverages a high-contrast foundation to ensure hierarchical clarity. 

- **Primary Blue (#2563EB):** Used for primary actions, active navigation states, and key brand touchpoints.
- **Dark Navy (#0F172A):** Provides strong structural grounding, used primarily for the sidebar and high-level headers.
- **Neutral/Text (#1E293B):** Optimized for long-form reading and data table legibility.
- **Background (#F8FAFC):** A crisp, cool-toned neutral that minimizes eye strain during prolonged administrative sessions.

**Semantic Usage:**
- **Success:** Applied to "Approved" logbooks and "In Area" attendance status.
- **Warning:** Reserved for "Draft" or "Pending Revision" states.
- **Danger:** Critical indicators such as "Rejected" or "Out of Area" geofence alerts.

## Typography
The system utilizes **Inter** exclusively to ensure a neutral, highly legible experience across both desktop dashboards and mobile geofencing interfaces. 

- **Scale:** A mathematical scale ensures that even data-heavy tables remain readable. 
- **System Identifiers:** Use `code-sm` for technical identifiers such as NIM, NIDN, and Transaction IDs to differentiate them from standard body text.
- **Responsive Adjustments:** On mobile devices, `headline-xl` should scale down to `headline-md` to prevent layout overflow.
- **Hierarchy:** High-weight headers (600-700) are used to clearly define page sections and card titles.

## Layout & Spacing
The design system employs a **Sidebar-driven Fixed Layout** for dashboard contexts and a **Fluid Fluid Grid** for public landing pages.

- **Dashboard Layout:** A fixed 260px left-hand sidebar contains the primary navigation. The content area is a flexible container with a max-width of 1440px to ensure line lengths remain readable on ultra-wide monitors.
- **Grid System:** A 12-column grid is used for desktop views. Statistics cards typically span 3 columns (4 per row), while data tables and complex forms span the full 12 columns.
- **Spacing Rhythm:** Based on a 4px (0.25rem) base unit. Standard card padding is set to `1.5rem` (24px) to provide sufficient whitespace for complex data sets.
- **Mobile Reflow:** On mobile, the sidebar collapses into a hamburger menu. The 12-column layout collapses to a single column, and horizontal padding is reduced to `1rem`.

## Elevation & Depth
To maintain an academic and professional tone, depth is used sparingly to denote functional hierarchy rather than decorative flair.

- **Tonal Layers:** The primary background is `bg-subtle` (#F8FAFC). Cards and main content containers use a white background (#FFFFFF) to create a "lifted" effect without heavy shadows.
- **Low-Contrast Outlines:** All cards and input fields use a `border-subtle` (#E2E8F0) outline. This "ghost border" approach ensures clean separation in data-dense environments.
- **Ambient Shadows:** Only used for interactive overlays like Modals (Verification/Upload) and Dropdown menus. Shadows should be soft, neutral-tinted, and diffused (e.g., `0 10px 15px -3px rgba(15, 23, 42, 0.1)`).
- **Interactive Depth:** Buttons utilize a slight inner shadow on click (inset) to provide tactile feedback during form submissions.

## Shapes
The shape language is **Soft (0.25rem)**, reflecting a modern but disciplined academic structure.

- **Standard Elements:** Input fields, buttons, and small cards use `0.25rem` (4px) corner radii.
- **Containers:** Large dashboard widgets and main content panels use `rounded-lg` (8px) to soften the layout and distinguish primary containers from smaller UI elements.
- **Status Badges:** Use a "Capsule" or pill shape (full rounding) for status indicators (e.g., "Approved", "Revision") to immediately distinguish them from interactive buttons.
- **Data Visuals:** Charts and geofencing map markers should maintain crisp edges or minimal rounding to preserve technical accuracy.

## Components
Consistent component styling ensures a unified experience across the 7 user roles.

- **Sidebar Navigation:** Use Dark Navy background with light gray text. Active states should feature the Primary Blue as a left-border accent and high-contrast white text.
- **Data Tables:** Use a clean, border-bottom style for rows. Header rows should have a subtle gray background (`#F1F5F9`) with `label-md` typography. Include "Filter" and "Export" actions in the top-right header area.
- **Statistical Cards:** Features a large numerical value in `headline-lg` and a supporting label. Use small trend icons (Heroicons) to indicate growth or status.
- **Buttons:**
    - *Primary:* Solid Blue (#2563EB) with white text.
    - *Secondary:* Outline Dark Navy with 1px border.
    - *Ghost:* No border, used for "Cancel" or "Back" actions.
- **Forms:** Labels are positioned above inputs in `body-sm` (600 weight). Input fields use a 1px `border-subtle` and transition to a 2px Primary Blue border on focus.
- **Status Pills:** High-contrast background with dark text for accessibility (e.g., Success: Light Green background with Dark Green text).
- **Geofencing Interface:** Maps should use a grayscale base (via Leaflet) to make Primary Blue markers and semantic-colored "Area" polygons stand out.