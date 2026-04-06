# SaaS Landing Page Section Patterns

Detailed patterns for each common SaaS landing page section, with structural guidance and code skeletons.

## Table of Contents

1. [Hero Section](#hero-section)
2. [Social Proof Bar](#social-proof-bar)
3. [Problem/Agitation Section](#problem-section)
4. [Features Section](#features-section)
5. [How It Works](#how-it-works)
6. [Testimonials](#testimonials)
7. [Pricing](#pricing)
8. [FAQ](#faq)
9. [Final CTA](#final-cta)
10. [Footer](#footer)

---

## Hero Section

### Split Layout (Recommended for most SaaS)

```
┌─────────────────────────────────────────────┐
│  Nav: Logo    Features  Pricing  CTA Button │
├─────────────────────┬───────────────────────┤
│                     │                       │
│  Badge: "New: X"   │                       │
│                     │   [Product Screenshot │
│  H1: Value prop     │    or Illustration]   │
│  in 6-10 words      │                       │
│                     │                       │
│  Subtext: 1-2 lines │                       │
│  of elaboration     │                       │
│                     │                       │
│  [Primary CTA]      │                       │
│  Secondary link     │                       │
│                     │                       │
│  Micro-proof:       │                       │
│  "Trusted by 2k+"   │                       │
│                     │                       │
├─────────────────────┴───────────────────────┤
│  (Section separator / gradient fade)        │
└─────────────────────────────────────────────┘
```

Structural rules:
- Text column: `lg:w-1/2` with `pr-12 lg:pr-20` breathing room
- Visual column: `lg:w-1/2` with product screenshot or generated illustration
- Hero must be `min-h-[100dvh]` with `flex items-center`
- Badge above headline: small pill with announcement ("New: Feature X" or "v2.0 Launch")
- Headline: 6-10 words, concrete outcome, not abstract
- Subtext: max 2 lines, `text-lg text-muted-foreground`
- Primary CTA: filled, high contrast, action verb
- Secondary CTA: ghost button or text link ("Watch demo →")
- Micro social proof below CTAs: "Trusted by 2,000+ teams" or star rating

Headline formulas:
- "[Verb] [Outcome] with [Product]" → "Ship faster with Acme"
- "[Outcome] without [Pain]" → "Deploy without the headaches"
- "The [Category] for [Audience]" → "The deployment platform for teams"
- "[Number] [Metric] with [Product]" → "10x faster deployments with Acme"

### Asymmetric Statement Layout

For premium/enterprise positioning. Maximum whitespace, bold typography.

```
┌─────────────────────────────────────────────┐
│  Nav                                        │
├─────────────────────────────────────────────┤
│                                             │
│                                             │
│          Massive headline                   │
│          `text-6xl md:text-8xl`             │
│          tracking-tighter                   │
│                                             │
│          Short subtext                      │
│          [CTA]                              │
│                                             │
│                                             │
│                                             │
│  ——————————————————————————————————————————— │
│  Logo bar (subtle, grayscale)               │
└─────────────────────────────────────────────┘
```

### Product Showcase Layout

When the product UI is the selling point.

```
┌─────────────────────────────────────────────┐
│  Nav                                        │
├─────────────────────────────────────────────┤
│         Badge                               │
│         Headline                            │
│         Subtext                             │
│         [CTA]  [Secondary]                  │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │                                       │  │
│  │     Product Screenshot / Demo         │  │
│  │     with subtle shadow/float effect   │  │
│  │                                       │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  Logo bar                                   │
└─────────────────────────────────────────────┘
```

The product screenshot should have:
- A subtle shadow: `shadow-[0_20px_60px_-15px_rgba(0,0,0,0.15)]`
- Optional border: `border border-border/50 rounded-xl`
- Slight float animation if motion is appropriate

---

## Social Proof Bar

Compact, grayscale logos. Purpose: instant credibility.

```
┌─────────────────────────────────────────────┐
│  "Trusted by teams at"                      │
│  [Logo] [Logo] [Logo] [Logo] [Logo] [Logo]  │
└─────────────────────────────────────────────┘
```

Rules:
- Grayscale by default: `filter: grayscale(100%) opacity(0.5)`
- On hover: `filter: grayscale(0%) opacity(1)` with transition
- Horizontal scroll on mobile if needed
- Max 6-8 logos. More = clutter.
- If no real logos, skip this section. Do not fake it.

---

## Problem Section

Frame the pain before presenting the solution.

```
┌─────────────────────────────────────────────┐
│  Section label: "The Problem"               │
│                                             │
│  H2: Agitation headline                     │
│  "Your team wastes 40% of dev time on X"    │
│                                             │
│  Pain points (2-3 items):                   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐      │
│  │ Pain 1  │ │ Pain 2  │ │ Pain 3  │      │
│  │ + icon  │ │ + icon  │ │ + icon  │      │
│  └─────────┘ └─────────┘ └─────────┘      │
│                                             │
│  Transition line to solution                │
└─────────────────────────────────────────────┘
```

---

## Features Section

### Zig-Zag Pattern (4-6 features)

Alternating text/visual rows. Each row is a feature.

```
Row 1:  [Text Left]     [Visual Right]
Row 2:  [Visual Left]   [Text Right]
Row 3:  [Text Left]     [Visual Right]
```

Each feature block:
- Small label ("Feature Name")
- Headline (benefit, not feature description)
- 2-3 bullet points or short paragraph
- Visual: screenshot, illustration, or animation

### Bento Grid Pattern (feature-rich products)

Asymmetric tile layout.

```
┌──────────┬─────┬─────┐
│          │     │     │
│  Large   │ Sm  │ Sm  │
│  Tile    │     │     │
│          ├─────┴─────┤
│          │           │
├────┬─────┤  Wide     │
│    │     │  Tile     │
│ Sm │ Sm  │           │
│    │     │           │
└────┴─────┴───────────┘
```

CSS Grid: `grid grid-cols-1 md:grid-cols-3 gap-4` with `md:col-span-2` and `md:row-span-2` for larger tiles.

Tiles use `rounded-2xl border border-border/50 bg-surface p-6` with generous padding.

### Tabbed Pattern (complex products)

One feature highlighted at a time.

```
┌─────────────────────────────────────────────┐
│  [Tab 1] [Tab 2] [Tab 3] [Tab 4]           │
│                                             │
│  Active tab content:                        │
│  ┌─────────────────────────────────────────┐│
│  │ [Visual / Animation for active feature] ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Feature headline                           │
│  Feature description                        │
│  [Learn more →]                             │
└─────────────────────────────────────────────┘
```

Tab pills: `rounded-full px-4 py-2 text-sm`. Active state uses primary color fill.

---

## How It Works

3-step linear process. Builds confidence for complex products.

```
┌─────────────────────────────────────────────┐
│  "How it works"                             │
│                                             │
│  ┌─────┐    ┌─────┐    ┌─────┐             │
│  │  1  │───→│  2  │───→│  3  │             │
│  │Step │    │Step │    │Step │             │
│  │Title│    │Title│    │Title│             │
│  │Desc │    │Desc │    │Desc │             │
│  └─────┘    └─────┘    └─────┘             │
└─────────────────────────────────────────────┘
```

- Steps connected by lines or arrows (CSS or SVG)
- Each step: number badge + title + 1-line description + optional micro-illustration
- Keep to 3 steps. 4 is okay. 5+ is too many.

---

## Testimonials

### Card Carousel

```
┌─────────────────────────────────────────────┐
│  "What our customers say"                   │
│                                             │
│  ┌───────┐ ┌───────┐ ┌───────┐             │
│  │ Quote │ │ Quote │ │ Quote │   ← scroll  │
│  │       │ │       │ │       │             │
│  │ Avatar│ │ Avatar│ │ Avatar│             │
│  │ Name  │ │ Name  │ │ Name  │             │
│  │ Role  │ │ Role  │ │ Role  │             │
│  └───────┘ └───────┘ └───────┘             │
└─────────────────────────────────────────────┘
```

Rules:
- Real quotes with specific details, not generic praise
- Avatar + full name + title + company
- 3 visible on desktop, 1 on mobile (horizontal scroll)
- Star rating above quote if applicable

### Wall of Love / Grid

For products with many testimonials.

```
┌───────┐ ┌───────┐ ┌───────┐
│ Short │ │ Short │ │ Short │
│ quote │ │ quote │ │ quote │
├───────┤ ├───────┤ ├───────┤
│ Short │ │ Short │ │ Short │
│ quote │ │ quote │ │ quote │
└───────┘ └───────┘ └───────┘
```

Masonry layout with `columns-1 md:columns-2 lg:columns-3`. Cards use `break-inside-avoid mb-4`.

---

## Pricing

```
┌─────────────────────────────────────────────┐
│  "Simple, transparent pricing"              │
│  [Monthly] [Annual (save 20%)]              │
│                                             │
│  ┌─────┐  ┌──────────┐  ┌─────┐            │
│  │ Free│  │  Pro ★   │  │ Ent │            │
│  │ $0  │  │  $29/mo  │  │Custom│           │
│  │     │  │          │  │     │            │
│  │Feat │  │ Feat     │  │Feat │            │
│  │Feat │  │ Feat     │  │Feat │            │
│  │     │  │ Feat     │  │     │            │
│  │[CTA]│  │ [CTA]   │  │[CTA]│            │
│  └─────┘  └──────────┘  └─────┘            │
└─────────────────────────────────────────────┘
```

Rules:
- Highlight the recommended plan (border, scale, "Most Popular" badge)
- 3 plans is the sweet spot. 2 works. 4+ is overwhelming.
- Toggle between monthly/annual with a switch
- Feature checklist with checkmarks (use icons, not emoji)
- Enterprise plan: "Contact us" CTA, not a price

---

## FAQ

Accordion pattern. Addresses real objections.

```
┌─────────────────────────────────────────────┐
│  "Frequently asked questions"               │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ ▸ How does the free trial work?         ││
│  ├─────────────────────────────────────────┤│
│  │ ▾ Can I cancel anytime?                 ││
│  │   Yes, you can cancel... (expanded)     ││
│  ├─────────────────────────────────────────┤│
│  │ ▸ What about data security?             ││
│  ├─────────────────────────────────────────┤│
│  │ ▸ Do you offer refunds?                 ││
│  └─────────────────────────────────────────┘│
└─────────────────────────────────────────────┘
```

Rules:
- 5-8 questions max
- Address real objections: pricing, security, migration, cancellation, limits
- Not softball: "How do I get started?" is useless. "What happens when I hit my plan limit?" is valuable.
- Accordion with smooth height animation
- Left-align text, full-width container

---

## Final CTA

The last conversion opportunity. Bold, simple, urgent.

```
┌─────────────────────────────────────────────┐
│                                             │
│        "Ready to [achieve outcome]?"        │
│        "Start your free trial today."       │
│                                             │
│           [Get Started Free →]              │
│       No credit card required.              │
│                                             │
└─────────────────────────────────────────────┘
```

- Can use a gradient or accent background for visual separation
- Single CTA, no alternatives
- Reiterate the no-risk message ("No credit card", "Free 14-day trial")
- Keep copy short: headline + subtext + button

---

## Footer

```
┌─────────────────────────────────────────────┐
│  Logo    [Product] [Company] [Legal]        │
│          Features   About    Privacy        │
│          Pricing    Blog     Terms          │
│          Docs       Careers  Cookie Policy  │
│          API        Contact                 │
│                                             │
│  ─────────────────────────────────────────  │
│  © 2024 Company. All rights reserved.       │
│  [Twitter] [GitHub] [LinkedIn]              │
└─────────────────────────────────────────────┘
```

Rules:
- 4 columns on desktop, stacked on mobile
- Social links as icon buttons
- Separator line above copyright
- Consistent with overall page tone
