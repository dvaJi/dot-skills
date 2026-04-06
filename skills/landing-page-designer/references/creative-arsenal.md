# Creative Arsenal

High-end UI patterns, animation techniques, and interaction inspiration for landing pages. Pull from this library to ensure output is visually striking and memorable.

## Table of Contents

1. [Hero Animations](#hero-animations)
2. [Scroll Animations](#scroll-animations)
3. [Micro-Interactions](#micro-interactions)
4. [Typography Effects](#typography-effects)
5. [Card & Container Patterns](#card--container-patterns)
6. [Navigation Patterns](#navigation-patterns)
7. [Background Effects](#background-effects)
8. [Loading & Empty States](#loading--empty-states)

---

## Hero Animations

### The Standard Hero Paradigm (and how to break it)

The default "centered text over dark gradient" hero is banned. Instead:

**Staggered Reveal:**
Elements appear sequentially — badge → headline (clip reveal) → subtext (fade up) → CTA (scale in) → visual (slide + fade). Use `staggerChildren` with 100ms delays.

**Product Float:**
The product screenshot gently bobs up and down with a spring animation. `y: [0, -8, 0]` over 4-6 seconds. Subtle shadow shift synchronized.

**Gradient Mesh Background:**
Organic, slowly morphing color blobs using CSS `@keyframes` on radial gradients. Not a static purple-blue gradient — use the accent color blended with neutrals.

**Cursor-Aware Tilt:**
The hero visual (screenshot/illustration) tilts subtly toward the mouse cursor. Use `useMotionValue` + `useTransform`. Max 5 degrees. Performance-critical: must be isolated in a client component.

---

## Scroll Animations

### Scroll-Triggered Reveals

Elements fade/slide into view as user scrolls. Use `IntersectionObserver` or Framer Motion `whileInView`.

- Fade up: `opacity: 0, y: 30` → `opacity: 1, y: 0`
- Fade in: `opacity: 0` → `opacity: 1`
- Scale up: `scale: 0.95, opacity: 0` → `scale: 1, opacity: 1`
- Slide from side: `x: -30, opacity: 0` → `x: 0, opacity: 1`

Timing: `staggerChildren: 0.1` between grouped elements. Duration 400-600ms for scroll reveals (longer than hover because context is different).

### Sticky Scroll Stack

Feature cards stick to the top and stack as user scrolls past. Creates a "deck of cards" effect. Useful for feature comparison or narrative flow.

### Horizontal Scroll Hijack

Vertical scroll translates to horizontal gallery pan. Use sparingly — only for portfolio-style or logo-heavy sections.

### Scroll Progress Indicator

A thin progress bar at the top of the page showing scroll position. Useful for long-form landing pages. Keep it subtle: `h-[2px]` with accent color.

---

## Micro-Interactions

### Button Interactions

**Magnetic Pull (if motion budget allows):**
Buttons that pull slightly toward the mouse cursor when within 100px range. Use `useMotionValue` exclusively — never React state for continuous mouse tracking.

**Directional Hover Fill:**
Button background fills from the direction the mouse entered. Track mouse entry side, then animate `background-position` or use a pseudo-element with `transform-origin`.

**Tactile Press:**
On `:active`, apply `scale-[0.98]` or `translate-y-[1px]` to simulate physical depression. Duration: 80-100ms.

**Success State:**
After click (for async actions), brief checkmark animation or subtle pulse. Not a full confetti burst (save that for major completions).

### Card Interactions

**Spotlight Border:**
Card border illuminates dynamically under cursor position. Track mouse coordinates relative to card, apply radial gradient to border.

**Parallax Tilt:**
3D-tilting card that tracks mouse coordinates. Max 8 degrees rotation. Use `transform-style: preserve-3d` and `perspective: 1000px`.

**Hover Lift:**
`translate-y-[-4px]` + shadow expansion on hover. Classic but effective. Transition: `200ms cubic-bezier(0.2, 0, 0, 1)`.

---

## Typography Effects

### Kinetic Marquee

Endless text band scrolling horizontally. Useful for trust bars or feature highlights.

```
← Scrolling: "Trusted by 10,000+ teams • SOC2 Compliant • 99.9% Uptime • "
```

Implementation: Duplicate content, animate `translateX(0)` → `translateX(-50%)` in infinite loop. `animation: scroll 30s linear infinite`.

### Text Mask Reveal

Large typography acting as a transparent window to a background image or video. `background-clip: text` with `color: transparent`.

### Gradient Stroke Animation

Outlined text with a gradient continuously running along the stroke. Eye-catching for single-word hero accents.

### Typewriter Effect

Headline that types out character by character. Use sparingly — once in the hero is enough. Include a blinking cursor.

### Staggered Word Reveal

Each word in the headline fades in sequentially. More elegant than typewriter for short headlines.

---

## Card & Container Patterns

### Glassmorphism Panel

True frosted glass with:
```css
background: rgba(255, 255, 255, 0.05);
backdrop-filter: blur(12px);
border: 1px solid rgba(255, 255, 255, 0.1);
box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);
```

Use for overlay cards, floating UI elements, or feature highlights on dark backgrounds.

### Bento Grid 2.0

Apple-inspired asymmetric tile layout:
- Background: `#f9fafb` (light) or `#0a0a0a` (dark)
- Tiles: white/near-black with 1px subtle border
- Border-radius: `rounded-[1.5rem]` to `rounded-[2rem]`
- Shadow: `shadow-[0_20px_40px_-15px_rgba(0,0,0,0.05)]`
- Internal padding: `p-6` to `p-8`
- Labels below tiles, not inside

### Holographic Foil Card

Iridescent rainbow light reflections shifting on hover. Use a gradient that follows mouse position. High novelty — use for a single standout element, not everywhere.

---

## Navigation Patterns

### Sticky Nav with Backdrop Blur

```
nav {
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  z-index: 50;
}
```

Add a `shadow-sm` when scrolled past hero (use scroll listener).

### Nav Shrink on Scroll

Nav bar starts tall (80px) with large logo, shrinks to compact (56px) on scroll. Smooth transition.

### Mobile: Slide-in Drawer

Full-height slide-in from right for mobile nav. Overlay with `bg-black/50` backdrop. Animate drawer with `translate-x-full` → `translate-x-0`.

---

## Background Effects

### Mesh Gradient

Organic, lava-lamp-like animated color blobs.

```css
background:
  radial-gradient(ellipse at 20% 50%, rgba(accent, 0.15) 0%, transparent 50%),
  radial-gradient(ellipse at 80% 20%, rgba(accent, 0.1) 0%, transparent 40%),
  radial-gradient(ellipse at 50% 80%, rgba(accent, 0.08) 0%, transparent 45%);
```

Animate position with `@keyframes` moving the percentages. Subtle, slow (20-30s cycle).

### Dot Grid Pattern

Subtle repeating dot pattern for section backgrounds. Creates texture without weight.

```css
background-image: radial-gradient(circle, rgba(0,0,0,0.07) 1px, transparent 1px);
background-size: 24px 24px;
```

### Noise Texture

Grain overlay for premium feel. Apply only to a fixed, `pointer-events-none` pseudo-element.

```css
.noise::before {
  content: '';
  position: fixed;
  inset: 0;
  opacity: 0.03;
  background: url("data:image/svg+xml,..."); /* noise SVG */
  pointer-events: none;
  z-index: 100;
}
```

CRITICAL: Never apply noise to scrolling containers. Only fixed overlay. Prevents GPU repaint nightmare on mobile.

### Topographic Lines

Subtle contour-line pattern. Works for tech/data products. Use an SVG pattern.

---

## Loading & Empty States

### Skeleton Shimmer

Placeholder boxes that shimmer with a moving light gradient. Match the real layout dimensions exactly.

```css
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton {
  background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.1) 50%, transparent 100%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
```

### Empty State Animation

An animated arrow pointing toward the primary CTA. A floating illustration. A warm message with subtle bounce. Never just "No items yet."

---

## Framer Motion / Motion Patterns

All animation assumes `framer-motion` or `motion` is installed. Verify in `package.json` first.

### Import Convention

The library was renamed from Framer Motion to Motion. Use the correct import based on what's installed:

```tsx
// If package is "framer-motion":
import { motion, AnimatePresence, useMotionValue, useTransform, useScroll, useReducedMotion, useSpring } from "framer-motion"

// If package is "motion" (newer):
import { motion, AnimatePresence, useMotionValue, useTransform, useScroll, useReducedMotion, useSpring } from "motion/react"
```

Never guess the import path. Always check `package.json`.

### Animation Decision Framework

Before writing animation code, answer these four questions:

1. **Should this animate at all?**
   - 100+ times/day (keyboard shortcuts, command palette) → No animation. Ever.
   - Tens of times/day (hover, list nav) → Remove or drastically reduce.
   - Occasional (modals, drawers, toasts) → Standard animation.
   - Rare / first-time (onboarding, celebrations) → Can add delight.

2. **What is the purpose?**
   - **Feedback:** Confirms user action was received (button scale on press, toggle state)
   - **Orientation:** Shows spatial relationship (drawer slides from edge, menu scales from trigger)
   - **Continuity:** Preserves context across state changes (page transitions, layout shifts)
   - **Delight:** Adds personality (use sparingly, and only for infrequent interactions)

   If the purpose is just "it looks cool," don't animate.

3. **What easing should it use?**
   - Entering viewport? → `cubic-bezier(0.22, 1, 0.36, 1)` (enter curve)
   - Exiting viewport? → Same curve, shorter duration
   - Moving/sliding? → `cubic-bezier(0.25, 1, 0.5, 1)` (move curve)
   - Simple hover (color/opacity)? → `200ms ease`
   - Needs physics feel? → Spring
   - Direct manipulation (drag)? → No easing, follow the pointer
   - Constant motion (marquee, spinner)? → `linear`

4. **How fast should it be?**

| Element | Duration | Easing |
|---|---|---|
| Button press feedback | 100–160ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Tooltips, small popovers | 125–200ms | `ease-out` or enter curve |
| Dropdowns, selects | 150–250ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Modals, drawers | 200–350ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Move/slide on screen | 200–300ms | `cubic-bezier(0.25, 1, 0.5, 1)` |
| Simple hover (color/opacity) | 200ms | `ease` |
| Page transitions | 250–400ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Illustrative/marketing | Up to 1000ms | Spring or custom |

**Named curves:**
- **Enter:** `cubic-bezier(0.22, 1, 0.36, 1)` — entrances and transform-based hover
- **Move:** `cubic-bezier(0.25, 1, 0.5, 1)` — slides, drawers, panels
- **Drawer (iOS-like):** `cubic-bezier(0.32, 0.72, 0, 1)`

Avoid `ease-in` for UI. Prefer custom curves.

**Rule: keep routine UI animation under 300ms.**

### Spring Physics

Springs feel more natural than duration-based animations. They don't have fixed durations — they settle based on physical parameters.

**When to use springs:**
- Drag interactions with momentum (release and let physics take over)
- Elements that should feel "alive" (Apple Dynamic Island-style)
- Gestures that can be interrupted mid-animation
- Decorative mouse-tracking interactions
- Overshoot effects (playful UI)

**Don't use springs for:** simple fades, color transitions, or UI that needs precise timing.

**Apple-style preset (recommended):**
```tsx
{ type: "spring", duration: 0.5, bounce: 0.2 }
```

**Traditional physics presets:**

| Preset | stiffness | damping | Use case |
|---|---|---|---|
| Snappy (Apple default) | 500 | 40 | General UI, no bounce |
| Bouncy | 300 | 20 | Playful elements, notifications |
| Gentle | 200 | 30 | Page transitions, large elements |
| Stiff | 700 | 50 | Small precise movements |

Keep bounce subtle (0.1–0.3) when used. Avoid bounce in most UI contexts.

**Spring interruptibility advantage:** Springs maintain velocity when interrupted — CSS keyframes restart from zero. This makes springs ideal for gestures users might change mid-motion.

### Staggered Reveal (Sections, Feature Lists)

```tsx
"use client"
import { motion } from "framer-motion" // or "motion/react"

const container = {
  hidden: {},
  show: { transition: { staggerChildren: 0.1 } }
}
const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0, transition: { duration: 0.4, ease: [0.22, 1, 0.36, 1] } }
}

export function StaggeredList({ items }) {
  return (
    <motion.div variants={container} initial="hidden" whileInView="show" viewport={{ once: true, margin: "-100px" }}>
      {items.map(child => <motion.div key={child.id} variants={item}>{child}</motion.div>)}
    </motion.div>
  )
}
```

CRITICAL: Parent `variants` and children MUST reside in the same Client Component tree.

### Scroll-Triggered Reveal

Use `whileInView` with `viewport={{ once: true }}` to trigger on first appearance only. Add `margin: "-100px"` to trigger slightly before element enters viewport.

```tsx
<motion.div
  initial={{ opacity: 0, y: 30 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, margin: "-100px" }}
  transition={{ duration: 0.5, ease: [0.22, 1, 0.36, 1] }}
>
```

### Parallax & Scroll-Linked

```tsx
import { useScroll, useTransform, motion } from "framer-motion"

function ParallaxSection() {
  const ref = useRef(null)
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "end start"] })
  const y = useTransform(scrollYProgress, [0, 1], [100, -100])
  const opacity = useTransform(scrollYProgress, [0, 0.2, 0.8, 1], [0, 1, 1, 0])

  return (
    <section ref={ref}>
      <motion.div style={{ y, opacity }}>...</motion.div>
    </section>
  )
}
```

### Layout Transitions

Use `layout` and `layoutId` props for smooth re-ordering, resizing, and shared element transitions across state changes. Example: pricing toggle between monthly/annual should morph card heights, not snap.

```tsx
<motion.div layout layoutId="pricing-card" transition={{ type: "spring", stiffness: 500, damping: 40 }}>
```

### Exit Animations with AnimatePresence

Wrap conditionally rendered elements in `<AnimatePresence>` for clean exit animations. Always provide `key` props.

```tsx
import { AnimatePresence, motion } from "framer-motion"

<AnimatePresence mode="wait">
  {isVisible && (
    <motion.div
      key="content"
      initial={{ opacity: 0, y: 10 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -10 }}
      transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
    >
      Content
    </motion.div>
  )}
</AnimatePresence>
```

### Modal / Dialog Animation

Overlays emerge from their trigger source. Never just `opacity: 0 → 1` centered on screen. Start around `scale(0.85–0.9)`, never `scale(0)`.

```tsx
const backdrop = {
  hidden: { opacity: 0 },
  show: { opacity: 1 }
}
const modal = {
  hidden: { opacity: 0, scale: 0.9, y: 10 },
  show: { opacity: 1, scale: 1, y: 0, transition: { type: "spring", stiffness: 500, damping: 40 } }
}
```

### Magnetic Hover (Performance-Critical)

NEVER use React `useState` for magnetic hover or continuous mouse tracking. Use exclusively `useMotionValue` and `useTransform` outside the React render cycle.

```tsx
"use client"
import { useMotionValue, useSpring, motion } from "framer-motion"

function MagneticButton({ children }) {
  const x = useSpring(0, { stiffness: 150, damping: 15 })
  const y = useSpring(0, { stiffness: 150, damping: 15 })

  const handleMouse = (e: React.MouseEvent<HTMLButtonElement>) => {
    const rect = e.currentTarget.getBoundingClientRect()
    const dx = e.clientX - rect.left - rect.width / 2
    const dy = e.clientY - rect.top - rect.height / 2
    x.set(dx * 0.15)
    y.set(dy * 0.15)
  }

  return (
    <motion.button
      style={{ x, y }}
      onMouseMove={handleMouse}
      onMouseLeave={() => { x.set(0); y.set(0) }}
      whileTap={{ scale: 0.97 }}
      transition={{ type: "spring", stiffness: 500, damping: 30 }}
    >
      {children}
    </motion.button>
  )
}
```

### Animated Number Counter

```tsx
import { useSpring, useTransform, motion } from "framer-motion"
import { useEffect } from "react"

function AnimatedNumber({ value }: { value: number }) {
  const spring = useSpring(0, { stiffness: 100, damping: 30 })
  const display = useTransform(spring, (current) => Math.round(current).toLocaleString())
  useEffect(() => { spring.set(value) }, [spring, value])
  return <motion.span>{display}</motion.span>
}
```

### Perpetual Micro-Animations

For "alive" feeling — floating elements, pulsing dots, infinite carousels. These MUST be:
1. Memoized with `React.memo`
2. Isolated in their own Client Component with `"use client"`
3. Never trigger parent re-renders
4. Paused when off-screen using `IntersectionObserver`

```tsx
// Pause looping animations off-screen to save GPU resources
function usePauseOffscreen<T extends HTMLElement>() {
  const ref = useRef<T | null>(null)
  useEffect(() => {
    const el = ref.current
    if (!el) return
    const io = new IntersectionObserver(([entry]) => {
      el.style.animationPlayState = entry.isIntersecting ? "running" : "paused"
    })
    io.observe(el)
    return () => io.disconnect()
  }, [])
  return ref
}
```

### Accessibility: Reduced Motion

Always respect `prefers-reduced-motion`. Use `useReducedMotion` hook:

```tsx
import { useReducedMotion, motion } from "framer-motion"

function FadeIn({ children }) {
  const shouldReduceMotion = useReducedMotion()
  return (
    <motion.div
      initial={shouldReduceMotion ? false : { opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: shouldReduceMotion ? 0 : 0.4 }}
    >
      {children}
    </motion.div>
  )
}
```

Gate hover animations behind `@media (hover: hover) and (pointer: fine)` to avoid false positives on touch.

### Performance Guardrails

- **Only animate `transform` and `opacity`** — these skip layout and paint. Acceptable: `color`, `background-color` for state feedback. Never animate `width`, `height`, `top`, `left`, `margin`, `padding`.
- **CSS transitions > WAAPI > CSS keyframes > JS.** Under load, CSS animations stay smooth while JS drops frames. Prefer CSS transitions for predetermined state changes; use Motion for gestures, drag, and coordinated UI.
- **Toggle `will-change` only during heavy motion, remove after.** Never set it permanently. Only for `transform` and `opacity`.
- **Never use CSS variables for drag gesture animation** — repaints every frame on all children. Use direct `style.transform` or Motion values instead.
- **Do not mix Motion `x`/`y` props** with a handwritten `transform` string on the same element. Pick one transform owner.
- **Pause looping animations off-screen** with `IntersectionObserver`.
- **Memoize animation variants** with `useMemo` or define outside components. Never create inline style objects in render.
- **Apply grain/noise filters** only to fixed, `pointer-events-none` pseudo-elements. Never to scrolling containers.
- **Wrap dynamic lists** in `<AnimatePresence>` for clean exit animations.
- **Disable transitions during theme switches:** `[data-theme-switching] * { transition: none !important }`.
- **Target 60fps minimum**, 120fps on high refresh rate displays. Test on actual devices, especially mid-range Android phones.

### Anti-Patterns (Motion)

- `transition: all` — triggers layout recalc and animates unintended properties
- Animating layout properties (`width`, `height`, `top`, `left`) for interactive feedback
- Using `ease-in` for UI entrances — feels sluggish
- Animating from `scale(0)` — nothing appears from nothing. Use `scale(0.85–0.95)`
- Animating on mount without user trigger — unexpected motion is disorienting
- Permanent `will-change` — toggle it only during heavy motion
- CSS variables for drag gesture animation — repaints every frame
- Symmetric enter/exit timing — exit should be faster (user expects instant response)
- Hard stops on drag boundaries — use friction/damping instead
- Keyframes on rapidly-triggered elements — use CSS transitions for interruptibility
- Static cuts between related views — if views share elements, transition them in place
- Duplicating persistent elements across states — animate the same element from current to next position
- Generic centre-screen entrance for contextual content — emerge from the trigger source
