# Patterns

No dependencies. For plain JavaScript, remove the types.

## Theme wave

### `theme-wave.ts`

```ts
// theme-wave.ts
export type Wave = { x: number; y: number; speed: number };

/** Sent without detail when the colours change, and with a Wave when the circle starts to grow. */
export const THEME_EVENT = "theme-wave";
const WAVE_MS = 900;

function applyTheme(theme: string) {
  document.documentElement.dataset.theme = theme;
  window.dispatchEvent(new CustomEvent(THEME_EVENT));
}

export function switchTheme(theme: string, x = innerWidth / 2, y = 0) {
  try {
    localStorage.setItem("theme", theme);
  } catch {
    // Storage is blocked. The theme still changes for this visit.
  }
  const still = matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (still || !("startViewTransition" in document)) {
    applyTheme(theme);
    return;
  }

  const transition = document.startViewTransition(() => applyTheme(theme));
  transition.ready
    .then(() => {
      const reach = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y));
      document.documentElement.animate(
        { clipPath: [`circle(0px at ${x}px ${y}px)`, `circle(${reach}px at ${x}px ${y}px)`] },
        { duration: WAVE_MS, easing: "linear", pseudoElement: "::view-transition-new(root)" }
      );
      const detail: Wave = { x, y, speed: reach / (WAVE_MS / 1000) };
      window.dispatchEvent(new CustomEvent(THEME_EVENT, { detail }));
    })
    .catch(() => {}); // The browser skipped the animation. The theme has still changed.
}
```

### CSS

```css
::view-transition-old(root),
::view-transition-new(root) { animation: none; mix-blend-mode: normal; }
::view-transition-new(root) { z-index: 1; }
```

### Button

The centre of the button works for mouse and keyboard. `clientX` is 0 on a keyboard click.

```ts
import { switchTheme } from "./theme-wave";

const button = document.querySelector<HTMLButtonElement>("#theme")!;
button.addEventListener("click", () => {
  const box = button.getBoundingClientRect();
  const next = document.documentElement.dataset.theme === "light" ? "dark" : "light";
  switchTheme(next, box.left + box.width / 2, box.top + box.height / 2);
});
```

### First paint

Inline in `<head>`, before any stylesheet:

```html
<script>
  try {
    document.documentElement.dataset.theme = localStorage.getItem("theme") === "light" ? "light" : "dark";
  } catch {}
</script>
```

### Things that follow the wave

Mark elements with `data-wave`. Each hops as the edge reaches it:

```ts
import { THEME_EVENT, type Wave } from "./theme-wave";

window.addEventListener(THEME_EVENT, (e) => {
  const wave = (e as CustomEvent<Wave | null>).detail;
  if (!wave) return; // Colours changed. Redraw canvases here.
  document.querySelectorAll<HTMLElement>("[data-wave]").forEach((el) => {
    const box = el.getBoundingClientRect();
    if (box.bottom < 0 || box.top > innerHeight) return;
    const distance = Math.hypot(box.left - wave.x, box.top + box.height / 2 - wave.y);
    el.animate(
      { transform: ["none", "translateY(-12px)", "none"] },
      { duration: 480, delay: (distance / wave.speed) * 1000, easing: "ease-out" }
    );
  });
});
```

## Terminal visor

### HTML

```html
<button type="button" id="visor-open" aria-haspopup="dialog">Terminal</button>

<dialog id="visor" class="visor" aria-label="Site terminal">
  <div class="visor-window">
    <header>
      <span data-status role="status">ready</span>
      <button type="button" data-close>Close</button>
    </header>
    <div data-log class="visor-log" role="log" aria-label="Terminal output" tabindex="0">
      <p>Ask anything, or type help.</p>
    </div>
    <form>
      <label for="visor-input">Command or question</label>
      <input id="visor-input" autocomplete="off" autocapitalize="none" autocorrect="off"
        spellcheck="false" enterkeyhint="send" />
    </form>
  </div>
</dialog>
```

The dialog has no padding, so a click whose target is the dialog itself is a click on the backdrop.

### CSS

```css
.visor {
  width: min(960px, 100%);
  max-width: none;
  margin: 0 auto auto;
  padding: 0;
  border: 1px solid currentColor;
  border-top: 0;
  background: var(--paper, #090d0b);
  color: var(--ink, #e6ebe5);
  font: 1rem/1.5 ui-monospace, monospace;
}
.visor[open] { animation: visor-drop 0.35s cubic-bezier(0.22, 1, 0.36, 1); }
.visor::backdrop { background: rgb(0 0 0 / 0.5); }
.visor-window { display: flex; flex-direction: column; height: min(70dvh, 640px); }
.visor header { display: flex; justify-content: space-between; padding: 0.5rem 1rem; }
.visor header button { min-height: 44px; }
.visor-log { flex: 1; overflow-y: auto; overscroll-behavior: contain; padding: 0 1rem; }
.visor-log p { margin: 0 0 0.5rem; white-space: pre-wrap; overflow-wrap: anywhere; }
.visor-log .is-input::before { content: "> "; }
.visor form { display: grid; gap: 0.25rem; padding: 0.75rem 1rem 1rem; }
/* 16px or more, or iOS zooms in when the field gets focus. */
.visor input { min-height: 44px; font: inherit; }
@keyframes visor-drop { from { transform: translateY(-100%); } }
@media (prefers-reduced-motion: reduce) { .visor[open] { animation: none; } }
```

### `shell.ts`

Pure functions, so they are easy to test.

```ts
// shell.ts
export type Command = {
  about: string;
  /** Shown in help, such as "<page>". Without it, the command only runs when typed alone. */
  args?: string;
  /** Values that Tab can complete after the command. */
  options?: string[];
  /** The returned text is printed. */
  run: (arg: string) => string | void | Promise<string | void>;
};
export type Commands = Map<string, Command>;

export function parse(line: string, commands: Commands) {
  const [, word = "", rest = ""] = line.trim().match(/^(\S+)\s*([\s\S]*)$/) ?? [];
  const command = commands.get(word.toLowerCase());
  if (!command || (rest && !command.args)) return null;
  return { command, arg: rest };
}

function sharedStart(words: string[]) {
  let start = words[0] ?? "";
  for (const word of words) while (!word.startsWith(start)) start = start.slice(0, -1);
  return start;
}

/** The line with as much filled in as is certain. Returns it unchanged when nothing fits. */
export function complete(line: string, commands: Commands) {
  if (!line.trim()) return line;
  const space = line.indexOf(" ");
  const head = space < 0 ? "" : line.slice(0, space + 1);
  const typed = line.slice(head.length).toLowerCase();
  const pool = head ? (commands.get(head.trim().toLowerCase())?.options ?? []) : [...commands.keys()];
  const matches = pool.filter((word) => word.startsWith(typed));
  if (!matches.length) return line;
  const takesArgs = !head && matches.length === 1 && commands.get(matches[0])?.args;
  return head + sharedStart(matches) + (takesArgs ? " " : "");
}

export function helpText(commands: Commands) {
  const rows = [...commands].map(([name, { args, about }]) => [args ? `${name} ${args}` : name, about]);
  const width = Math.max(...rows.map(([name]) => name.length)) + 2;
  return rows.map(([name, about]) => name.padEnd(width) + about).join("\n");
}
```

### `ask.ts`

```ts
// ask.ts
export type Turn = { role: "user" | "assistant"; content: string };
export type Ask = (turns: Turn[], show: (text: string) => void, signal: AbortSignal) => Promise<string>;

/** Posts the conversation and shows the plain text reply as it arrives. */
export const askEndpoint =
  (url: string): Ask =>
  async (turns, show, signal) => {
    const res = await fetch(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ messages: turns.slice(-12) }),
      signal,
    });
    if (!res.ok || !res.body) throw new Error(`AI endpoint returned ${res.status}`);
    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let text = "";
    for (;;) {
      const { value, done } = await reader.read();
      text += done ? decoder.decode() : decoder.decode(value, { stream: true });
      show(text);
      if (done) return text;
    }
  };
```

### `visor.ts`

```ts
// visor.ts
import type { Ask, Turn } from "./ask";
import { complete, helpText, parse, type Commands } from "./shell";

export type VisorOptions = {
  commands: Commands;
  /** Gets every line that is not a command. */
  ask?: Ask;
  opener?: HTMLElement | null;
};

const isTyping = (target: EventTarget | null) =>
  target instanceof HTMLElement &&
  (target.isContentEditable || target.matches("input, textarea, select"));

export function mountVisor(dialog: HTMLDialogElement, { commands, ask, opener }: VisorOptions) {
  const field = dialog.querySelector("input")!;
  const log = dialog.querySelector<HTMLElement>("[data-log]")!;
  const status = dialog.querySelector<HTMLElement>("[data-status]")!;
  const listeners = new AbortController();
  const { signal } = listeners;

  const history: string[] = [];
  let back = 0;
  let draft = "";
  let turns: Turn[] = [];
  let request: AbortController | null = null;

  const stop = () => {
    request?.abort();
    request = null;
    status.textContent = "ready";
  };
  const open = () => {
    if (dialog.open) return;
    dialog.showModal();
    field.focus();
  };
  const close = () => dialog.close();
  const toggle = () => (dialog.open ? close() : open());

  const print = (text: string, className = "") => {
    const line = document.createElement("p");
    line.className = className;
    line.textContent = text;
    log.append(line);
    log.scrollTop = log.scrollHeight;
    return line;
  };

  const all: Commands = new Map(commands);
  all.set("help", { about: "this list", run: () => helpText(all) });
  all.set("clear", {
    about: "wipe the screen",
    run: () => {
      log.replaceChildren();
      turns = [];
    },
  });
  all.set("exit", { about: "close", run: close });

  async function askAI(question: string, answer: Ask) {
    const mine = new AbortController();
    request = mine;
    status.textContent = "working";
    const line = print("");
    const next: Turn[] = [...turns, { role: "user", content: question }];
    const show = (text: string) => {
      if (mine.signal.aborted) return;
      line.textContent = text;
      log.scrollTop = log.scrollHeight;
    };
    try {
      const reply = await answer(next, show, mine.signal);
      if (mine.signal.aborted) return;
      if (reply.trim()) turns = [...next, { role: "assistant", content: reply }];
      else show("No answer came back. Try again.");
    } catch (error) {
      if (mine.signal.aborted) return;
      console.error(error);
      print("The AI is not reachable. Type help for commands that still work.");
    }
    stop();
  }

  async function run(raw: string) {
    const line = raw.trim();
    if (!line) return;
    stop();
    history.push(line);
    back = 0;
    draft = "";
    field.value = "";
    print(line, "is-input");

    const found = parse(line, all);
    if (found) {
      try {
        const output = await found.command.run(found.arg);
        if (output) print(output);
      } catch (error) {
        console.error(error);
        print("That command failed.");
      }
    } else if (ask) await askAI(line, ask);
    else print("No such command. Type help.");
  }

  /** 0 is the line being written, 1 the newest command, and so on. */
  function recall(steps: number) {
    const next = Math.min(history.length, Math.max(0, steps));
    if (next === back) return;
    if (back === 0) draft = field.value;
    back = next;
    field.value = back === 0 ? draft : history[history.length - back];
  }

  function onFieldKey(e: KeyboardEvent) {
    if (e.isComposing) return;
    const plain = !e.ctrlKey && !e.metaKey && !e.altKey;
    const selected = field.selectionStart !== field.selectionEnd || !!getSelection()?.toString();
    if (e.key === "Tab" && plain && !e.shiftKey) {
      const filled = complete(field.value, all);
      if (filled === field.value) return;
      field.value = filled;
    } else if (e.key === "ArrowUp" && plain) recall(back + 1);
    else if (e.key === "ArrowDown" && plain) recall(back - 1);
    else if ((e.key === "`" || e.key === "~") && plain && !field.value) close();
    else if (e.key === "c" && e.ctrlKey && request && !selected) stop();
    else return;
    e.preventDefault();
  }

  function onPageKey(e: KeyboardEvent) {
    if (e.defaultPrevented || e.isComposing || e.repeat) return;
    const shortcut = (e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k";
    const tilde =
      (e.key === "`" || e.key === "~") && !e.ctrlKey && !e.metaKey && !e.altKey && !isTyping(e.target);
    if (!shortcut && !tilde) return;
    e.preventDefault();
    toggle();
  }

  window.addEventListener("keydown", onPageKey, { signal });
  field.addEventListener("keydown", onFieldKey, { signal });
  opener?.addEventListener("click", open, { signal });
  dialog.addEventListener("close", stop, { signal });
  dialog.addEventListener(
    "click",
    (e) => {
      if (e.target === dialog || (e.target as Element).closest("[data-close]")) close();
    },
    { signal }
  );
  dialog.querySelector("form")!.addEventListener(
    "submit",
    (e) => {
      e.preventDefault();
      void run(field.value);
    },
    { signal }
  );

  return {
    open,
    close,
    run,
    destroy() {
      stop();
      listeners.abort();
      if (dialog.open) close();
    },
  };
}
```

### Use

```ts
import { askEndpoint } from "./ask";
import type { Commands } from "./shell";
import { switchTheme } from "./theme-wave";
import { mountVisor } from "./visor";

const PAGES: Record<string, string> = { home: "/", work: "/projects", contact: "/contact" };

const commands: Commands = new Map([
  ["whoami", { about: "who made this", run: () => "A backend engineer who likes terminals." }],
  [
    "theme",
    {
      about: "dark or light",
      run: () => switchTheme(document.documentElement.dataset.theme === "light" ? "dark" : "light"),
    },
  ],
  [
    "goto",
    {
      about: "open a page",
      args: "<page>",
      options: Object.keys(PAGES),
      run: (page: string) => {
        if (!Object.hasOwn(PAGES, page)) return `No such page. Try: ${Object.keys(PAGES).join(", ")}`;
        visor.close();
        location.assign(PAGES[page]); // or your router
      },
    },
  ],
]);

const visor = mountVisor(document.querySelector<HTMLDialogElement>("#visor")!, {
  commands,
  ask: askEndpoint("/api/chat"),
  opener: document.querySelector<HTMLElement>("#visor-open"),
});
```

In React, call `mountVisor` in an effect and return `destroy`. Let the visor own the contents of the log, and do not render children into it.

## When it goes wrong

| Problem | Cause |
| --- | --- |
| The page cross-fades and there is no circle | The `::view-transition` CSS is missing |
| The circle shows the old theme | The theme changed after the callback returned |
| The circle starts in the corner | `clientX` from a keyboard click. Use the button's centre |
| `~` does nothing on some layouts | It is a dead key there. Keep `Ctrl+K` and the button |
| Focus is lost after closing | The opener was removed from the page, or `showModal()` was not used |
| A question runs a command | That command has `args`. Give it a less common name |
| The reply arrives all at once | A proxy is buffering. Turn that off for the endpoint |
