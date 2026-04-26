# self-review

A Claude Code skill that runs a structured second-pass review on work Claude just produced — code, marketing copy, plans, configs, or other output.

Triggered by reflexive phrases like "review what you did," "double-check what you wrote," "second pass on this," "critique yourself," "red-team your answer." The skill identifies the work type, runs a universal pre-flight, applies a type-specific checklist, reports Tier A / B / C findings, then offers a fresh Sonnet subagent for a cross-model review.

## Why this exists

When Claude finishes producing something, you often want a second pass before shipping it. There are existing skills for narrow domains:

- `simplify` — code refactor review with auto-fix
- `copy-editing` — multi-sweep marketing copy framework
- `security-review` — security posture of pending diff
- Built-in `/review` — PR-style diff review against `main`

But none of them fill the casual "look it over" reflex across all work types in the current session. `self-review` does that. It's a shallow general-purpose lens that routes to deeper skills when one fits, rather than competing with them.

## Requirements

- Claude Code (the CLI). The skill uses the `Agent` tool with `subagent_type: "Explore"` and `model: "sonnet"` for the cross-model review — these are Claude Code conventions and may not work in other agent harnesses without adaptation.
- The sibling skills referenced in routing rules (`simplify`, `copy-editing`, `security-review`, built-in `/review`) are **separate**. If you don't have one of them, edit the routing rules in SKILL.md to remove or replace that handoff before installing.

## Install

Drop the skill into your Claude Code skills directory:

```
~/.claude/skills/self-review/SKILL.md
```

(On Windows: `%USERPROFILE%\.claude\skills\self-review\SKILL.md`)

Restart Claude Code. Verify with `/skills` — `self-review` should appear.

## Use

Say any of these (or similar reflexive phrasing) immediately after Claude produces output:

- "review what you just did"
- "double-check what you wrote"
- "second pass on this"
- "sanity-check what you produced"
- "critique yourself"
- "red-team your answer"
- "audit what you just did"

The skill runs through six phases:

1. **Identify scope** — what was just produced? Trivial changes get a one-line eyeball; nothing-recent gets a polite "point me at it"; multi-item scope asks once.
2. **Universal pre-flight** — 7 checks across intent alignment, fabrication hunting, scope creep, missing pieces, hostile-critic test, confidence audit, stub sweep.
3. **Type-specific lens** — code / copy / plan / other.
4. **Report findings** — Tier A (blockers) / Tier B (should fix) / Tier C (polish), with a "What's right" section to prevent review-feedback regressions.
5. **Offer fresh-eyes** — optional cross-model review via Sonnet subagent.
6. **Offer to fix** — never auto-applies. Always asks.

### Auto-dispatch the cross-model review

Add an explicit cue to your trigger phrase to skip the offer and dispatch a fresh Sonnet immediately:

- "fresh eyes review"
- "fresh sonnet review"
- "review this with another model"
- "you're biased — get fresh eyes"

### Output format

```
## Self-review: [work type detected]

Scope: [one line]
Verdict: [CLEAN / PARTIAL / NEEDS WORK]

### Tier A — blockers ({n})
- [file:line]: problem statement
  Evidence: ...
  Fix: ...

### Tier B — should fix ({n})
- ...

### Tier C — nice to have ({n})
- ...

### What's right (don't second-guess)
- ...

### Scope declared
Reviewed: ... Not reviewed: ...

Next step (pick one):
  • Get a fresh Sonnet to review independently
  • Apply Tier A fixes
  • Propose Tier B fixes inline
  • Hand off to `copy-editing` for the deep pass
  • Done — I'll handle it from here
```

**Verdict rule:** CLEAN = zero A and zero B. PARTIAL = zero A but ≥1 B. NEEDS WORK = ≥1 A.

## Customizing for your project

For copy work, the universal craft sweep catches generic issues — vague claims, brochure words, weak CTAs, voice drift. But if you have project-specific positioning work (ICP analysis, voice guides, customer research, locked positioning decisions), the universal sweep can't grade against your *specific* standards.

The skill's `## Customizing for your project` section documents the pattern: configure a docs path, add a routing rule that detects when work is for that project, define a project-specific Sweep A in the copy lens, and announce which docs were loaded so the review's authority is clear. Adapt to your stack.

## Design notes

- **Single skill, internal routing.** Splitting by work type would fragment a trigger surface that's fundamentally one phrase.
- **Trigger discipline.** Reflexive phrasing only — must target Claude's *own recent output*. The description constrains this explicitly.
- **Fresh-eyes is opt-in by default.** Auto-dispatching a subagent on every review burns time on quick checks. Offer first; auto only when the trigger phrase asks for it.
- **Never auto-fix.** Even Tier A. Review finds; the user decides. (Use `simplify` if you want auto-fix-on-find for code.)
- **The "What's right" section is non-negotiable.** Without it, review feedback often causes regressions — "fixes" break correct decisions. Naming what's right prevents this.
- **Subagent uses Explore type.** Read-only by design — the fresh-eyes review must not accidentally edit files.
