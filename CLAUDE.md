# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

There is no build, lint or test tooling. Verify changes by opening `index.html` in a browser and checking widths below 600px, 600–899px, and 900px and up. The site is deployed on Vercel, which serves `index.html` from the repo root.

## Things that are easy to miss in `index.html`

- The one photo is `lilian_hero.jpeg` (hero), referenced from CSS. This replaces the note in `AGENTS.md` about inline base64 placeholders.
- CSS is mobile-first: base styles, then `min-width: 600px` and `min-width: 900px` blocks. The JS repeats the 900px breakpoint in `matchMedia` for the custom cursor, so change both together. The same CSS block sets `body { cursor:none }`.
- Navigation links exist twice: `.nav-links` (desktop) and `.nav-overlay-links` (hamburger menu).
- The marquee item list is written out twice because the animation translates by -50% to loop. Keep both halves identical.
- `.reveal` elements stay invisible until the `IntersectionObserver` adds `.visible`.
- Project card backgrounds are assigned by `nth-child(1..3)`, so a new card needs its own rule. Card descriptions show on hover (desktop) or `:active` (touch).
- The contact form has no `<form>` element or submit handler, and the social pills and "All projects" link point to `#`. None of them work yet.
- Christmas layer (seasonal): the CSS block headed `CHRISTMAS`, the `.xmas` markup (splash dialog, music, snow, Santa), `christmas-jazz.mp3` and their script. Entrance animations and scroll reveals wait for the splash dialog to close.
