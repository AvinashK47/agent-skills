# Scene recipes

Every recipe uses the files from `engine-and-painter.md` and the helpers below.

## Rules for scenes

1. **Size from `p.cols` and `p.rows`.** Never assume a board size.
2. **Derive everything from `t`.** Loop with `t % seconds`. Keep state only for games.
3. **Look finished at `t = 3`.** That frame is what reduced motion shows.
4. **Think in silhouettes.** Strokes under 1.2 discs get patchy, and gaps need at least 1 disc.
5. **Use accent once.** It marks the thing that is live.
6. **Move slowly.** Text moves at most 5 discs a second. Small balls can go faster, because a trail suits them.

## Helpers

```ts
// helpers.ts
import type { Painter } from "./engine";

export const clamp = (v: number, min = 0, max = 1) => Math.min(max, Math.max(min, v));
export const lerp = (a: number, b: number, k: number) => a + (b - a) * k;
export const ease = (k: number) => 1 - Math.pow(1 - clamp(k), 3);
/** 0 to 1 progress of `t` between two moments. */
export const during = (t: number, from: number, to: number) => clamp((t - from) / (to - from));

/** A centred box with the given width to height ratio. */
export function stage(p: Painter, aspect = 1) {
  const h = Math.min(p.rows * 0.72, (p.cols * 0.8) / aspect);
  const w = h * aspect;
  return { x: (p.cols - w) / 2, y: (p.rows - h) / 2, w, h };
}

/** The largest whole-number text scale that fits. Letters may be up to twice as tall as wide. */
export function fitText(p: Painter, s: string, maxHeight = p.rows - 4) {
  const sx = Math.max(1, Math.min(Math.floor((p.cols - 2) / p.textWidth(s)), Math.floor(maxHeight / 7)));
  const sy = Math.max(1, Math.min(sx * 2, Math.floor(maxHeight / 7)));
  return { sx, sy };
}
```

## Big word

```ts
import type { Scene } from "./engine";
import { fitText } from "./helpers";

export const word = (s: string): Scene => (p, t) => {
  const { sx, sy } = fitText(p, s);
  p.textCentered(s, Math.floor((p.rows - 7 * sy) / 2), sx, sy);
  p.ball((t * 22) % (p.cols * 1.5), p.rows - 2, 1.5);
};
```

## Animated icons

### Drawn from shapes

Build it in, hold it, then loop. Here a terminal prompt types three characters:

```ts
import type { Scene } from "./engine";
import { stage } from "./helpers";

export const promptIcon: Scene = (p, t) => {
  const { x, y, w, h } = stage(p, 1.5);
  const thick = Math.max(2, h * 0.13);
  p.line(x, y + h * 0.12, x + w * 0.3, y + h * 0.5, thick);
  p.line(x + w * 0.3, y + h * 0.5, x, y + h * 0.88, thick);

  const typed = Math.min(3, Math.floor((t % 4.2) / 0.55));
  const cell = w * 0.13;
  const base = y + h * 0.82;
  for (let i = 0; i < typed; i++) p.rect(x + w * 0.44 + i * cell, base, cell * 0.7, thick * 0.8);
  if (Math.floor(t * 2.2) % 2 === 0) {
    p.accent(() => p.rect(x + w * 0.44 + typed * cell, base, cell, thick * 0.8));
  }
};
```

### From an SVG path

Solid logos work well. Thin outlines do not. Use at least 20 rows.

```ts
import type { Scene } from "./engine";
import { ease, stage } from "./helpers";

/** `d` is the path data of an icon drawn on a square grid, 24 units by default. */
export function svgIcon(d: string, grid = 24): Scene {
  const path = new Path2D(d);
  return (p, t) => {
    const { x, y, w, h } = stage(p);
    p.ctx.save();
    p.ctx.translate(x, y);
    p.ctx.scale(w / grid, h / grid);
    p.ctx.fill(path);
    p.ctx.restore();
    // It is uncovered from the bottom up.
    const hidden = h * (1 - ease(t / 1.2));
    if (hidden > 0.5) p.erase(0, y - 1, p.cols, hidden + 1);
  };
}
```

`Path2D` exists only in browsers, so call `svgIcon` after mounting.

### Meter

`cut` makes holes, which gives an icon inner detail:

```ts
import type { Scene } from "./engine";
import { stage } from "./helpers";

/** `level` is 0 to 1, and is read on every frame. */
export const battery = (level: () => number): Scene => (p) => {
  const { x, y, w, h } = stage(p, 1.9);
  p.rect(x, y, w, h);
  p.rect(x + w, y + h * 0.3, Math.max(2, w * 0.06), h * 0.4);
  p.cut(() => p.rect(x + 2, y + 2, w - 4, h - 4));
  p.accent(() => p.rect(x + 3, y + 3, (w - 6) * level(), h - 6));
};
```

Passing a getter lets outside state change the picture without restarting the scene.

## Interactive boards

### Free: trail, ripples and a ball

No scene code needed:

```ts
mountFlipBoard(canvas, {
  scene: word("HELLO"),
  pitch: (w) => w / 60,
  ripples: true,
  playable: true,
  onStreak: (n) => (counter.textContent = n > 0 ? `${n} in the air` : "Kick the ball"),
});
```

### Cursor game

Return the scene together with its controls. `t` going backwards means the scene restarted, so reset there.

```ts
import type { Scene } from "./engine";
import { clamp, lerp } from "./helpers";

/** Catch the falling ball. The paddle follows the pointer. */
export function createCatch(onScore: (caught: number) => void) {
  let paddle = 0.5;
  let ball = { u: 0.5, v: 0 };
  let caught = 0;
  let lastT = 0;

  const drop = () => {
    ball = { u: lerp(0.1, 0.9, Math.random()), v: 0 };
  };

  const scene: Scene = (p, t) => {
    if (t < lastT) {
      caught = 0;
      drop();
    }
    const dt = Math.min(0.05, Math.max(0, t - lastT));
    lastT = t;

    const half = Math.max(3, p.cols * 0.08);
    const x = clamp(paddle * p.cols, half, p.cols - half);
    ball.v += dt * (0.45 + caught * 0.03);
    if (ball.v >= 1) {
      caught = Math.abs(ball.u * p.cols - x) <= half + 1 ? caught + 1 : 0;
      onScore(caught);
      drop();
    }

    p.text(String(caught), 2, 2);
    p.rect(x - half, p.rows - 2, half * 2, 2);
    p.ball(ball.u * p.cols, ball.v * (p.rows - 4) + 1, Math.max(1.5, p.rows * 0.04));
  };

  return {
    scene,
    /** -0.1 and 0.1 suit the arrow keys. */
    move: (by: number) => (paddle = clamp(paddle + by)),
    moveTo: (u: number) => (paddle = clamp(u)),
  };
}

// Use
const game = createCatch((n) => (status.textContent = `Caught ${n}`));
mountFlipBoard(canvas, { scene: game.scene, pitch: () => 7, onPoint: ({ u }) => game.moveTo(u) });
```

- Positions are fractions of the board, so a resize does not break a game.
- Add keyboard control on a real button or focusable wrapper.
- With reduced motion this game cannot run. Hide it, or show a normal scene and say so.

### Click to aim

Use `onAim` for turn-based games. Decide the result when the click lands, then animate towards it. Reduced motion can then report the same result at once:

```ts
onAim: ({ u, v }) => {
  const result = judge(u, v); // decided now
  if (still) report(result); // no frames will run
  else game.play(result); // the scene calls report() when the animation ends
};
```

## Departure ticker

```ts
import type { Scene } from "./engine";

/** Discs per second. A disc needs 0.2 s to turn, so more than 5 smears the letters. */
const SPEED = 4;

/** `stops` are uppercase. An accent square separates them. */
export function ticker(stops: string[]): Scene {
  const gap = 3; // characters between two stops
  const line = stops.map((s) => s + " ".repeat(gap)).join("");
  const width = line.length * 6;
  const marks: number[] = [];
  let at = 0;
  for (const stop of stops) {
    at += stop.length + gap;
    marks.push((at - gap / 2) * 6 - 2);
  }

  return (p, t) => {
    const y = Math.floor((p.rows - 7) / 2);
    const shift = Math.floor(t * SPEED) % width;
    for (let x = -shift; x < p.cols; x += width) {
      p.text(line, x, y);
      p.accent(() => marks.forEach((m) => p.rect(x + m, y + 2, 3, 3)));
    }
  };
}

mountFlipBoard(canvas, { scene: ticker(["PLATFORM 4", "ON TIME", "MIND THE GAP"]), pitch: () => 5 });
```

Whole-disc steps (`Math.floor`) keep letters sharp. Repeat the message in the canvas label.

## Split-flap change

For a clock or a status word, change the text and let the engine animate it. Only the discs that differ will flip:

```ts
const time = new Intl.DateTimeFormat("en-GB", { hour: "2-digit", minute: "2-digit" });

export const clock: Scene = (p, t) => {
  const now = time.format(new Date());
  const shown = Math.floor(t) % 2 ? now.replace(":", " ") : now;
  const { sx, sy } = fitText(p, shown);
  p.textCentered(shown, Math.floor((p.rows - 7 * sy) / 2), sx, sy);
};
```

## Terminal blocks

### Plain text

For a real terminal, a log or a `<pre>`. Two characters per dot keep the shape close to square:

```ts
import { isLit } from "./font";

export function blockWord(word: string, on = "██", off = "  ") {
  const columns = word.length * 6 - 1;
  return Array.from({ length: 7 }, (_, row) =>
    Array.from({ length: columns }, (_, column) => (isLit(word, row, column) ? on : off))
      .join("")
      .trimEnd()
  ).join("\n");
}

console.log(blockWord("OK"));
```

### Inline dots without a canvas

For a word inside terminal output on a page. The columns light up from left to right:

```ts
import { isLit } from "./font";

export function dotWord(word: string) {
  const columns = word.length * 6 - 1;
  const el = document.createElement("div");
  el.className = "dot-word";
  el.setAttribute("role", "img");
  el.setAttribute("aria-label", word);
  el.style.gridTemplateColumns = `repeat(${columns}, 1fr)`;
  for (let i = 0; i < 7 * columns; i++) {
    const dot = document.createElement("i");
    const column = i % columns;
    if (isLit(word, Math.floor(i / columns), column)) dot.className = "is-lit";
    dot.style.setProperty("--i", String(column));
    el.append(dot);
  }
  return el;
}
```

```css
.dot-word { display: grid; gap: 2px; max-width: 15rem; }
.dot-word i { aspect-ratio: 1; border-radius: 50%; background: var(--disc-off); }
.dot-word .is-lit {
  background: var(--disc-accent);
  animation: dot-in 0.3s ease-out calc(var(--i) * 22ms) backwards;
}
@keyframes dot-in { from { opacity: 0; transform: perspective(300px) rotateX(-90deg); } }
@media (prefers-reduced-motion: reduce) { .dot-word i { animation: none; } }
```

Keep it to about 7 letters. Use a canvas board for anything longer.

### Live status strip

A thin board in a terminal header. It ripples while idle and jumps while working:

```ts
import type { Scene } from "./engine";

export const statusStrip = (busy: () => boolean): Scene => (p, t) => {
  for (let x = 0; x < p.cols; x += 2) {
    const level = busy()
      ? Math.abs(Math.sin(x * 1.7 + t * 5) * Math.sin(x * 0.6 - t * 3.1))
      : 0.28 * (1 + Math.sin(x * 0.22 - t * 2.2));
    const tall = Math.max(1, Math.round(level * p.rows));
    const bar = () => p.rect(x, p.rows - tall, 1, tall);
    if (busy()) p.accent(bar);
    else bar();
  }
};
```

## When it looks wrong

| Problem | Fix |
| --- | --- |
| Moving text is a blur | Lower the speed, and step by whole discs |
| A shape flickers at its edges | Round its position, or make the stroke thicker |
| Text is missing letters | Use uppercase, and add the glyph to `FONT` |
| The scene restarts all the time | The scene function is being recreated on each render |
| The board is blank | The canvas has no CSS height, or the scene is empty at its start |
| Colours are wrong after a theme change | Dispatch `THEME_WAVE_EVENT` after setting the theme |
| It is unreadable on a phone | Use a smaller pitch, or shorter text |
