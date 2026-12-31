---
name: plain-tech-copy
description: Write clear, human, jargon-free technical copy for portfolios, project case studies, READMEs, and product pages. Use whenever writing or editing user-facing engineering descriptions, step-by-step architecture walkthroughs, feature tables, or project cards so non-specialists immediately understand what was built while senior engineers still see real depth.
---

# Plain-English Technical Copy

Make complex engineering legible in 5 seconds without dumbing it down or sounding like a marketing brochure. Explaining a hard system simply is the real flex; stuffing keywords proves nothing.

## Core Principles
1. **Effect first, mechanism second.** State what problem is solved or what actually happens *before* naming the tool or syscall (e.g., *"Slow code never holds up the website"* over *"async BullMQ worker queue"*).
2. **Explain on first use.** Keep real tech names (`Redis`, `WebSockets`, `pivot_root`, `WebAssembly`), but make each tool's role obvious in plain words in the same sentence.
3. **One idea per line or table cell.** Never cram three unrelated features into one bullet or row just to flex them.
4. **Layer technical depth by surface:**
   - Hero, cards & 1-line summaries: zero raw flags or internal APIs.
   - Step-by-step walkthroughs (2–3 sentences/step): plain sequence of events, max 1–2 recognizable terms per step tied to a visible outcome.
   - Code blocks & repo docs: real flags, structs, and edge cases.
   - AI assistant / hidden prompts: exhaustive technical specs so it can answer deep follow-up questions on demand.
5. **State limits plainly.** Be honest about what the system doesn't do without turning limitations into another jargon dump.

## Banned Patterns
- Resume-speak/hype: *"architected"*, *"robust"*, *"leveraged"*, *"seamless"*, *"cutting-edge"*, *"production-grade"*, *"blazing-fast"*.
- Raw flag/constant soup in prose: listing 3+ ALL_CAPS kernel flags, POSIX signals, or syscalls in one sentence (`SIGINT`, `SIGTERM`, `SIGHUP`, `PR_SET_PDEATHSIG`, `unshare(CLONE_NEWCGROUP)`).
- Acronym stacking: >2 unexplained acronyms in one sentence.
- Vague filler (*"for reliability and scalability"*) instead of the concrete failure prevented.

## Checklist Before Finishing
- Can a non-specialist dev or recruiter understand each project in <10 seconds?
- Does every kept technical term make sense from context without Googling?
- Are raw flags/syscalls confined to code blocks and hidden AI context?
- Does every table row make one clear point?
- Can the author comfortably explain every word left on the page in a live interview?
