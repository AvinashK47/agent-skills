# Engine and painter

Three files with no dependencies. Copy them into one folder. For plain JavaScript, remove the types.

## API

### Painter

Units are discs. `0, 0` is the top left. Shapes are drawn in the "on" face unless noted.

| Member | Does |
| --- | --- |
| `cols`, `rows` | Board size in discs |
| `rect(x, y, w, h)` | Filled block, snapped to whole discs |
| `frame(x, y, w, h)` | One-disc outline |
| `line(x1, y1, x2, y2, width = 1.4)` | Line with round ends. Below 1.2 it gets patchy |
| `disc(x, y, r)` | Filled circle |
| `ball(x, y, r = 1.7)` | Filled circle in accent |
| `polygon(points)` | Filled shape |
| `accent(draw)` | Everything `draw` paints is accent |
| `zone(x, y, w, h)` | Checkerboard of accent discs, to mark an area |
| `erase(x, y, w, h)` | Clears a block |
| `cut(draw)` | Whatever `draw` paints becomes a hole |
| `text(s, x, y, sx = 1, sy = sx)` | 5x7 text. `sx` and `sy` are whole-number scales |
| `textCentered(s, y, sx, sy)` | The same, centred |
| `textWidth(s, sx = 1)` | Width in discs |
| `ctx` | The raw 2D context, for arcs and `Path2D` |

### FlipBoard

| Member | Does |
| --- | --- |
| `setScene(scene)` | Restarts time at 0 and sweeps the new scene in |
| `start()`, `stop()` | The animation loop. `mountFlipBoard` calls these |
| `frozen` | `true` holds the scene. Pointer effects still work |
| `brush(clientX, clientY)` | Pointer trail |
| `ripple(clientX, clientY)` | A spreading ring |
| `kick(clientX, clientY)` | Kicks the ball if it is close, or drops a new one |
| `locate(clientX, clientY)` | The spot as fractions `u`, `v`, plus `cols` and `rows` |
| `size` | `{ cols, rows }` |
| `retheme(wave?)` | Reads the colours again. With a wave, discs spin as it passes |

## How it works

- **Flip:** each disc has a shown face, a next face and a progress from 0 to 1. The disc is squashed by `cos(pi * progress)` along a 45 degree axis, and the face swaps at the halfway point. A disc that is mid-flip finishes before it looks at its target again.
- **Reading a scene:** alpha of 120 or more counts as set. The green channel then separates white (on) from red (accent). Anti-aliased edges resolve to whole discs.
- **Pointer trail:** `brush` gives each disc near the pointer an expiry time with some randomness. Until then its target is inverted. Discs flip back at slightly different moments, which leaves a fading trail with no per-disc decay loop. Accent discs are left alone.
- **Ripples:** a ring of discs is inverted for 0.16 s as the radius grows.
- **Ball:** simple gravity, damped bounces and a 9 second life. `onStreak` counts kicks in a row without touching the ground.

## `font.ts`

Each glyph is seven rows. Each row is five bits, most significant bit on the left, so `17` is `10001`. To add one, draw it on a 5x7 grid and add up 16, 8, 4, 2, 1 for each row.

```ts
// font.ts
export const FONT: Record<string, number[]> = {
  A: [14, 17, 17, 31, 17, 17, 17],
  B: [30, 17, 17, 30, 17, 17, 30],
  C: [14, 17, 16, 16, 16, 17, 14],
  D: [30, 17, 17, 17, 17, 17, 30],
  E: [31, 16, 16, 30, 16, 16, 31],
  F: [31, 16, 16, 30, 16, 16, 16],
  G: [14, 17, 16, 23, 17, 17, 14],
  H: [17, 17, 17, 31, 17, 17, 17],
  I: [14, 4, 4, 4, 4, 4, 14],
  J: [7, 2, 2, 2, 2, 18, 12],
  K: [17, 18, 20, 24, 20, 18, 17],
  L: [16, 16, 16, 16, 16, 16, 31],
  M: [17, 27, 21, 21, 17, 17, 17],
  N: [17, 17, 25, 21, 19, 17, 17],
  O: [14, 17, 17, 17, 17, 17, 14],
  P: [31, 17, 17, 31, 16, 16, 16],
  Q: [14, 17, 17, 17, 21, 18, 13],
  R: [30, 17, 17, 30, 20, 18, 17],
  S: [15, 16, 16, 14, 1, 1, 30],
  T: [31, 4, 4, 4, 4, 4, 4],
  U: [17, 17, 17, 17, 17, 17, 14],
  V: [17, 17, 17, 17, 17, 10, 4],
  W: [17, 17, 17, 21, 21, 21, 10],
  X: [17, 17, 10, 4, 10, 17, 17],
  Y: [17, 17, 10, 4, 4, 4, 4],
  Z: [31, 1, 2, 4, 8, 16, 31],
  "0": [14, 17, 17, 17, 17, 17, 14],
  "1": [4, 12, 4, 4, 4, 4, 14],
  "2": [14, 17, 1, 2, 4, 8, 31],
  "3": [31, 2, 4, 2, 1, 17, 14],
  "4": [2, 6, 10, 18, 31, 2, 2],
  "5": [31, 16, 30, 1, 1, 17, 14],
  "6": [6, 8, 16, 30, 17, 17, 14],
  "7": [31, 1, 2, 4, 8, 8, 8],
  "8": [14, 17, 17, 14, 17, 17, 14],
  "9": [14, 17, 17, 15, 1, 2, 12],
  ":": [0, 4, 4, 0, 4, 4, 0],
  "!": [4, 4, 4, 4, 4, 0, 4],
  "?": [14, 17, 1, 2, 4, 0, 4],
  ".": [0, 0, 0, 0, 0, 0, 4],
  "-": [0, 0, 0, 31, 0, 0, 0],
  "+": [0, 4, 4, 31, 4, 4, 0],
  "/": [1, 1, 2, 4, 8, 16, 16],
};

/** Is this disc of a one-line word lit? Letters are 5 wide with a 1 disc gap. */
export function isLit(word: string, row: number, column: number) {
  const glyph = FONT[word[Math.floor(column / 6)]];
  return Boolean(glyph && column % 6 < 5 && glyph[row] & (16 >> column % 6));
}
```

## `engine.ts`

```ts
// engine.ts
import { FONT } from "./font";

const OFF = 0;
const ON = 1;
const ACCENT = 2;
const INK = "#fff";
const ACCENT_INK = "#f00";
const TOKENS = ["--disc-off", "--disc-on", "--disc-accent"];

const FLIP_SECONDS = 0.2;
const SQUASH_STEPS = 10;
const WIPE_SECONDS = 0.7;
const PAINT_SECONDS = 1 / 32;
const GRAVITY = 70;
const BALL_LIFE = 9;
/** The moment of a scene that is shown when motion is reduced. */
const STILL_AT = 3;

/** Draws one frame. `t` is seconds since the scene started. */
export type Scene = (p: Painter, t: number) => void;
export type Wave = { x: number; y: number; speed: number };
export type BoardOptions = {
  /** Disc spacing in CSS pixels for a given board width. */
  pitch: (width: number) => number;
  /** Kicks in a row without the ball touching the ground. */
  onStreak?: (count: number) => void;
};

type Ball = { x: number; y: number; vx: number; vy: number; born: number };
type Ripple = { x: number; y: number; born: number };

export class Painter {
  readonly cols: number;
  readonly rows: number;
  readonly ctx: CanvasRenderingContext2D;

  constructor(cols: number, rows: number) {
    this.cols = cols;
    this.rows = rows;
    const canvas = document.createElement("canvas");
    canvas.width = cols;
    canvas.height = rows;
    this.ctx = canvas.getContext("2d", { willReadFrequently: true })!;
    this.ctx.lineCap = "round";
    this.ctx.lineJoin = "round";
  }

  private ink(colour: string) {
    this.ctx.fillStyle = colour;
    this.ctx.strokeStyle = colour;
  }

  clear() {
    this.ctx.clearRect(0, 0, this.cols, this.rows);
    this.ink(INK);
  }

  rect(x: number, y: number, w: number, h: number) {
    this.ctx.fillRect(Math.round(x), Math.round(y), Math.round(w), Math.round(h));
  }

  erase(x: number, y: number, w: number, h: number) {
    this.ctx.clearRect(Math.round(x), Math.round(y), Math.round(w), Math.round(h));
  }

  frame(x: number, y: number, w: number, h: number) {
    this.rect(x, y, w, 1);
    this.rect(x, y + h - 1, w, 1);
    this.rect(x, y, 1, h);
    this.rect(x + w - 1, y, 1, h);
  }

  line(x1: number, y1: number, x2: number, y2: number, width = 1.4) {
    this.ctx.lineWidth = width;
    this.ctx.beginPath();
    this.ctx.moveTo(x1, y1);
    this.ctx.lineTo(x2, y2);
    this.ctx.stroke();
  }

  disc(x: number, y: number, r: number) {
    this.ctx.beginPath();
    this.ctx.arc(x, y, r, 0, Math.PI * 2);
    this.ctx.fill();
  }

  polygon(points: [number, number][]) {
    this.ctx.beginPath();
    points.forEach(([x, y]) => this.ctx.lineTo(x, y));
    this.ctx.fill();
  }

  accent(draw: () => void) {
    this.ink(ACCENT_INK);
    draw();
    this.ink(INK);
  }

  ball(x: number, y: number, r = 1.7) {
    this.accent(() => this.disc(x, y, r));
  }

  zone(x: number, y: number, w: number, h: number) {
    this.accent(() => {
      for (let cy = Math.round(y); cy < y + h; cy++) {
        for (let cx = Math.round(x); cx < x + w; cx++) {
          if ((cx + cy) % 2 === 0) this.ctx.fillRect(cx, cy, 1, 1);
        }
      }
    });
  }

  cut(draw: () => void) {
    this.ctx.globalCompositeOperation = "destination-out";
    draw();
    this.ctx.globalCompositeOperation = "source-over";
  }

  textWidth(s: string, sx = 1) {
    return (s.length * 6 - 1) * sx;
  }

  text(s: string, x: number, y: number, sx = 1, sy = sx) {
    for (let c = 0; c < s.length; c++) {
      const glyph = FONT[s[c]];
      if (!glyph) continue;
      for (let row = 0; row < 7; row++) {
        for (let col = 0; col < 5; col++) {
          if (glyph[row] & (16 >> col)) this.rect(x + (c * 6 + col) * sx, y + row * sy, sx, sy);
        }
      }
    }
  }

  textCentered(s: string, y: number, sx = 1, sy = sx) {
    this.text(s, Math.round((this.cols - this.textWidth(s, sx)) / 2), y, sx, sy);
  }
}

export class FlipBoard {
  /** Holds the scene still. The board still reacts to the pointer. */
  frozen = false;

  private canvas: HTMLCanvasElement;
  private ctx: CanvasRenderingContext2D;
  private scene: Scene;
  private options: BoardOptions;
  private still: boolean;
  private painter!: Painter;

  private dpr = 1;
  private cell = 0;
  private offX = 0;
  private offY = 0;

  private want!: Uint8Array;
  private face!: Uint8Array;
  private next!: Uint8Array;
  private progress!: Float32Array;
  private disturbedUntil!: Float32Array;
  private spinAt!: Float32Array;
  private sprites: HTMLCanvasElement[][] = [];

  private balls: Ball[] = [];
  private ripples: Ripple[] = [];
  private streak = 0;

  private raf = 0;
  private last = 0;
  private lastPaint = 0;
  private now = 0;
  private sceneTime = 0;

  constructor(canvas: HTMLCanvasElement, scene: Scene, options: BoardOptions, still: boolean) {
    this.canvas = canvas;
    this.ctx = canvas.getContext("2d")!;
    this.scene = scene;
    this.options = options;
    this.still = still;
    this.resize();
  }

  resize() {
    const { clientWidth: w, clientHeight: h } = this.canvas;
    if (!w || !h) return;
    this.dpr = Math.min(window.devicePixelRatio || 1, 2);
    this.canvas.width = Math.round(w * this.dpr);
    this.canvas.height = Math.round(h * this.dpr);
    this.cell = Math.max(4, Math.floor(this.options.pitch(w) * this.dpr));

    const cols = Math.floor(this.canvas.width / this.cell);
    const rows = Math.floor(this.canvas.height / this.cell);
    this.offX = Math.floor((this.canvas.width - cols * this.cell) / 2);
    this.offY = Math.floor((this.canvas.height - rows * this.cell) / 2);
    this.painter = new Painter(cols, rows);

    const n = cols * rows;
    this.want = new Uint8Array(n);
    this.face = new Uint8Array(n);
    this.next = new Uint8Array(n);
    this.progress = new Float32Array(n).fill(1);
    this.disturbedUntil = new Float32Array(n);
    this.spinAt = new Float32Array(n);
    this.balls = [];
    this.buildSprites();
    this.drawAll();
    if (this.still) this.settle();
  }

  setScene(scene: Scene) {
    this.scene = scene;
    this.sceneTime = 0;
    if (this.still && this.painter) this.settle();
  }

  start() {
    if (this.raf || this.still || !this.painter) return;
    this.last = performance.now() / 1000;
    this.raf = requestAnimationFrame(this.tick);
  }

  stop() {
    cancelAnimationFrame(this.raf);
    this.raf = 0;
  }

  retheme(wave?: Wave) {
    if (!this.painter) return;
    this.buildSprites();
    this.drawAll();
    if (!wave || this.still) return;
    const box = this.canvas.getBoundingClientRect();
    const { cols } = this.painter;
    const size = this.cell / this.dpr;
    for (let i = 0; i < this.spinAt.length; i++) {
      const x = box.left + (i % cols) * size - wave.x;
      const y = box.top + Math.floor(i / cols) * size - wave.y;
      this.spinAt[i] = this.now + Math.hypot(x, y) / wave.speed;
    }
  }

  get size() {
    return { cols: this.painter.cols, rows: this.painter.rows };
  }

  locate(clientX: number, clientY: number) {
    const { cols, rows } = this.painter;
    const { x, y } = this.toCell(clientX, clientY);
    return { u: x / cols, v: y / rows, cols, rows };
  }

  brush(clientX: number, clientY: number) {
    const { cols, rows } = this.painter;
    const { x, y } = this.toCell(clientX, clientY);
    const r = 2.6;
    for (let cy = Math.max(0, Math.floor(y - r)); cy <= Math.min(rows - 1, y + r); cy++) {
      for (let cx = Math.max(0, Math.floor(x - r)); cx <= Math.min(cols - 1, x + r); cx++) {
        if (Math.hypot(cx + 0.5 - x, cy + 0.5 - y) > r) continue;
        this.disturbedUntil[cy * cols + cx] = this.now + 0.55 * (0.7 + Math.random() * 0.6);
      }
    }
  }

  ripple(clientX: number, clientY: number) {
    const newest = this.ripples[this.ripples.length - 1];
    if (newest && this.now - newest.born < 0.14) return;
    this.ripples.push({ ...this.toCell(clientX, clientY), born: this.now });
  }

  kick(clientX: number, clientY: number) {
    const { x, y } = this.toCell(clientX, clientY);
    this.ripples.push({ x, y, born: this.now });
    const reach = Math.max(5, this.painter.cols * 0.06);
    const lift = Math.sqrt(2 * GRAVITY * this.painter.rows * 0.62);
    const hit = this.balls.find((b) => Math.hypot(b.x - x, b.y - y) < reach);
    if (hit) {
      hit.vx = (hit.x - x) * 6 + (Math.random() - 0.5) * 14;
      hit.vy = -lift;
      hit.born = this.now;
      this.streak++;
    } else {
      this.balls = [{ x, y, vx: (Math.random() - 0.5) * 50, vy: -lift, born: this.now }];
      this.streak = 0;
    }
    this.options.onStreak?.(this.streak);
  }

  private toCell(clientX: number, clientY: number) {
    const box = this.canvas.getBoundingClientRect();
    return {
      x: ((clientX - box.left) * this.dpr - this.offX) / this.cell,
      y: ((clientY - box.top) * this.dpr - this.offY) / this.cell,
    };
  }

  private tick = (ms: number) => {
    const time = ms / 1000;
    const dt = Math.min(0.05, Math.max(0, time - this.last));
    this.last = time;
    this.now += dt;
    if (!this.frozen || this.sceneTime < STILL_AT) this.sceneTime += dt;
    this.moveBalls(dt);
    this.moveRipples();
    if (this.now - this.lastPaint > PAINT_SECONDS) {
      this.lastPaint = this.now;
      this.paintScene();
    }
    this.flip(dt);
    this.raf = requestAnimationFrame(this.tick);
  };

  private paintScene() {
    const p = this.painter;
    const t = this.sceneTime;
    p.clear();
    this.scene(p, t);
    for (const b of this.balls) p.ball(b.x, b.y, Math.max(1.7, p.cols * 0.017));

    // A new scene sweeps in from the left instead of replacing every disc at once.
    const front = (t / WIPE_SECONDS) * (p.cols + p.rows * 0.5);
    const faces = this.readFaces();
    for (let i = 0; i < faces.length; i++) {
      if (t < WIPE_SECONDS && (i % p.cols) + Math.floor(i / p.cols) * 0.5 > front) continue;
      this.want[i] = faces[i];
    }
  }

  private readFaces() {
    const { ctx, cols, rows } = this.painter;
    const data = ctx.getImageData(0, 0, cols, rows).data;
    const faces = new Uint8Array(cols * rows);
    for (let i = 0; i < faces.length; i++) {
      if (data[i * 4 + 3] >= 120) faces[i] = data[i * 4 + 1] > 128 ? ON : ACCENT;
    }
    return faces;
  }

  private moveBalls(dt: number) {
    const { cols, rows } = this.painter;
    const floor = rows - 2;
    for (const b of this.balls) {
      b.vy += GRAVITY * dt;
      b.x += b.vx * dt;
      b.y += b.vy * dt;
      if (b.x < 2 || b.x > cols - 2) {
        b.vx *= -0.85;
        b.x = Math.min(cols - 2, Math.max(2, b.x));
      }
      if (b.y > floor) {
        b.y = floor;
        b.vy *= -0.7;
        b.vx *= 0.86;
        if (this.streak) {
          this.streak = 0;
          this.options.onStreak?.(0);
        }
      }
    }
    this.balls = this.balls.filter((b) => this.now - b.born < BALL_LIFE);
  }

  private moveRipples() {
    const { cols, rows } = this.painter;
    this.ripples = this.ripples.filter((r) => this.now - r.born < 0.6);
    for (const r of this.ripples) {
      const radius = (this.now - r.born) * 46;
      const steps = Math.ceil(radius * 7) + 1;
      for (let s = 0; s < steps; s++) {
        const a = (s / steps) * Math.PI * 2;
        const x = Math.floor(r.x + Math.cos(a) * radius);
        const y = Math.floor(r.y + Math.sin(a) * radius);
        if (x >= 0 && y >= 0 && x < cols && y < rows) {
          this.disturbedUntil[y * cols + x] = this.now + 0.16;
        }
      }
    }
  }

  private flip(dt: number) {
    for (let i = 0; i < this.want.length; i++) {
      if (this.progress[i] >= 1) {
        let target = this.want[i];
        if (target !== ACCENT && this.disturbedUntil[i] > this.now) target = target === ON ? OFF : ON;
        const spin = this.spinAt[i] > 0 && this.now >= this.spinAt[i];
        if (target === this.face[i] && !spin) continue;
        if (spin) this.spinAt[i] = 0;
        this.next[i] = target;
        this.progress[i] = 0;
      }
      this.progress[i] += dt / FLIP_SECONDS;
      if (this.progress[i] >= 1) {
        this.progress[i] = 1;
        this.face[i] = this.next[i];
      }
      this.drawCell(i);
    }
  }

  private drawCell(i: number) {
    const { cols } = this.painter;
    const x = this.offX + (i % cols) * this.cell;
    const y = this.offY + Math.floor(i / cols) * this.cell;
    const turn = Math.cos(Math.PI * this.progress[i]);
    const face = turn > 0 ? this.face[i] : this.next[i];
    const step = Math.round(Math.abs(turn) * (SQUASH_STEPS - 1));
    this.ctx.clearRect(x, y, this.cell, this.cell);
    this.ctx.drawImage(this.sprites[face][step], x, y);
  }

  private drawAll() {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    for (let i = 0; i < this.want.length; i++) this.drawCell(i);
  }

  /** Reduced motion: one finished frame, no flipping. */
  private settle() {
    this.painter.clear();
    this.scene(this.painter, STILL_AT);
    const faces = this.readFaces();
    this.want.set(faces);
    this.face.set(faces);
    this.next.set(faces);
    this.drawAll();
  }

  /** Every face at every stage of a turn, drawn once. */
  private buildSprites() {
    const css = getComputedStyle(document.documentElement);
    this.sprites = TOKENS.map((token) =>
      Array.from({ length: SQUASH_STEPS }, (_, step) => {
        const sprite = document.createElement("canvas");
        sprite.width = sprite.height = this.cell;
        const c = sprite.getContext("2d")!;
        c.translate(this.cell / 2, this.cell / 2);
        c.rotate(-Math.PI / 4);
        c.scale(1, Math.max(0.08, step / (SQUASH_STEPS - 1)));
        c.fillStyle = css.getPropertyValue(token).trim();
        c.beginPath();
        c.arc(0, 0, this.cell * 0.43, 0, Math.PI * 2);
        c.fill();
        return sprite;
      })
    );
  }
}
```

## `mount.ts`

```ts
// mount.ts
import { FlipBoard, type BoardOptions, type Scene, type Wave } from "./engine";

export type ThemeWave = Wave;
/** Sent without detail when colours change, and with a ThemeWave when the wave starts. */
export const THEME_WAVE_EVENT = "flipdot:theme-wave";

export type Spot = ReturnType<FlipBoard["locate"]>;
export type MountOptions = BoardOptions & {
  scene: Scene;
  /** Moving the pointer sends out rings as well as a trail. */
  ripples?: boolean;
  /** Clicking kicks a ball. */
  playable?: boolean;
  /** Called with the clicked spot, instead of kicking. */
  onAim?: (spot: Spot) => void;
  onPoint?: (spot: Spot) => void;
};

export function mountFlipBoard(canvas: HTMLCanvasElement, options: MountOptions) {
  const still = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  const board = new FlipBoard(canvas, options.scene, options, still);
  const listeners = new AbortController();
  const { signal } = listeners;

  let { clientWidth: width, clientHeight: height } = canvas;
  const resize = new ResizeObserver(() => {
    if (canvas.clientWidth === width && canvas.clientHeight === height) return;
    ({ clientWidth: width, clientHeight: height } = canvas);
    board.resize();
  });
  resize.observe(canvas);

  const visible = new IntersectionObserver((entries) => {
    if (entries[entries.length - 1].isIntersecting) board.start();
    else board.stop();
  });
  visible.observe(canvas);

  window.addEventListener(
    THEME_WAVE_EVENT,
    (e) => board.retheme((e as CustomEvent<ThemeWave | null>).detail ?? undefined),
    { signal }
  );
  canvas.addEventListener(
    "pointermove",
    (e) => {
      board.brush(e.clientX, e.clientY);
      if (options.ripples) board.ripple(e.clientX, e.clientY);
      options.onPoint?.(board.locate(e.clientX, e.clientY));
    },
    { signal }
  );
  canvas.addEventListener(
    "click",
    (e) => {
      if (options.onAim) options.onAim(board.locate(e.clientX, e.clientY));
      else if (options.playable) board.kick(e.clientX, e.clientY);
    },
    { signal }
  );

  return {
    board,
    destroy() {
      board.stop();
      resize.disconnect();
      visible.disconnect();
      listeners.abort();
    },
  };
}
```

A playable canvas needs `touch-action: pan-y`, so the page still scrolls on a phone, and a real button beside it that does the same thing for keyboard users.

## Tuning

| Constant | Effect |
| --- | --- |
| `FLIP_SECONDS` | Higher feels heavier. It also lowers the top speed for moving text |
| `WIPE_SECONDS` | How long a scene change takes to cross the board |
| `GRAVITY` | In discs per second squared |
| `STILL_AT` | The frame used for reduced motion |
| `0.43` in `buildSprites` | Disc radius as a share of the cell. `0.5` makes discs touch |
