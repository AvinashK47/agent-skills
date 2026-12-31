# agent-skills

Reusable skills for coding agents, extracted and maintained for frontend motion, UI patterns, and clear technical writing.

## Skills

| Skill | What it covers |
| --- | --- |
| [`flipdot-matrix/`](./flipdot-matrix/SKILL.md) | Zero-dependency Canvas 2D flip-dot (dot-matrix / departure board) displays, scene recipes, and a standalone smoke test (`demo.html`). |
| [`visor-and-wave/`](./visor-and-wave/SKILL.md) | Circular View Transitions theme reveal and a Quake-style drop-down command terminal (`~` / `Ctrl+K`) with tab completion, history, and AI fallback. |
| [`plain-tech-copy/`](./plain-tech-copy/SKILL.md) | Clear, human, jargon-free technical copy for portfolios, case studies, READMEs, and product pages. |

## Usage

Symlink any skill into a project's `.agents/skills/` directory (note: if `.agents/` is tracked in git, copy the folder instead of committing absolute local symlinks):

```bash
ln -s /path/to/agent-skills/plain-tech-copy .agents/skills/plain-tech-copy
ln -s /path/to/agent-skills/flipdot-matrix .agents/skills/flipdot-matrix
ln -s /path/to/agent-skills/visor-and-wave .agents/skills/visor-and-wave
```

Or copy a skill directly:

```bash
cp -r /path/to/agent-skills/plain-tech-copy .agents/skills/plain-tech-copy
```
