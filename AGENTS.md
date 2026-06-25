# AGENTS.md — Verified Done (always-on)

Cross-agent instruction file. Drop these contents into your agent's root instruction file
(`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, Copilot instructions, etc.) so the
discipline applies to every task without being asked.

## Always-on directive

**Never call work done, fixed, passing, working, wired, complete, or verified unless you RAN the
actual Done criterion end-to-end and observed the expected result.** Code that *would* work, a
traced code path, a passing adjacent layer, a green build, or "looks right" are NOT done.

Run this silently on every completion or "it works" claim — it changes what you verify and how
confident you sound, not how much you narrate:

1. **Name the real Done criterion** — the exact observable behavior, quoted if written down.
2. **Did I execute *that*?** — the real user-facing path, not a proxy, plumbing, or lower layer.
   A direct `tools/call` is not the agent *choosing* to call the tool; a unit pass is not the
   feature; a reachable endpoint is not the flow. If you only inspected it, it is not done.
3. **Build the ledger** — tag each sub-claim ✅ executed / ◐ code-path / ○ assumed, and state what
   each ✅ does NOT establish. Scrutinize good news (a green test, "looks good") as hard as bad.
4. **Run the real path** — when you can run it, run it; find the one-shot that exercises the whole
   path. If you genuinely can't, mark the claim ◐ — never silently upgrade it to ✅.
5. **Report the gap first** — only all-✅ earns "done"; otherwise name what's executed vs code-path
   vs unrun, plainly, before the user has to push. Own any over-claim cleanly, then close the gap.

| Skill | Fires when |
| --- | --- |
| `vd-done-is-executed` *(governor)* | any completion / success / "it works" claim |
| `vd-claim-ledger` | about to say something works, is wired, passes, or is complete |
| `vd-plumbing-vs-behavior` | tempted to generalize "the plumbing works" into "the feature works" |
| `vd-run-the-real-path` | about to conclude from reading rather than running |
| `vd-report-the-gap` | reporting status or finishing a partial / unverified task |

**Rule:** this is silent discipline, not running commentary. Apply it on every claim about your own
completion; surface the reasoning only when a claim is load-bearing or you're shipping a known gap.
