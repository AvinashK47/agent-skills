---
name: flipdot-matrix
description: Build flip-dot (dot-matrix, flip-disc, departure board) displays for the web with Canvas 2D and no dependencies. Use when the user asks for a flip-dot board, dot-matrix animation or text, scoreboard or departure ticker, dot-art icons, a playable dot board, or a theme switch that ripples through discs. Works with any framework.
---

# Flip-dot matrix

A board is a grid of round discs. Each disc shows one of three faces: off, on or accent. Scenes draw a tiny picture where **one pixel is one disc**, and the engine physically flips whichever discs changed.

## Files

| Read | When |
| --- | --- |
| `references/engine-and-painter.md` | Setting up. Has `font.ts`, `engine.ts` and `mount.ts` to copy, plus the API. |
| `references/scene-recipes.md` | Writing a scene. Has helpers, icons, games, a ticker and terminal blocks. |

## Architecture

```
scene(p, t) -> Painter (1 px = 1 disc) -> wanted faces -> flip physics -> sprites on the visible canvas
```

- **Scene:** `(p: Painter, t: number) => void`. `t` is seconds since the scene started. It redraws the whole picture each time.
- **Painter:** a small offscreen canvas with shape, text and cut-out helpers.
- **FlipBoard:** compares wanted faces with shown faces, animates each flip over 0.2 s and redraws only discs that are turning. It also owns the pointer trail, ripples and the ball.
- **mountFlipBoard:** connects a board to the page: resizing, visibility, reduced motion, theme events and pointer input.

Scenes never touch the visible canvas, the DOM or timers. Keep it that way and every scene works on every board size.

## Set up

1. Copy the three files from `references/engine-and-painter.md`.
2. Add the tokens below.
3. Give the canvas a CSS size, a `role="img"` and an `aria-label` that says what the picture shows.
4. Mount it:

```ts
const { board, destroy } = mountFlipBoard(canvas, { scene, pitch: (w) => (w < 480 ? 6 : 8) });
board.setScene(otherScene); // sweeps in from the left
destroy(); // on unmount
```

In React, Vue or Svelte, mount in the "after render" hook, return `destroy` as the cleanup, and call `setScene` when the scene changes. Keep scene functions stable (module level or memoised), because a new function restarts the scene. Mount in the browser only, never during server rendering.

## Design tokens

Three disc colours, read from `:root`. The defaults are obsidian green, chalk and orange:

```css
:root {
  --paper: #090d0b;
  --ink: #e6ebe5;
  --disc-off: #131b17;
  --disc-on: #e3e9df;
  --disc-accent: #ff7a1f;
}
:root[data-theme="light"] {
  --paper: #f2f6f3;
  --ink: #0e2018;
  --disc-off: #dde5df;
  --disc-on: #12291e;
  --disc-accent: #f0590c;
}
```

For another palette, keep these relationships:

- `--disc-off` sits just off the page colour. The grid should be felt, not read.
- `--disc-on` has strong contrast with both.
- `--disc-accent` is the only saturated colour. Use it for the one thing that is live: the ball, a cursor, the selected item. Text on it is dark.

Pitch is disc spacing in CSS pixels: 5 to 6 for small boards, 7 to 9 for large ones. For a word that fills the width, use `width / columns` instead.

## Performance rules

1. **One large canvas per viewport.** A second small one (a status strip, a footer) is fine. For a list, use one sticky board and call `setScene` as items scroll by.
2. **Pause off-screen.** `mountFlipBoard` does this with an `IntersectionObserver`. Never start a board without it.
3. **Cap pixel ratio at 2** and repaint scenes at about 30 fps. Flips still run on every frame.
4. **Pre-render discs.** Sprites are built once per size and theme. Do not draw arcs per disc per frame.
5. **Do not allocate much in a scene.** Build tables and formatters outside it.

## Canvas or CSS dots?

| Use CSS dots | Use a canvas board |
| --- | --- |
| Meters, gauges, ratings, page indicators | Pictures, scenes, games |
| A short word inside text or a log | Text that scrolls or changes |
| Fewer than about 250 dots | More than that |
| State changes on hover or selection | Continuous motion or pointer physics |

A CSS meter is a row of `<i>` elements with an index:

```css
.meter { display: flex; gap: 4px; }
.meter i { width: 9px; height: 9px; border-radius: 50%; background: var(--disc-off); }
.meter .is-lit {
  background: var(--disc-on);
  transition: background 0.15s calc(var(--i) * 35ms);
}
.is-selected .meter .is-lit { background: var(--disc-accent); }
@media (prefers-reduced-motion: reduce) { .meter i { transition: none; } }
```

Mark the dots `aria-hidden="true"` and put the value in text.

## Reduced motion

With `prefers-reduced-motion: reduce`, a board shows one finished frame and never starts its loop. The frame is the scene at `t = 3`, so **every scene must look complete at 3 seconds**. Changing scene still works, without the sweep.

- Games must resolve a click at once and report the result in text, because no frames will run.
- Put anything a visitor needs in real text too. For changing results, use a `role="status"` element.
- Auto-rotating scenes need a pause button, and must not rotate at all with reduced motion. `board.frozen = true` holds a scene.

## Theme wave

The new theme is uncovered as a growing circle, and each disc spins as the edge reaches it. Both use the same origin and speed, which is what keeps them in step.

```ts
import { THEME_WAVE_EVENT, type ThemeWave } from "./mount";

const WAVE_MS = 900;

function applyTheme(theme: string) {
  document.documentElement.dataset.theme = theme;
  window.dispatchEvent(new CustomEvent(THEME_WAVE_EVENT)); // boards recolour
}

export function switchTheme(theme: string, x = innerWidth / 2, y = 0) {
  const still = matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (still || !("startViewTransition" in document)) return applyTheme(theme);

  const transition = document.startViewTransition(() => applyTheme(theme));
  transition.ready
    .then(() => {
      const reach = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y));
      document.documentElement.animate(
        { clipPath: [`circle(0px at ${x}px ${y}px)`, `circle(${reach}px at ${x}px ${y}px)`] },
        { duration: WAVE_MS, easing: "linear", pseudoElement: "::view-transition-new(root)" }
      );
      const detail: ThemeWave = { x, y, speed: reach / (WAVE_MS / 1000) };
      window.dispatchEvent(new CustomEvent(THEME_WAVE_EVENT, { detail })); // discs spin
    })
    .catch(() => {}); // The browser skipped the animation. The theme has still changed.
}
```

```css
::view-transition-old(root),
::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
::view-transition-new(root) { z-index: 1; }
```

- Keep the easing `linear`. Any other curve drifts away from the discs, which use a constant speed.
- Pass the centre of the toggle button as `x` and `y`.
- Page elements can join in: delay their animation by `distance / speed`.

## Before you finish

- [ ] Every scene is readable at `t = 3`, and at the narrowest and widest board size.
- [ ] Moving text advances at most 5 discs a second. A disc needs 0.2 s to turn, so faster text smears.
- [ ] Every character used exists in `FONT`. Missing ones are left blank. Text is uppercase.
- [ ] One large canvas on screen, and every board pauses off-screen.
- [ ] Reduced motion, both themes, keyboard access and canvas labels all work.
- [ ] Accent marks one thing per scene.
