# HostelAI Design System

Production SaaS dashboard design system (Stripe / Linear / Vercel style). Use this for all UI work.

---

## 1. What Was Wrong (PDF Analysis)

| Problem | Cause | Fix |
|--------|--------|-----|
| **Sidebar gradient overpowering layout** | Heavy gradient or accent block on sidebar | Sidebar uses solid `bg-slate-900` and `border-r border-white/10` only. No gradients. |
| **Purple block covering half screen** | Large gradient/glow orbs or full-width accent | Removed. Single background `bg-slate-950`; no full-width purple blocks. |
| **Layout not constrained** | No max-width on content | Main content wrapped in `max-w-7xl mx-auto w-full`. |
| **Inconsistent padding** | Mixed p-4, p-6, p-8 | Standardised: main `p-8`, cards `p-6`, sections `space-y-8`. |
| **Weak typography hierarchy** | Similar sizes/weights everywhere | Page title → Section title → Card title → Body → Muted (see below). |
| **Cards blending into background** | Same tone as background | Cards use `bg-slate-900`, `border border-white/10`, `shadow-lg` so they separate. |
| **Grid alignment inconsistent** | Different gaps and breakpoints | One system: `gap-8`, `grid-cols-1 md:grid-cols-2 lg:grid-cols-3` (or 4 where needed). |
| **Overuse of glow and gradients** | Decorative glows on cards/nav | Reduced to minimal: only buttons and small accents use gradient. |
| **Content not centered** | No container or wrong alignment | `max-w-7xl mx-auto w-full` in main; no margin hacks. |
| **Sidebar + content not proper flex** | Margin-left or absolute layout | Flex layout: `flex h-screen overflow-hidden` → sidebar `w-64 shrink-0` + main `flex-1 min-w-0 overflow-hidden`. |
| **w-screen / 100vw overflow** | Full viewport width causing horizontal scroll | Avoided; no `w-screen` or `100vw`; main uses `min-w-0` to allow flex shrink. |
| **No clear section separation** | No spacing or borders | `space-y-8` between sections; cards and borders define blocks. |

---

## 2. Why This Structure Fixes Overflow & Purple Block

- **Single background**  
  Only `bg-slate-950` on the shell. No full-width purple or gradient panels, so no “half-screen purple block”.

- **Flex without margin hacks**  
  - Parent: `flex h-screen overflow-hidden`.  
  - Sidebar: `w-64 shrink-0` (in flow on desktop).  
  - Main: `flex-1 min-w-0 overflow-hidden` so it shrinks and scrolls inside; no need for `margin-left` or negative margins.

- **Scroll only in main**  
  `main` has `overflow-y-auto`; the rest is `overflow-hidden`. So only the content area scrolls and the viewport never overflows.

- **Mobile drawer**  
  Sidebar is `fixed` only on small screens (drawer). Overlay closes it; no layout shift. On `lg`, sidebar is in flow again.

---

## 3. Global Layout Structure (Mandatory)

```tsx
<div className="flex h-screen overflow-hidden bg-slate-950">
  {/* Mobile overlay – lg:hidden */}
  <div className="lg:hidden fixed ..." onClick={closeDrawer} />

  <aside className="w-64 shrink-0 h-screen ... bg-slate-900 border-r border-white/10 lg:relative ... fixed ...">
    <Sidebar />
  </aside>

  <div className="flex flex-col flex-1 min-w-0 overflow-hidden">
    <header className="h-16 border-b border-white/10 bg-slate-950 px-6 sm:px-8 flex items-center justify-between">
      <Header />
    </header>
    <main className="flex-1 overflow-y-auto p-8">
      <div className="max-w-7xl mx-auto w-full space-y-8">
        {children}
      </div>
    </main>
  </div>
</div>
```

Rules: no `w-screen`, no `100vw`, no margin-left for layout, no absolute for main structure, no half-screen gradients.

---

## 4. Design Tokens (Scalable)

Defined in `src/app/globals.css` and Tailwind `@theme`:

| Token | Usage |
|-------|--------|
| **Background** | `bg-slate-950` (page), `bg-slate-900` (cards), `bg-slate-800` (inputs, active nav) |
| **Borders** | `border-white/10` default, `border-white/20` hover/active |
| **Typography** | `.text-page-title`, `.text-section-title`, `.text-card-title`, `.text-body`, `.text-muted` |
| **Components** | `.card`, `.btn-primary`, `.btn-secondary` |
| **Motion** | `duration-300 ease-in-out`; hover lift `hover:-translate-y-1` |

Suggested next step: move tokens into a shared object (e.g. `designTokens.js`) and reference in Tailwind config and CSS variables for one source of truth.

---

## 5. Typography

| Level | Class | Example |
|-------|--------|--------|
| Page title | `text-page-title` | `text-3xl font-bold tracking-tight text-white` |
| Section title | `text-section-title` | `text-xl font-semibold text-white` |
| Card title | `text-card-title` | `text-lg font-medium text-white` |
| Body | `text-body` | `text-sm text-slate-400` |
| Muted | `text-muted` | `text-sm text-slate-500` |

---

## 6. Card System

Every card:

- `rounded-2xl`
- `bg-slate-900`
- `border border-white/10`
- `shadow-lg`
- `p-6`
- `transition-all duration-300 ease-in-out`
- `hover:-translate-y-1 hover:border-white/20`

Use the `.card` class (or `.glass-card` alias) so all cards stay uniform.

---

## 7. Grid System

- Default: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8`
- Matching: `grid grid-cols-1 lg:grid-cols-3 gap-8`
- Stats (4 items): `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8`

Use `gap-8` and avoid random margins.

---

## 8. Buttons

- **Primary:** `.btn-primary` → gradient, `rounded-xl`, `px-6 py-3`, hover scale and shadow.
- **Secondary:** `.btn-secondary` → outline, same padding and radius.

---

## 9. Responsiveness

- Desktop: sidebar in flow, content in `max-w-7xl`.
- Tablet: grids collapse to 2 or 1 column.
- Mobile: sidebar becomes drawer; hamburger in header; overlay to close; no horizontal scroll.

---

## 10. Files Touched

| File | Role |
|------|------|
| `src/app/layout.tsx` | Body `overflow-x-hidden` |
| `src/app/globals.css` | Tokens, .card, .btn-*, typography, .fade-in |
| `src/app/dashboard/layout.tsx` | Flex layout, overlay, main wrapper, max-w-7xl |
| `src/components/Sidebar.tsx` | bg-slate-900, nav spacing, active/hover |
| `src/components/Header.tsx` | h-16, border, hamburger, actions |
| `src/app/dashboard/page.tsx` | .card, typography, grid gap-8 |
| `src/app/dashboard/matching/page.tsx` | .card, grid, section title, .btn-primary |

Other dashboard pages keep using `.glass-card` (alias of `.card`) so they match the same system without extra edits.
