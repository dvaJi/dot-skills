# Color Palettes by Product Type

Curated color palettes organized by industry/product type. All values are Tailwind CSS tokens.

## Table of Contents

1. [SaaS / Developer Tools](#saas--developer-tools)
2. [Fintech / Finance](#fintech--finance)
3. [Healthcare / Wellness](#healthcare--wellness)
4. [E-Commerce / Retail](#e-commerce--retail)
5. [Education / EdTech](#education--edtech)
6. [Agency / Creative](#agency--creative)
7. [Enterprise / B2B](#enterprise--b2b)
8. [AI / Machine Learning](#ai--machine-learning)

---

## SaaS / Developer Tools

Clean, trustworthy, technical. Neutral bases with a single high-contrast accent.

### Palette 1: "Vercel Neutral"
```
Background:    white / zinc-50
Surface:       white
Text:          zinc-900
Text muted:    zinc-500
Accent:        zinc-900 (dark buttons, links)
Border:        zinc-200
```
No color accent. Pure monochrome. Works for: developer tools, infra products, anything where "serious" > "friendly".

### Palette 2: "Linear Blue"
```
Background:    slate-950 (dark) / white (light)
Surface:       slate-900 / white
Text:          white / slate-900
Text muted:    slate-400 / slate-500
Accent:        blue-500 (#3b82f6)
Accent hover:  blue-400
Border:        slate-800 / slate-200
```
Works for: project management, collaboration tools, analytics platforms.

### Palette 3: "Emerald Growth"
```
Background:    white
Surface:       white
Text:          slate-900
Text muted:    slate-500
Accent:        emerald-600 (#059669)
Accent hover:  emerald-500
Border:        slate-200
```
Works for: CRM, growth tools, marketing platforms, anything signaling progress/success.

### Palette 4: "Amber Warmth"
```
Background:    stone-50
Surface:       white
Text:          stone-900
Text muted:    stone-500
Accent:        amber-600 (#d97706)
Accent hover:  amber-500
Border:        stone-200
```
Works for: creative tools, content platforms, warm/friendly SaaS.

---

## Fintech / Finance

Trust, security, stability. Deeper blues, greens. Conservative accents.

### Palette 1: "Institutional Trust"
```
Background:    white
Surface:       slate-50
Text:          slate-900
Text muted:    slate-500
Accent:        blue-700 (#1d4ed8)
Accent hover:  blue-600
Border:        slate-200
```

### Palette 2: "Wealth Green"
```
Background:    gray-50
Surface:       white
Text:          gray-900
Text muted:    gray-500
Accent:        green-700 (#15803d)
Accent hover:  green-600
Border:        gray-200
```

---

## Healthcare / Wellness

Calm, clean, approachable. Soft blues, greens, teals.

### Palette 1: "Clinical Calm"
```
Background:    white
Surface:       sky-50
Text:          slate-800
Text muted:    slate-500
Accent:        teal-600 (#0d9488)
Accent hover:  teal-500
Border:        slate-200
```

### Palette 2: "Wellness Warm"
```
Background:    orange-50 / warmwhite
Surface:       white
Text:          stone-800
Text muted:    stone-500
Accent:        rose-500 (#f43f5e)
Accent hover:  rose-400
Border:        stone-200
```

---

## E-Commerce / Retail

Energy, urgency, variety. Warmer accents, slightly higher saturation.

### Palette 1: "Commerce Energy"
```
Background:    white
Surface:       white
Text:          gray-900
Text muted:    gray-500
Accent:        orange-600 (#ea580c)
Accent hover:  orange-500
Border:        gray-200
```

### Palette 2: "Premium Retail"
```
Background:    stone-50
Surface:       white
Text:          stone-900
Text muted:    stone-500
Accent:        stone-900 (monochrome accent)
Accent hover:  stone-700
Border:        stone-200
```

---

## Education / EdTech

Friendly, accessible, encouraging. Brighter accents, warmer neutrals.

### Palette 1: "Learning Blue"
```
Background:    white
Surface:       blue-50
Text:          slate-800
Text muted:    slate-500
Accent:        indigo-600 (#4f46e5)
Accent hover:  indigo-500
Border:        slate-200
```

### Palette 2: "Playful Learning"
```
Background:    amber-50
Surface:       white
Text:          gray-800
Text muted:    gray-500
Accent:        violet-600 (#7c3aed)
Accent hover:  violet-500
Border:        gray-200
```

---

## Agency / Creative

Bold, distinctive, expressive. Dark backgrounds, high contrast, unconventional accents.

### Palette 1: "Creative Dark"
```
Background:    zinc-950
Surface:       zinc-900
Text:          white
Text muted:    zinc-400
Accent:        fuchsia-500 (#d946ef)
Accent hover:  fuchsia-400
Border:        zinc-800
```

### Palette 2: "Studio Minimal"
```
Background:    white
Surface:       gray-50
Text:          gray-900
Text muted:    gray-400
Accent:        gray-900
Accent hover:  gray-700
Border:        gray-200
```

---

## Enterprise / B2B

Professional, clean, data-focused. Muted accents, generous whitespace.

### Palette 1: "Enterprise Blue"
```
Background:    slate-50
Surface:       white
Text:          slate-800
Text muted:    slate-500
Accent:        indigo-600 (#4f46e5)
Accent hover:  indigo-500
Border:        slate-200
```

### Palette 2: "Data Platform"
```
Background:    white
Surface:       slate-50
Text:          slate-900
Text muted:    slate-500
Accent:        cyan-600 (#0891b2)
Accent hover:  cyan-500
Border:        slate-200
```

---

## AI / Machine Learning

Modern, futuristic, but not cliché. Avoid purple gradients. Use deep neutrals with unexpected accents.

### Palette 1: "AI Research"
```
Background:    zinc-950
Surface:       zinc-900
Text:          zinc-100
Text muted:    zinc-400
Accent:        emerald-400 (#34d399)
Accent hover:  emerald-300
Border:        zinc-800
```

### Palette 2: "ML Platform"
```
Background:    white
Surface:       slate-50
Text:          slate-900
Text muted:    slate-500
Accent:        violet-600 (#7c3aed)
Accent hover:  violet-500
Border:        slate-200
```
Note: Violet accent is acceptable here for ML/AI when paired with neutral base — the ban applies to generic purple/blue gradient backgrounds, not strategic accent use.

---

## Usage Guidelines

1. Pick ONE palette. Do not mix across sections.
2. The accent color is for CTAs, links, active states, and highlights only. Not for backgrounds or large surfaces.
3. Verify contrast ratios: text on background ≥ 4.5:1, accent on background ≥ 3:1.
4. Test in both light and dark if supporting both modes.
5. If the user's existing codebase has a different palette, defer to theirs unless they ask for a change.
