# Verified Done

**An always-on skill pack that stops AI coding agents from claiming work is "done" when it isn't.**

The failure it fixes: an agent reads the code that *would* run, or runs an *adjacent* path, and reports the feature as complete — without ever executing the real Done criterion. The tell sounds like *"skills-wired and persona-wired are both code-path claims I didn't execute."*

These five skills make the agent prove completion by **execution**, grade its own evidence, and report gaps before being pushed.

## The pack

| Skill | What it enforces |
| --- | --- |
| `vd-done-is-executed` *(governor)* | "Done/fixed/passing/working" means you **ran the real Done criterion and saw the result** — not traced the code, not passed an adjacent layer. |
| `vd-claim-ledger` | Every claim tagged ✅ executed / ◐ code-path / ○ assumed, plus what each piece of evidence does **not** establish. Only all-✅ is done. |
| `vd-plumbing-vs-behavior` | A passing lower layer or direct call ≠ the user-facing behavior. A direct `tools/call` is not the agent *choosing* to call the tool. |
| `vd-run-the-real-path` | When you can run it, run it. "Looks right" is a smell to verify, not a conclusion. Find the one-shot that exercises the whole path. |
| `vd-report-the-gap` | Name unverified parts plainly, first. Scrutinize good news as hard as bad. Ban completion words over unrun work. |

Each is a portable `SKILL.md` (YAML frontmatter + markdown) — the de-facto format read by Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI, and Codex. They auto-activate whenever you're about to claim something works.

## Why always-on

Over-claiming completion isn't a task you opt into checking — it's a reflex that fires on every "it works." So these are tagged `always-on` and registered as a standing directive: silent internal discipline that changes *what the agent verifies and how confident it sounds*, not extra narration.

## Install

### Any SKILL.md-aware agent (manual)

Copy `skills/vd-*` into your agent's skills directory:

| Agent | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills-cursor/` |
| Copilot / Gemini / other | the skills dir per its docs, or point its context loader at `skills/` |

[`AGENTS.md`](./AGENTS.md) is the cross-agent always-on directive — drop its contents into your agent's root instruction file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`) to make the discipline fire everywhere.

### One command

```bash
./install.sh            # Claude Code (default)
./install.sh all        # Claude + Codex + Cursor
./install.sh codex      # a single target
```

Copies the skills into each agent's skills dir and registers the always-on block in its root instruction file (where one exists). Idempotent — safe to re-run after `git pull`. Uninstall: `./install.sh --uninstall [target ...]`.

## License

MIT — see [LICENSE](./LICENSE).
