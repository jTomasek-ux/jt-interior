# Interior Honey — CTA & Text Animation Kit

Focused reference for building the JT Interiors pill CTA and `animation-text-slide-replace`.
Use this file when you only need buttons and hover text motion — not full page layout.

**Canonical implementation:** `components/button-primary.tsx`  
**Related full-site spec:** `DESIGN(Architecture).md`

---

## Quick reference

| Piece | Value |
|---|---|
| Button shape | Pill — `rounded-[100px]` |
| Default CTA | Black bg, light text, white dot |
| Label typography | `14px / 14px`, bold, `tracking-[0.06em]` |
| Padding | `py-4 px-5` (16px vertical, 20px horizontal) |
| Text hover | `animation-text-slide-replace` |
| Hover duration | `500ms` |
| Hover easing | `cubic-bezier(0.625, 0.05, 0, 1)` |
| Font | Satoshi via `font-sans` (inherits from body) |

---

## Rounding

All interactive pills in this system use the same corner radius.

| Token | CSS / Tailwind | Used for |
|---|---|---|
| `pill` | `100px` → `rounded-[100px]` | CTA buttons, Menu, Close, form submit |
| `dot` | `rounded-full` | Circular indicator on primary CTA |
| CSS variable | `--radius-pill: 100px` in `app/globals.css` | Theme token (components use class directly) |

**Rules:**
- Always use `rounded-[100px]` on pill buttons — not `rounded-full` (full makes a circle on square elements).
- Dot indicator is always a perfect circle: `size-1.5 rounded-full` (6×6px).
- Do not mix smaller radii on CTAs; consistency is part of the brand.

---

## CTA anatomy

A primary CTA is three parts inside one clickable element:

```
┌─────────────────────────────────────────┐
│  [ animated label ]  ●                  │  ← pill container (group)
└─────────────────────────────────────────┘
        ↑                ↑
   text-slide         dot indicator
```

| # | Part | Role |
|---|---|---|
| 1 | Root (`Link` or `button`) | `group`, flex row, pill bg, padding |
| 2 | Label wrapper | `overflow-hidden` viewport, fixed height = one line |
| 3 | Label stack | Two identical lines; inner stack translates up on hover |
| 4 | Dot (primary only) | Small bordered circle; fills on hover/focus |

---

## `button-primary` — default CTA

### Spec

| Property | Value |
|---|---|
| Component | `ButtonPrimary` in `components/button-primary.tsx` |
| Element | Next.js `Link` |
| Default label | `GET IN TOUCH` |
| Default href | `/contact` |
| Props | `href?`, `label?`, `className?` |

### Root classes

```
group inline-flex items-center gap-2.5 rounded-[100px] bg-black px-5 py-4 text-[14px] leading-[14px] font-bold tracking-[0.06em] text-on-dark
```

| Property | Detail |
|---|---|
| Layout | `inline-flex items-center gap-2.5` (10px between label and dot) |
| Background | `#000000` (`bg-black`) |
| Text | `#FCFCFC` (`text-on-dark`) |
| Padding | `py-4` = 16px top/bottom, `px-5` = 20px left/right |
| Radius | `rounded-[100px]` |
| Typography | 14px, line-height 14px, bold, letter-spacing 0.06em |

### Dot indicator

```
inline-block size-1.5 shrink-0 rounded-full border border-white transition-[background-color] duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:bg-white group-focus-visible:bg-white
```

| State | Appearance |
|---|---|
| Default | Transparent fill, 1px white border |
| Hover / focus-visible | Solid white fill |
| Accessibility | `aria-hidden` on dot |

### Full markup (copy-paste)

```tsx
import Link from "next/link";

<Link
  href="/contact"
  className="group inline-flex items-center gap-2.5 rounded-[100px] bg-black px-5 py-4 text-[14px] leading-[14px] font-bold tracking-[0.06em] text-on-dark"
>
  <span className="relative block h-[14px] overflow-hidden">
    <span className="flex flex-col transition-transform duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:-translate-y-1/2 group-focus-visible:-translate-y-1/2">
      <span className="block h-[14px]">GET IN TOUCH</span>
      <span className="block h-[14px]" aria-hidden>
        GET IN TOUCH
      </span>
    </span>
  </span>
  <span
    className="inline-block size-1.5 shrink-0 rounded-full border border-white transition-[background-color] duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:bg-white group-focus-visible:bg-white"
    aria-hidden
  />
</Link>
```

### Usage via component

```tsx
import { ButtonPrimary } from "@/components/button-primary";

<ButtonPrimary />
<ButtonPrimary href="/process" label="GET TO KNOW OUR PROCESS" />
<ButtonPrimary href="/contact" label="TELL US ABOUT YOUR PROJECT" className="w-fit" />
```

---

## CTA variants (same shape & animation)

### Light pill — no dot (Menu button)

```
group inline-flex items-center rounded-[100px] bg-[#F8F8F8] px-5 py-4 text-[14px] leading-[14px] font-bold tracking-[0.06em] text-black
```

- Same `rounded-[100px]`, padding, typography, text-slide.
- No dot indicator.
- Used for: `Menu` in `components/scroll-actions.tsx`.

### Close pill — no dot (dark)

Same classes as `button-primary` root, label `Close`, no dot.

### Submit pill — with dot (contact form)

```
group inline-flex w-fit items-center gap-2.5 rounded-[100px] bg-black px-5 py-3.5 text-[14px] leading-[14px] font-bold tracking-[0.06em] text-on-dark disabled:opacity-60 md:py-4
```

- Same pill radius and dot.
- Slightly shorter mobile vertical padding (`py-3.5`).
- Labels: `SEND ENQUIRY` / `SENDING…`.
- Used in: `components/contact-form.tsx`.

---

## Creating a custom CTA variant

Keep shape, typography, radius, and animation. Only change what you need.

### Always keep

- `rounded-[100px]`
- `text-[14px] leading-[14px] font-bold tracking-[0.06em]`
- `py-4` (unless mobile submit variant)
- `animation-text-slide-replace` with `h-[14px]` viewport
- `group` on root
- Dot border/hover color should match text color on colored backgrounds

### Safe to change

| Property | Example |
|---|---|
| Label | `"VIEW WORKS"` |
| href | `"/works"` |
| Background | `bg-[#EDE7DE]`, `bg-white` |
| Text color | `text-black`, `text-foreground` |
| Horizontal padding | `px-8`, `px-10`, `px-12` (wider/narrower pill) |
| Width | `w-fit`, `self-center` |
| Dot border | `border-black` on light backgrounds |
| Dot hover fill | `group-hover:bg-black` on light backgrounds |

### Example — light honey CTA on warm background

```tsx
<Link
  href="/works"
  className="group inline-flex items-center gap-2.5 rounded-[100px] bg-[#EDE7DE] px-10 py-4 text-[14px] leading-[14px] font-bold tracking-[0.06em] text-black"
>
  {/* animation-text-slide-replace — same structure, h-[14px] */}
  <span className="relative block h-[14px] overflow-hidden">
    <span className="flex flex-col transition-transform duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:-translate-y-1/2 group-focus-visible:-translate-y-1/2">
      <span className="block h-[14px]">VIEW WORKS</span>
      <span className="block h-[14px]" aria-hidden>VIEW WORKS</span>
    </span>
  </span>
  <span
    className="inline-block size-1.5 shrink-0 rounded-full border border-black transition-[background-color] duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:bg-black group-focus-visible:bg-black"
    aria-hidden
  />
</Link>
```

---

## `animation-text-slide-replace`

Reusable hover/focus text motion. Works on links, buttons, and nav items — not only CTAs.

### What it does

On hover or focus-visible, the visible line moves up and out of view. An identical copy below slides into place. The text does not change — only the motion.

### Requirements

1. Parent element has class `group`
2. Outer viewport: `overflow-hidden` + fixed height = exactly one line height
3. Inner stack: `flex flex-col` + `transition-transform`
4. Two child lines: same text, same height; second line has `aria-hidden`
5. Hover trigger: `group-hover:-translate-y-1/2 group-focus-visible:-translate-y-1/2`

### Timing

| Property | Value |
|---|---|
| Property animated | `transform` |
| Duration | `500ms` (`duration-500`) |
| Easing | `cubic-bezier(0.625, 0.05, 0, 1)` |
| Distance | `-translate-y-1/2` (50% of stack height) |

### Default pattern (14px — matches CTA)

```
outer:  relative block h-[14px] overflow-hidden
inner:  flex flex-col transition-transform duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:-translate-y-1/2 group-focus-visible:-translate-y-1/2
line:   block h-[14px]
line-2: block h-[14px]  +  aria-hidden
```

### Standalone snippet (any element)

```tsx
<Link href="/studio" className="group text-[14px] leading-[14px] font-semibold tracking-[0.08em]">
  <span className="relative block h-[14px] overflow-hidden">
    <span className="flex flex-col transition-transform duration-500 ease-[cubic-bezier(0.625,0.05,0,1)] group-hover:-translate-y-1/2 group-focus-visible:-translate-y-1/2">
      <span className="block h-[14px]">STUDIO</span>
      <span className="block h-[14px]" aria-hidden>STUDIO</span>
    </span>
  </span>
</Link>
```

### Viewport height rule

**The outer `h-[…]` must equal the line `h-[…]` and match the element's `line-height`.**

| Context | Viewport / line height |
|---|---|
| CTA, nav, footer legal | `h-[14px]` |
| Testimonial link | `h-[16px]` |
| "different" hero link | `h-[17px]` / `md:h-[18px]` |
| Footer nav (fluid) | `h-[1.02em]` |
| Menu drawer links | `h-[44px]` / `md:h-[59px]` |

If heights mismatch, the animation will clip or jump.

### Where it is used on the site

- `ButtonPrimary` and form submit
- Hero navigation links
- "we are **different**" link
- Footer navigation + legal links
- Contact / legal "Back home"
- Scroll menu + Close button
- Testimonial "View project →"

---

## AI prompt templates

### Exact default CTA

```
Use button-primary from DESIGN(Interior-Honey).md.
Reuse components/button-primary.tsx or copy the full markup block verbatim.
```

### CTA with custom label, color, width

```
Create a button-primary variant from DESIGN(Interior-Honey).md.

KEEP: rounded-[100px], text 14px/14px font-bold tracking-[0.06em], py-4,
animation-text-slide-replace (h-[14px]), dot indicator, 500ms cubic-bezier(0.625, 0.05, 0, 1).

CHANGE:
- label: "[YOUR TEXT]"
- href: "[YOUR URL]"
- background: [COLOR]
- text color: [COLOR]
- horizontal padding: px-[N] (default px-5)
- dot border + hover fill: match text color
```

### Text-slide only (no button)

```
Apply animation-text-slide-replace from DESIGN(Interior-Honey).md to [ELEMENT].
Use the 14px pattern unless the target text size differs — then match viewport height to line-height.
Parent needs class "group". Do not change surrounding layout.
```

### Light pill without dot

```
Create a light pill from DESIGN(Interior-Honey).md (button-secondary pattern):
rounded-[100px], bg #F8F8F8, text black, same padding and text-slide. No dot.
```

---

## Checklist before shipping a new CTA

- [ ] Root has `group`
- [ ] `rounded-[100px]` on pill
- [ ] Label is `14px / 14px`, bold, `tracking-[0.06em]`
- [ ] Padding `py-4 px-5` (or intentional override documented)
- [ ] Text-slide viewport height matches line height
- [ ] Duplicate line has `aria-hidden`
- [ ] Dot border/fill matches text color on non-black buttons
- [ ] Hover works on both `hover` and `focus-visible`
- [ ] Uses `font-sans` (Satoshi) via body inheritance
