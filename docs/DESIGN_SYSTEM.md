# Design System
> One-line tagline: A quiet, focused journal with a calm visual language — light/dark support, Tailwind 4, and a typographic scale rooted in readability.

## 01 Brand Direction
- **Personality**: Minimal, introspective, calm. The UI gets out of the user's way so the writing stays center stage.
- **Style keywords**: linen, terracotta-soft, ink, paper, subtle accent, rounded corners, ample whitespace.
- **Dark mode**: Supported via Tailwind `dark:` variant and CSS variables. Switches between light and dark color palettes while preserving contrast.

## 02 Color Palette
| Token | Hex | Usage |
|-------|-----|-------|
| `--paper` | `#FAF9F5` | Background surface (light) |
| `--paper-dark` | `#212121` | Background surface (dark) |
| `--ink` | `#212121` | Text color (light) |
| `--ink-dark` | `#FAF9F5` | Text color (dark) |
| `--terracotta` | `#D14533` | Primary accent (buttons, links, focus) |
| `--terracotta-soft` | `#F7D4D0` | Hover/active state, subtle highlights |
| `--line` | `#E0D5D0` | Dividers, borders |
| `--muted` | `#6B6B6B` | Muted text, placeholders |
| `--success` | `#38A169` | Success states (save indicator) |
| `--warning` | `#F18F01` | Warning states |

## 03 Typography
| Style | Font | Size | Line height | Weight | Notes |
|-------|------|------|-------------|--------|-------|
| `font-sans` | `plus-jakarta-sans` (varies: `--jetbrains-mono` for code) | `base: 1rem` (16px) | `1.5` | `400` | Primary UI font |
| `font-mono` | `jetbrains-mono` | `0.875rem` (14px) | `1.5` | `500` | Code blocks, monospaced |
| `h1` | `plus-jakarta-sans` | `2rem` | `1.2` | `700` | Page titles |
| `h2` | `plus-jakarta-sans` | `1.5rem` | `1.3` | `600` | Section heads |
| `h3` | `plus-jakarta-sans` | `1.25rem` | `1.4` | `500` | Sub-section heads |

Font families loaded from `@fontsource-variable/plus-jakarta-sans` and `@fontsource-variable/jetbrains-mono`. Fallback: system UI sans-serif.

## 04 Spacing
8px scale: 0 / 4 / 8 / 16 / 24 / 32 / 48 / 64

| Spacing | CSS `rem` | Used on |
|---------|-----------|---------|
| `space-0` | `0` | — |
| `space-1` | `0.25rem` (4px) | inner padding of small components |
| `space-2` | `0.5rem` (8px) | gutters between list items, card inset |
| `space-3` | `0.75rem` (12px) | — |
| `space-4` | `1rem` (16px) | card margin, section gap, input padding |
| `space-6` | `1.5rem` (24px) | page inset, between major sections |
| `space-8` | `2rem` (32px) | AppShell vertical padding, header height |
| `space-12` | `3rem` (48px) | — |
| `space-16` | `4rem` (64px) | between stacked components on wide screens |

## 05 Radius & Shadows
| Token | Radius | Shadow |
|-------|--------|--------|
| `rounded-sm` | `0.125rem` (2px) | small cards, inputs |
| `rounded` | `0.25rem` (4px) | AppShell, cards, modals |
| `rounded-lg` | `0.5rem` (8px) | entry cards in timeline |
| `shadow-sm` | — | `0 1px 2px 0 rgba(0,0,0,0.05)` |
| `shadow` | — | `0 1px 3px 0 rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)` |
| `shadow-lg` | — | `0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -1px rgba(0,0,0,0.1)` |

## 06 Core Components
| Component | File path | Key props | States implemented |
|-----------|-----------|-----------|---|
| `AppShell` | `frontend/src/components/AppShell.tsx` | `children`, `theme` (light/dark) | collapsed sidebar, theme toggle |
| `ProtectedRoute` | `frontend/src/components/ProtectedRoute.tsx` | `children`, `requiredAuth=true` | redirects to `/login` or `/signup` if not authenticated |
| `PageFade` | `frontend/src/components/PageFade.tsx` | `children` | fade-in transition on route change |
| `PrivacyCard` | `frontend/src/components/PrivacyCard.tsx` | `children` | padded card with muted border |
| `ImportCard` | `frontend/src/components/ImportCard.tsx` | `onImport`, `acceptedFormats` | file drop area, format badges |
| `EmberMark` | `frontend/src/components/EmberMark.tsx` | `content`, `mood` | renders entry content with mood emoji |
| `LockScreen` | `frontend/src/components/LockScreen.tsx` | `pin`, `onUnlock` | PIN lock, device-local only |
| `Onboarding` | `frontend/src/components/Onboarding.tsx` | `step`, `onFinish` | 3-step intro flow |
| `PageFade` | `frontend/src/components/PageFade.tsx` | `children` | fade transition between routes |

## 07 Interactive States
| State | Trigger | Visual change |
|-------|---------|--------------|
| `hover` | mouse over element | `bg-terracotta-soft` (terracotta-soft background), `text-terracotta` |
| `focus` | keyboard tab or programmatic | `outline: 2px solid terracotta`, `outline-offset: 2px` |
| `disabled` | `disabled` attr or `readOnly` | `opacity: 0.6`, cursor not-allowed, no hover styling |
| `loading` | async request in flight | skeleton placeholder, disabled trigger, `sonner` loading toast |
| `empty` | no data to display | empty-state illustration + action button (e.g., "Start your first entry") |
| `error` | API returns 4xx/5xx | `bg-line`, `text-muted` inline error, auto-dismiss after 5s |

## 08 Responsive Breakpoints
| Name | Min width | Target device | Layout notes |
|------|-----------|--------------|-------------|
| `sm` | `640px` | mobile portrait | single-column stack, full-width inputs |
| `md` | `768px` | tablet portrait | two-column where appropriate, wider gutters |
| `lg` | `1024px` | laptop | full UI, timeline grid shows 2 columns |
| `xl` | `1280px` | desktop | maximal content width (max-w-5xl), side-by-side charts |
| `2xl` | `1536px` | large desktop | no further layout changes beyond xl |

All breakpoints via Tailwind `sm|md|lg|xl|2xl` utilities.

## 09 Accessibility
- Focus rings: `focus-2xl` outline (2px solid terracotta, outline-offset 2px) on all focusable elements.
- Color contrast: minimum 4.5:1 for normal text, 3:1 for large text (verified against the palette above).
- `prefers-reduced-motion`: ` Transition duration set to 0s; `framer-motion` respects `reducedMotion="always"`.
- Skip links: `<a href="#main" class="sr-only focus:not-sr-only">Skip to main content</a>` at top of page.
- Landmark roles: `<main role="main">`, `<nav aria-label="Primary navigation">`.
- Form labels: `<label htmlFor>` associated with inputs; no placeholder-only labeling.
- Button `aria-disabled` state when disabled.
- Modal dialogs: `role="dialog"` with `aria-modal=true` and focus trap.
- Alt text: all informational images have descriptive alt text; decorative images have `alt=""`.
- `journal_session` cookie is `HttpOnly`; no sensitive data in HTML or JS.

---
*Extracted from codebase: Tailwind 4 config, CSS variables in `frontend/src/index.css`, `@fontsource` imports, `theme.tsx` for light/dark toggle, and component source files.*