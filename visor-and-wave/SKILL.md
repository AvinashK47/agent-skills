---
name: visor-and-wave
description: Build two web interface patterns with no dependencies, in any framework. (1) A theme switch that uncovers the new theme as a growing circle, using the View Transitions API. (2) A Quake-style drop-down command terminal opened with ~ or Ctrl+K, with tab completion, history, built-in commands and an AI fallback. Use when the user asks for a circular theme reveal, theme ripple, dark mode animation, drop-down console, site terminal, command visor or an AI chat that feels like a shell.
---

# Visor and wave

Two separate patterns. Use either one alone. All the code to copy is in `references/patterns.md`.

| Pattern | Files |
| --- | --- |
| Theme wave | `theme-wave.ts`, wave CSS |
| Terminal visor | `shell.ts`, `ask.ts`, `visor.ts`, visor HTML and CSS |

## Theme wave

The browser takes a picture of the old page, the theme changes, and the new page is uncovered by a growing `clip-path` circle.

1. Define both themes as CSS variables on `:root` and `:root[data-theme="light"]`.
2. Add the wave CSS. It turns off the browser's default cross-fade.
3. Call `switchTheme(next, x, y)` with the centre of the button that was pressed.
4. Set the saved theme in a small inline script in `<head>`, so the page never flashes the wrong colours.

Rules:

- **Change the theme synchronously** inside `startViewTransition`. If a framework renders the theme, flush that render in the callback, or keep the theme in an attribute outside the framework.
- **Keep the easing linear** if anything else follows the wave. Followers start after `distance / speed`, which only works at constant speed.
- **Fall back to an instant change** when motion is reduced or the API is missing. The theme must change in every case.
- **Never block on the animation.** `ready` rejects when the browser skips it, so catch that.
- Canvas and WebGL do not read CSS variables again by themselves. Listen for `THEME_EVENT` and redraw.

## Terminal visor

```
key or button -> dialog opens -> line entered -> parse()
                                                  |-- known command -> run here, print
                                                  `-- anything else -> AI, streamed
```

1. Add the HTML and CSS, then call `mountVisor` once, in the browser.
2. Describe commands in a `Map`. `help` and tab completion are built from it.
3. Pass `ask` for the AI fallback, or leave it out for a commands-only shell.
4. Return `destroy` from the framework's cleanup hook.

### Keys

| Key | Does |
| --- | --- |
| `~` or `` ` `` | Opens, unless the visitor is typing in a field. Closes when the line is empty |
| `Ctrl+K`, `Cmd+K` | Opens and closes from anywhere |
| `Esc` | Closes. The native dialog does this |
| `Tab` | Completes. With nothing to complete, moves focus as usual |
| Up, Down | Walks the history, and brings back the unfinished line |
| `Ctrl+C` | Stops an AI answer. With text selected, it still copies |

### Rules

- **Use a native `<dialog>` with `showModal()`.** It traps focus, handles `Esc`, makes the page behind inert and gives focus back on close. Do not rebuild those.
- **Close before you navigate**, so focus is not returned to an element that has gone.
- **Show a visible button** that opens it. Phones have no `~` key, and nobody guesses shortcuts.
- **Never make Tab a trap.** Only cancel it when it completed something.
- **Commands beat AI, but only when they fit.** A command without `args` must be typed alone. So `theme` runs, and "theme ideas for my site?" goes to the AI.
- **Print with `textContent`.** Never put visitor input or AI text in `innerHTML`. If you render Markdown, sanitise it and allow only `http`, `https` and relative links.
- **One answer at a time.** A new line, `clear` or closing aborts the current request.
- **Stay useful offline.** When the AI fails, say so and point to `help`.

### AI endpoint

`ask.ts` expects a `POST` that returns plain text, streamed or whole. On the server:

- Keep the API key there. Never send it to the browser.
- Check roles, and limit the number and length of messages.
- Rate limit by visitor and cap output tokens. This is a public endpoint that spends money.
- Treat every message as untrusted. Put no secrets in the system prompt.
- Pass the request's abort signal on to the provider, so a closed visor stops the bill.

## Before you finish

- [ ] Theme changes with reduced motion on, and in a browser without View Transitions.
- [ ] The wave starts at the button for mouse and keyboard.
- [ ] `~` still types normally in the site's own fields.
- [ ] Closing puts focus back on the button that opened the visor.
- [ ] Everything works from the keyboard, and the open button works on a phone.
- [ ] `<img src=x onerror=alert(1)>` prints as text.
- [ ] Closing during an answer stops the request.
