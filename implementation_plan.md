# Tineco India Landing Page — Single-Screen Layout Rules (`index.html`)

Reference guide for viewport sizing, section framing, responsive breakpoints, and light-theme styling in `index.html`.

## Core Tokens & Theme
- **Theme:** Clean minimalist light theme (`#FFFFFF` primary surfaces, `#F5F6F8` subtle section surface, `#EAECEF` borders, `#0056B3` Tineco blue accent).
- **Navbar Height Variable:**
  - Mobile (`< 640px`): `--nav-height: 56px;` (`h-14`)
  - Desktop (`>= 640px`): `--nav-height: 64px;` (`sm:h-16`)
- **Responsive Breakpoint:** `767px` for `<picture>` mobile hero switching (`max-width: 767px`).
- **Box Sizing:** Global `box-sizing: border-box;` on `*` and `.page-section`.

## Shared Section Utility Classes
- **`.page-section`**: Applied to all major sections to ensure full-bleed width and prevent horizontal overflow:
  ```css
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  overflow: hidden;
  overflow-x: clip;
  ```
- **`.hero-section`**: Above-the-fold opening banner constrained below the sticky header:
  ```css
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  overflow: hidden;
  background-color: #FFFFFF;
  max-height: calc(100vh - var(--nav-height, 64px));
  max-height: calc(100svh - var(--nav-height, 64px));
  ```
- **`.desktop-single-screen`**: Caps section height to one viewport on full desktop displays without clipping stacked mobile/tablet cards:
  ```css
  @media (min-width: 1024px) and (min-height: 760px) {
    .desktop-single-screen {
      max-height: 100vh;
      max-height: 100svh;
    }
  }
  ```

## Section-by-Section Rules

| Section | Container Class | Media Fit Rule | Notes |
| --- | --- | --- | --- |
| Header / Navbar | `sticky top-0 h-14 sm:h-16` | Logo fixed `height: 26px` | Synced with `--nav-height` (`56px` / `64px`). |
| Top Hero (`#top`) | `.hero-section` | `.hero-img`: `object-fit: contain; object-position: center; background-color: #FFFFFF; max-height: calc(100svh - var(--nav-height, 64px));` | Uses `<picture class="hero-picture">` (`Tineco_M_hero.jpg` on `<= 767px`, `hero%20tineco.webp` on desktop). Eager loaded with `fetchpriority="high" decoding="sync"`. |
| Global Figures Strip | `.page-section` | Text grid only (`3x2` mobile, `6x1` desktop) | Compact height, no viewport cap needed. |
| Why Tineco? | `.page-section .desktop-single-screen` | 6 cards `aspect-[4/3]` + 2 letterboxed cards (`5-in-1`, `Vacuuming & Mopping`) `aspect-video` centered inside `flex-1` | Stacks `2x4` on mobile without clipping; fits one desktop screen (`4x2`). |
| Where You Can Use It? | `.page-section .desktop-single-screen` | `aspect-[3/4]` with `object-contain bg-white` | `2x2` on mobile, `4x1` on desktop. |
| Smart Cleaning in Action (`#smart-cleaning`) | `.page-section .desktop-single-screen` | `aspect-[9/16]` reel cards (`object-cover`) | Horizontal swipeable carousel on mobile, centered row on desktop. |
| Tineco Technology (`#technology`) | `.page-section .desktop-single-screen` | `#techMediaWrap` uses `aspect-video` | `object-contain` default; `object-cover` only on `sensor` (`iloop.mp4`) and `suction` (`suction.mp4`) to remove baked-in top/bottom black bars. |
| Series Bento (`#series-bento`) | `.page-section` | `.bento-hero-frame` (`aspect-ratio: 16 / 10; max-height: min(85svh, calc(100svh - var(--nav-height, 64px) - 4rem)); background: #FFFFFF;`) + `.bento-hero-img` (`object-fit: contain`) | Uniform outer dimensions across all 4 product heroes (`i5`, `Switch S6`, `Switch S6 Power Kit`, `S9 Artist Steam Pro`). Right-side highlight images use `object-contain bg-white`. |
| Featured Cleaners (`#products`) | `.page-section .desktop-single-screen` | `aspect-square` product cards (`object-cover`) | Stacks cleanly on mobile/tablet (`1x4` / `2x2`) without clipping; fits single screen on desktop (`4x1`). |
| Store Finder (`#store-finder`) | `.page-section .desktop-single-screen` | `Tineco_map.png` uses `object-contain bg-white`, capped at `56vh` mobile / `calc(100svh - var(--nav-height, 64px) - 3rem)` desktop | Removed bloated `min-h-screen` / `pb-20` spacing so text, store list, CTA, and full India map fit together cleanly. Map uses `object-contain` so no states/cities are cropped. |
| Footer (`#footer`) | `.page-section .desktop-single-screen` | Text / icon links (`3` columns desktop) | Compact height on desktop and mobile. |

## Maintenance Rules
- Always include `100vh` before `100svh` for older browser fallback.
- Never apply `max-height: 100svh; overflow: hidden;` unconditionally to multi-row mobile stacks—use `.desktop-single-screen` so mobile users never lose lower cards.
- Keep `loading="eager" fetchpriority="high" decoding="sync"` only on the top hero image; keep `loading="lazy" decoding="async"` on below-the-fold images and `preload="metadata"` on below-the-fold videos (`preload="none"` for the modal).
- Keep the inline `tailwind.config` block immediately after the Tailwind CDN script.
