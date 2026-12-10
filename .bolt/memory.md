# Project memory

## Product intent & audience

- Single-page marketing/landing site for "KV" — a freight/logistics company ("we move freight, we own the outcome").
- Built as one self-contained `index.html`; no real brands, logos, or people; nav has only About and Services.
- Showpiece sections: hero with 3D dotted globe, pinned stats section, scroll-scrubbed video services section.

## Brand personality & voice

- Bold, industrial, confident; uppercase display headlines ("EVERY LEG OF THE ROUTE", "WE MOVE FREIGHT. WE OWN THE OUTCOME.").
- Freight/ports theme: Rotterdam, Lagos, Santos pins, route arcs, KM/H speed readout.

## Visual design & UX direction

- Palette: cobalt blue (rgba(47,99,255,·)) + near-black ink (#111) on white; monochrome with cobalt accents.
- Signature effects: stepped glitch reveals (`steps(14, end)` Web Animations, 900ms, cobalt + ink ghost text-shadows), fade-ups (cubic-bezier(.2,.7,.2,1), `fill: backwards`), staggered hero load timeline with a 4s failsafe (`.anim-done`).
- Hero: dotted globe (3,760 embedded land dots, ~32KB) on the right, rotating slowly; pins/arcs draw in; pinned hero on scroll with curved cobalt horizon glow rising from bottom.
- Stats: pinned left (photo + headline), scrolling right column of five stats with count-ups and hairline draws.
- Services: rAF-scrubbed video clip (seek with 0.2 easing toward target, re-seek on `seeked`); giant letters slide behind truck (container/cab masking); cards enter from right with `background-clip: text` gradient sweep (white → cobalt → transparent, `s` clamped scroll function); KM/H readout from scroll speed; settled flag `--ph=1` at q ≥ 0.94.
- One global requestAnimationFrame loop drives all scroll mappings; full reversibility (scrubbing back reverses everything).
- Responsive: `m-port` (portrait/tablet stacked, globe below copy at 1.25×vw, masked fade), `m-land` (short landscape, floored copy unit), tested at 320×568 through 1440×900; nothing hidden/overlapping/no sideways scroll.
- Accessibility: `prefers-reduced-motion` disables entrances/count-ups/globe rotation but keeps direct scroll mappings; `?rec=1` recorder mode with deterministic 11s path via `window.__recTime`.

## Decisions, constraints & rationale

- Globe dot data precomputed from world-atlas topology (topojson arcs — needed fixing since arcs are indices, not coords) and embedded in the HTML.
- Scroll-driven effects are direct scroll mappings (not time-based) so they survive reduced-motion and reversal.
- Glitch-out on scroll only activates after hero reveal completes; `.ent` class removed on animation finish to keep elements visible.

## Open questions & assumptions

- Visual result (video scrubbing, globe rendering) not yet confirmed in preview — user should verify.
- Underlying spec sections 1–8 referenced in the request but not shown in this turn; page copy/other details inferred from section 9–12 excerpts.