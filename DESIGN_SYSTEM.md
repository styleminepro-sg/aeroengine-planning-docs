# Aeroengine Explorer

> **Document status:** Planning draft. Listed features, measurements, and targets are proposals unless confirmed in the working application. This is an independent educational project and is not affiliated with Boeing or another aerospace company.

## Design System & UI/UX Specifications

**Version:** 1.0  
**Date:** August 2026  

---

## 1. DESIGN PHILOSOPHY

### 1.1 Core Principles
- **Minimalism**: Only essential controls visible; everything else hidden or collapsed
- **Clarity**: Technical information presented without visual noise
- **Hierarchy**: Engine visualization dominates; UI supports without distraction
- **Refinement**: Premium aesthetic comparable to Apple, Figma, or professional CAD software
- **Responsiveness**: Smooth, instant feedback to user interactions
- **Accessibility**: Touch-friendly, keyboard navigation, screen reader support

### 1.2 Visual Language
The design combines two distinct aesthetics:

**Engine Rendering**
- Boeing/Rolls-Royce engineering blueprint aesthetic
- Technical line drawings with internal cutaway views
- Metallic and ceramic materials with accurate light simulation
- Neutral color palette with strategic accent colors
- Professional CAD software appearance

**User Interface**
- Apple Liquid Glass design system
- Nothing OS minimalism
- Frosted glass panels with subtle transparency
- Soft shadows and layered depth
- Generous whitespace
- Apple Human Interface Guidelines typography

---

## 2. COLOR SYSTEM

### 2.1 Palette

**Primary Colors**
```
White Workspace
├─ Background: #FFFFFF (100% white for maximum contrast)
├─ Secondary: #F8F9FA (subtle card backgrounds)
├─ Tertiary: #EAEEF5 (panel borders, dividers)
└─ Quaternary: #D0D5DD (disabled states)

Neutral Text
├─ Primary text: #1A1A1A (near black)
├─ Secondary text: #666666 (medium gray)
├─ Tertiary text: #999999 (light gray)
└─ Disabled text: #CCCCCC (very light gray)

Engineering Accents
├─ Blueprint blue: #2E5C8A (technical elements)
├─ Engine orange: #E67E22 (highlights, active states)
├─ Temperature red: #E74C3C (heat visualization)
└─ Success green: #27AE60 (operational status)

Glassmorphism
├─ Glass background: rgba(255, 255, 255, 0.8)
├─ Glass border: rgba(0, 0, 0, 0.1)
├─ Glass backdrop blur: 12px
└─ Glass shadow: rgba(0, 0, 0, 0.08)
```

### 2.2 Semantic Colors
```
Status Indicators
├─ Idle: Gray (#999999)
├─ Starting: Yellow (#F39C12)
├─ Running: Green (#27AE60)
├─ Warning: Orange (#E67E22)
├─ Error: Red (#E74C3C)
└─ Shutdown: Blue (#3498DB)

Engine Components
├─ Fan: #4A90E2 (air intake)
├─ Compressor: #2980B9 (work input)
├─ Combustor: #E74C3C (heat source)
├─ Turbine: #8E44AD (power extraction)
├─ Exhaust: #E67E22 (heat output)
└─ Shaft: #34495E (structure)

Temperature Scale (Heat Map)
├─ Cold: #0066FF (blue)
├─ Warm: #FFFF00 (yellow)
├─ Hot: #FF6600 (orange)
└─ Very Hot: #FF0000 (red)
```

### 2.3 Color Application Rules
- Use white background exclusively for 3D viewport
- Apply glass colors to UI panels only
- Reserve accent colors for interactive elements
- Use semantic colors for status and component types
- Maintain high contrast ratios (7:1 minimum for text)
- Test with accessibility tools (WCAG AAA)

---

## 3. TYPOGRAPHY SYSTEM

### 3.1 Font Families

**Primary Font Stack**
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 
             'Helvetica Neue', Helvetica, Arial, sans-serif;
```

**Secondary Font Stack** (Technical data)
```css
font-family: 'SF Mono', Monaco, 'Cascadia Code', 'Roboto Mono', 
             Consolas, 'Courier New', monospace;
```

### 3.2 Type Scale

```
Level        | Size | Weight | Line Height | Letter Spacing | Usage
─────────────┼──────┼────────┼─────────────┼────────────────┼─────────────────
Display      | 48px | 700    | 1.2         | -0.02em        | Main title
Headline 1   | 32px | 700    | 1.3         | -0.01em        | Section headers
Headline 2   | 28px | 600    | 1.4         | 0em            | Subsection
Title        | 22px | 600    | 1.4         | 0em            | Panel headers
Subtitle     | 18px | 500    | 1.5         | 0em            | Card titles
Body Large   | 16px | 400    | 1.6         | 0em            | Primary text
Body         | 14px | 400    | 1.6         | 0em            | Standard text
Body Small   | 13px | 400    | 1.5         | 0em            | Secondary text
Caption      | 12px | 400    | 1.5         | 0.5px          | Labels, hints
Code         | 13px | 400    | 1.6         | 0em            | Technical data
```

### 3.3 Typography Rules
- Use consistent font weights: 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- Minimum font size 12px for readability
- Line height minimum 1.2x font size
- Maintain sufficient letter spacing for technical content
- Use monospace for parameter values and technical data
- Apply kerning for optimal readability

---

## 4. SPACING & LAYOUT SYSTEM

### 4.1 Spacing Scale
```
xs:  4px    (micro-adjustments)
sm:  8px    (tight spacing)
md: 12px    (standard spacing)
lg: 16px    (comfortable spacing)
xl: 24px    (generous spacing)
2xl: 32px   (large gaps)
3xl: 48px   (section spacing)
4xl: 64px   (major spacing)
```

### 4.2 Grid System
```
Base Grid: 4px

Layout Breakpoints:
├─ Mobile:    320px - 599px  (single column)
├─ Tablet:    600px - 1023px (2 columns)
└─ Desktop:   1024px+        (3+ columns)

Container Widths:
├─ Mobile:    100% (full width, 8px padding)
├─ Tablet:    90%  (max 600px)
└─ Desktop:   1200px (centered)
```

### 4.3 Component Spacing

**Panel Spacing**
```
Outer padding:  16px (lg)
Inner padding:  12px (md)
Gap between:    8px (sm)
```

**Card Spacing**
```
Padding:        12px-16px
Gap between:    8px
Border radius:  8px
```

**Interactive Elements**
```
Button padding:      8px 16px
Touch target min:    44px × 44px
Spacing between:     8px
```

---

## 5. COMPONENT SYSTEM

### 5.1 Button Component

**States**
```
Primary Button (CTA)
├─ Default: white, engine-orange border, orange text
├─ Hover: light orange background (rgba)
├─ Active: darker orange, shadow
├─ Disabled: gray, no interaction

Secondary Button
├─ Default: transparent, gray border
├─ Hover: light gray background
├─ Active: darker border
├─ Disabled: gray text, no interaction

Glass Button
├─ Default: glassmorphism panel
├─ Hover: increased opacity, light background
├─ Active: full opacity, shadow
└─ Disabled: reduced opacity
```

**Specifications**
```
Padding:        8px 16px (standard)
Height:         40px (touch-friendly)
Border radius:  8px
Font size:      14px (body)
Font weight:    500 (medium)
Transition:     200ms ease-out
```

### 5.2 Input Fields

**Text Input**
```
Border:         1px solid #EAEEF5
Background:     #F8F9FA
Border radius:  6px
Padding:        8px 12px
Height:         36px
Focus:          border color changes to engine-orange
```

**Number Input** (sliders)
```
Track:          2px solid #EAEEF5
Thumb:          12px circle, engine-orange
Range:          0-100 with visual feedback
Height:         24px total
Interaction:    Smooth drag, momentum on mobile
```

**Dropdown**
```
Background:     white with border
Border:         1px solid #EAEEF5
Border radius:  6px
Item height:    36px
Max height:     200px (scrollable)
Focus:          border color changes
```

### 5.3 Panel Components

**Glass Panel** (Glassmorphism)
```
Background:     rgba(255, 255, 255, 0.8)
Border:         1px solid rgba(0, 0, 0, 0.1)
Border radius:  12px
Padding:        16px
Box shadow:     0 8px 32px rgba(0, 0, 0, 0.08)
Backdrop blur:  12px
```

**Card Component**
```
Background:     #F8F9FA or white
Border:         1px solid #EAEEF5
Border radius:  8px
Padding:        12px-16px
Box shadow:     0 2px 8px rgba(0, 0, 0, 0.04)
```

**Navigation Bar**
```
Height:         56px
Background:     rgba(255, 255, 255, 0.9)
Border bottom:  1px solid rgba(0, 0, 0, 0.05)
Padding:        12px 16px
Backdrop blur:  12px
Position:       sticky or fixed
```

### 5.4 Gauge & Indicator Components

**Circular Gauge**
```
Diameter:       80px (standard)
Track width:    8px
Background:     #F8F9FA
Value:          engine-orange arc
Label:          Below gauge (12px caption)
Unit:           Right of value (12px caption)
```

**Progress Bar**
```
Height:         4px or 8px
Background:     #EAEEF5
Fill:           engine-orange (animated)
Border radius:  2px
```

**Status Light**
```
Diameter:       12px
Colors:         Semantic (green, red, orange, blue, gray)
Glow:           Active state shadow
Animation:      Pulse for attention
```

### 5.5 Telemetry Display

**Numeric Display**
```
Value:          Large font (20-28px), monospace
Unit:           Smaller font (12px), monospace
Precision:      1-2 decimal places
Background:     Optional glass panel
Animation:      Smooth number transitions
```

**Graph Display**
```
Type:           Line chart (historical data)
Width:          100% of container
Height:         120px minimum
Time window:    Last 60 seconds
Update freq:    Per frame (60Hz)
Colors:         Single color (engine-orange)
```

---

## 6. ANIMATION & MOTION

### 6.1 Animation Principles
- Use GSAP for all animations
- Spring-based motion for organic feel
- 200-400ms duration for UI transitions
- 60fps target for smooth motion
- Ease functions: `power2.inOut` for standard, `back.out` for bouncy

### 6.2 Transition Guidelines

**Micro-interactions**
```
Button hover:    200ms ease-out
Focus state:     150ms ease-out
Tooltip show:    100ms ease-out
Menu open:       250ms ease-out
Panel collapse:  300ms ease-in-out
```

**Navigation**
```
Screen transition:  400ms ease-out
Camera flight:      800-1200ms ease-inOut
Modal enter:        300ms ease-out
Modal exit:         200ms ease-in
```

**3D Animation**
```
Component rotation: Continuous or smooth transition
Particle emission:  Smooth fade in/out
Glow/bloom:        Smooth intensity changes
Material transition: 400-600ms blending
```

### 6.3 GSAP Configuration

**Spring Animation**
```javascript
gsap.to(element, {
  duration: 0.8,
  ease: "back.out(1.7)",
  opacity: 1,
  y: 0
});
```

**Timeline Sequences**
```javascript
const tl = gsap.timeline();
tl.to(element1, {...}, 0)
  .to(element2, {...}, 0.2)
  .to(element3, {...}, 0.4);
```

---

## 7. RESPONSIVE DESIGN

### 7.1 Mobile Layout (<600px)

**Structure**
```
┌─────────────────┐
│ Top Nav (44px)  │ ← Fixed
├─────────────────┤
│                 │
│ Canvas (full)   │ ← Main content
│                 │
├─────────────────┤
│ Bottom Drawer   │ ← Collapsible
│ (Telemetry)     │
└─────────────────┘
```

**Design Rules**
- Single column layout
- Full-width canvas
- Bottom sheet navigation
- Touch targets: 44px minimum
- Hide secondary information
- Floating action button for primary controls
- Landscape: adjusted proportions

### 7.2 Tablet Layout (600px-1023px)

**Structure**
```
┌──────────────────────────────┐
│ Top Navigation               │
├─────────────┬────────────────┤
│ Left Panel  │ Canvas (main)  │
│ (collapse)  │                │
├─────────────┴────────────────┤
│ Bottom Telemetry (drawer)    │
└──────────────────────────────┘
```

**Design Rules**
- Collapsible left sidebar
- Full canvas in center
- Bottom drawer for telemetry
- Touch and stylus support
- Both orientations supported

### 7.3 Desktop Layout (>1024px)

**Structure**
```
┌──────────────────────────────────────┐
│ Top Navigation                       │
├──────────┬──────────────┬────────────┤
│ Left     │ Canvas       │ Right      │
│ Sidebar  │ (centered)   │ Properties │
│          │              │            │
├──────────┴──────────────┴────────────┤
│ Bottom Telemetry Dashboard           │
└──────────────────────────────────────┘
```

**Design Rules**
- All panels visible
- Persistent navigation
- Keyboard shortcuts active
- Mouse cursor optimization
- Full resolution canvas

### 7.4 Responsive Typography
```
Display:  48px (mobile) → 48px (desktop)
Headline: 24px (mobile) → 32px (desktop)
Title:    18px (mobile) → 22px (desktop)
Body:     14px (mobile) → 16px (desktop)
Caption:  12px (mobile) → 12px (desktop)
```

---

## 8. INTERACTION PATTERNS

### 8.1 Selection Pattern

**Visual Feedback**
```
Default:     No highlight, gray outline
Hover:       Subtle highlight (5% tint)
Selected:    Full highlight + outline (engine-orange)
Disabled:    Gray with strikethrough or opacity 50%
```

**Interaction Flow**
```
User hovers → Highlight activates
User clicks → Selection locks + properties update
User clicks elsewhere → Selection clears
```

### 8.2 Context Menu Pattern

**Trigger**
- Right-click on component
- Long-press on mobile
- Context button in properties panel

**Menu**
```
├─ Isolate component
├─ Highlight related parts
├─ Show specifications
├─ Export data
└─ Close
```

### 8.3 Modal Pattern

**Appearance**
```
Overlay:    rgba(0, 0, 0, 0.4)
Modal:      Glass panel, centered, 400-600px wide
Content:    Padding 24px
Buttons:    Bottom right alignment
```

**Interaction**
```
Open:       Fade in, scale from center
Close:      Fade out, scale to center
Escape key: Close modal
Click outside: Close modal (optional)
```

### 8.4 Notification Pattern

**Toast Message**
```
Position:    Bottom right, 16px margin
Background:  Glass panel with color accent
Duration:    3s auto-dismiss
Action:      Optional dismiss button
```

**In-Context Message**
```
Position:    Inline, near affected control
Background:  Light background (5% tint)
Icon:        Status indicator (error, warning, info)
Duration:    Persistent or auto-dismiss
```

---

## 9. ACCESSIBILITY GUIDELINES

### 9.1 Visual Accessibility
- Minimum contrast ratio: 7:1 (WCAG AAA)
- Focus indicators: visible 2px outline (engine-orange)
- No color alone to convey information
- Font sizes: minimum 12px for body text
- Text scaling: support up to 200% zoom

### 9.2 Keyboard Navigation
- Tab order: logical and intuitive
- Spacebar: activate buttons
- Enter: submit forms
- Escape: close modals/panels
- Arrow keys: navigate menus
- Ctrl/Cmd + S: save/export

### 9.3 Touch Accessibility
- Touch targets: 44px minimum
- Spacing between targets: 8px minimum
- Haptic feedback: brief vibration on action
- Long-press alternative: always provide secondary method

### 9.4 Screen Reader Support
- Semantic HTML structure
- ARIA labels for custom controls
- Alt text for images
- Form labels associated with inputs
- Status announcements for real-time updates

### 9.5 Reduced Motion
- Respect `prefers-reduced-motion` media query
- Disable animations when enabled
- Keep essential transitions only
- No auto-playing animations

---

## 10. DARK MODE CONSIDERATIONS

*Note: Primary design uses light theme. Dark mode deferred to Phase 2.*

**If Dark Mode Implemented:**
```
Background:     #1A1A1A (near black)
Card:           #2D2D2D (dark gray)
Text:           #F0F0F0 (light gray)
Border:         rgba(255, 255, 255, 0.1)
Accent:         Engine orange (brighter)
Glass:          rgba(45, 45, 45, 0.8)
```

---

## 11. CONSISTENCY STANDARDS

### 11.1 Button Consistency
- Same visual weight across similar contexts
- Consistent padding and sizing
- Consistent focus states
- Consistent disabled appearance

### 11.2 Panel Consistency
- Same border radius (8px primary, 12px glass)
- Same shadow elevation
- Same padding standards
- Same header styling

### 11.3 Label Consistency
- Same font weight (500 medium)
- Same font size (14px primary)
- Same color (#1A1A1A)
- Same text transformation (none, unless title case)

### 11.4 Animation Consistency
- Easing functions consistent
- Duration ranges standardized
- Timing delays logical
- Transitions predictable

---

## 12. DESIGN TOKENS

### 12.1 Token Definition

```javascript
// Colors
--color-bg-primary: #FFFFFF
--color-bg-secondary: #F8F9FA
--color-bg-tertiary: #EAEEF5
--color-text-primary: #1A1A1A
--color-text-secondary: #666666
--color-accent: #E67E22
--color-status-success: #27AE60

// Spacing
--spacing-xs: 4px
--spacing-sm: 8px
--spacing-md: 12px
--spacing-lg: 16px
--spacing-xl: 24px

// Typography
--font-primary: -apple-system, BlinkMacSystemFont, ...
--font-size-body: 14px
--font-size-caption: 12px
--font-weight-normal: 400
--font-weight-medium: 500

// Border Radius
--radius-sm: 6px
--radius-md: 8px
--radius-lg: 12px
--radius-full: 9999px

// Shadows
--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.04)
--shadow-md: 0 8px 32px rgba(0, 0, 0, 0.08)
--shadow-lg: 0 20px 64px rgba(0, 0, 0, 0.12)

// Animation
--duration-quick: 150ms
--duration-standard: 250ms
--duration-long: 400ms
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)
```

### 12.2 Token Usage
- Use tokens consistently throughout CSS
- Update tokens centrally for global changes
- Document token rationale in comments
- Test token values against accessibility

---

## 13. DESIGN VALIDATION

### 13.1 Design Review Checklist
- [ ] Follows Apple HIG principles
- [ ] Consistent color usage (no arbitrary colors)
- [ ] Proper spacing and alignment
- [ ] Touch targets ≥44px
- [ ] Contrast ratio ≥7:1 for text
- [ ] Fonts from approved stack
- [ ] Animation smooth and performant
- [ ] Responsive on all breakpoints
- [ ] Keyboard accessible (Tab navigation)
- [ ] Focus states visible

### 13.2 Accessibility Validation
- [ ] WCAG AAA compliance checked
- [ ] Screen reader tested
- [ ] Keyboard navigation verified
- [ ] Color contrast measured
- [ ] Reduced motion supported

---

## 14. COMPONENT LIBRARY REFERENCE

### 14.1 Reusable Components
- Button (Primary, Secondary, Ghost)
- Input (Text, Number, Dropdown)
- Panel (Glass, Card, Modal)
- Gauge (Circular, Linear)
- Status (Light, Badge, Label)
- Tooltip
- Menu (Dropdown, Context)
- Drawer (Bottom sheet, Side panel)

### 14.2 Implementation Guide
Each component includes:
- HTML structure
- CSS styling
- ARIA attributes
- JavaScript behavior
- Responsive variants
- State management
- Usage examples

---

**End of Design System Document**

*Maintained by Design team. Updated for each major design iteration.*

---

More projects are in development. Updates will be shared in the repository READMEs as new work is ready.
