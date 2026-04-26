---
name: self-review
description: "Second pass on work Claude just produced in this session — code, copy, plans, configs, or other output. Trigger ONLY on phrases that target Claude's own recent output: 'review what you did,' 'review your own work,' 'double-check what you wrote,' 'second pass on this,' 'sanity-check what you produced,' 'critique yourself,' 'red-team your answer,' 'sense-check your work,' 'audit what you just did,' or similar reflexive phrasing immediately after Claude generates code/copy/a plan. Do NOT fire on bare 'are you sure' or 'look at this' when the subject is a third-party question, library, or external claim. Identifies the work type, runs a universal pre-flight, applies a type-specific checklist (code / copy / plan / other), reports Tier A/B/C findings, then offers a fresh Sonnet subagent for cross-model review. Defers to deeper domain skills when fitting — `copy-editing` for marketing copy sweeps, `simplify` for changed-code refactor review, `security-review` for security-sensitive code — rather than duplicating them."
---

# self-review

Zero cheerleading. Zero "great work overall." Find what's wrong, say it, move on. The user just watched the work happen — don't restate it.

This skill is a **shallow general-purpose lens**. When a deeper skill fits the work, hand off rather than duplicate. The handoff rules are explicit below.

---

## Phase 1 — Identify scope

Build the review target, in this order. If any step exits, stop the pipeline there.

1. **Re-read the user's last substantive request verbatim.** That is the *intent*. Don't paraphrase from memory — re-read.
2. **Inventory what was produced since that request.** Check tool-call history this session for file edits; check assistant text output; check plan files written; check configs emitted. If a git repo is present, `git diff` and `git status` are authoritative for files. Cap the inventory at the most recent ~2000 lines to keep cost bounded.
3. **Multi-item check.** If the inventory contains multiple distinct work items (code AND a doc, or code in two unrelated files), list them and ask once: "Reviewing all of [X, Y]? Or just [most recent]?" Default to most-recent if the user replies briefly.
4. **Trivial-change guard.** If the entire scope is a single-line edit, whitespace/formatting only, a pure rename, or ≤3 lines of prose changed: skip the full pipeline. Emit a one-line eyeball check and exit:
   > "Trivial change, eyeballed it: [looks correct / found one issue: …]."
   Do NOT grind a 7-item pre-flight on a typo fix. Don't fabricate findings to look thorough.
5. **Nothing-recent guard.** If the session has no edits and no substantive output: say once "I don't see recent work to review in this session — point me at a specific file or earlier turn?" and stop.
6. **Ambiguous-type guard.** If the work could plausibly be classified more than one way (e.g., a markdown file that's half-spec, half-marketing-copy), ask once which lens to apply. Don't guess.

---

## Phase 2 — Universal pre-flight

Always runs first when Phase 1 didn't exit. Seven checks, in priority order.

1. **Intent alignment.** Does the work map to the user's verbatim request from Phase 1? Flag any drift.
2. **Fabrication hunt.** Invented filenames, made-up function signatures, hallucinated URLs, fake citations, plausible-but-wrong syntax. Anything not directly read in this session is suspect.
3. **Scope creep.** Additions beyond the ask. Cleanups, refactors, "while I was in there" — surface them.
4. **Missing pieces.** Requested behavior not yet implemented, edge cases mentioned but not handled, sections skipped.
5. **Critic test.** What would the harshest reasonable reviewer say in one sentence? Write that critique. Then check whether the work survives it.
6. **Confidence audit.** Which parts were verified vs guessed at? Mark guesses explicitly.
7. **Stub sweep.** "TODO", "placeholder", "FIXME", "INSERT", "TBD" — flag anything left incomplete.

---

## Phase 3 — Classify and apply type lens

Pick: **code / copy / plan / other**. Then apply routing before the lens runs.

### Routing rules (apply BEFORE running an in-skill lens)

- **Code with security surface** — auth, secrets/keys, network input parsing, crypto, file/path handling, SQL or shell construction, PII handling → offer handoff: "This touches [auth/crypto/etc]. Run `security-review` first?" Wait for answer. If yes, hand off and skip the in-skill code lens. If no, proceed with the in-skill code lens but flag the security surface in the report.
- **Code, general** → run in-skill code lens. After the report, optionally mention: "Want `simplify` for an auto-fix-on-find pass instead?"
- **Copywriting** → run in-skill copy lens. If you've configured project context docs (see §Customizing for your project), load them first. After the report, offer the deeper `copy-editing` 7-sweep handoff.
- **Plans / strategy docs** → run in-skill plan lens.
- **Other** (configs, JSON, schedule output, prompts, misc) → run universal pre-flight only. Open the report with: "No specialized lens for this work type — universal pre-flight only. For deeper review, point me at what specifically to check."

### Mixed output

For features that produced multiple work types (code + doc), run lenses sequentially and label sections in the report (`### Code findings`, `### Doc findings`).

### Disambiguation from sibling skills

- Built-in `/review` is for diffs against `main` / PR scope. `self-review` is for output produced in *this session*. They don't compete — different triggers.
- `security-review` is for the pending diff's security posture. `self-review` *calls it* explicitly when code has security surface.
- `simplify` auto-applies fixes. `self-review` reports + offers fixes. Mention `simplify` to the user when in-session refactor edits would benefit from auto-application.

---

## Customizing for your project (optional)

If you have project-specific context docs — positioning brief, ICP / persona docs, voice guide, customer research, locked positioning decisions, banned phrases — you can extend the copy lens with a project-aware sweep that grades copy against your specific standards instead of generic best-practices.

The pattern:

1. **Configure a docs path.** Pick a folder where your project's foundational/brand docs live. Common shapes:
   - A single `product-marketing-context.md` file (the convention many marketing skills use)
   - A folder of structured docs (positioning, persona, voice, research, offer brief)
   - A dedicated workspace folder per project

2. **Add a routing rule above.** Detect when work is for this project (path-based: file under `PROJECT_PATH/`; content-based: mentions brand name, persona names, project-specific terms). When detected, load relevant docs.

3. **Define a Sweep A in the copy lens** below, with checks that reference your specific docs. Examples of useful checks:
   - **Positioning mapping** — does this asset map to a core message or pillar from your positioning?
   - **Voice register** — does it match the voice your guide specifies (formal/casual, expert/peer, etc.)?
   - **Language sourcing** — is each claim pulled from customer research, or invented?
   - **Locked-fact compliance** — do specific numbers, dates, product specs, prices match your locked decisions?
   - **Banned phrases** — scan for any phrase your guide bans.
   - **Persona voice-check** — pick a named persona; would they actually open / click / read this?

4. **Read order.** Don't load all your docs at once unless asked. Load the smallest, highest-signal one first (typically the "current state" or "core positioning" doc). Load others on-demand by what's being checked.

5. **Tell the user what you loaded.** Always announce which docs were loaded so the review's authority is clear.

A worked example skeleton — replace placeholders with your own:

```markdown
## Project context: [PROJECT_NAME]

Path: [PATH/TO/YOUR/DOCS/]

Read order:
1. Always: [project_state.md], [brand_principles.md]
2. For voice/tone review: [persona_voice_guide.md]
3. For claim/language review: [customer_research.md]
4. For positioning compliance: [offer_brief.md]

Hard rules pulled from these docs (memorize):
- Voice register: [your register]
- Banned phrases: [phrase 1], [phrase 2]
- Locked facts: [price, guarantee, product specs, etc.]
```

---

## Type-specific checklists

### Code lens

1. Verify the change actually compiles / type-checks / runs — re-read imports and call sites you touched.
2. Check error paths exist for every `await`, network call, file read, parse. Default behavior on failure must be intentional, not "throws and crashes."
3. Confirm no secrets, API keys, hardcoded paths, or `localhost:` URLs leaked into committed code.
4. Verify edge cases: empty input, single-element input, off-by-one bounds, null/undefined, concurrent writes, very large input.
5. Check you didn't reinvent something that exists — search the function name and one synonym before declaring it new.
6. Verify tests cover the changed branch, not just that they pass green.
7. Check for accidentally broadened types (`any`, `unknown`), swallowed errors (`except: pass`, empty `.catch()`), or commented-out code.
8. Confirm the change is scoped to what was asked. Flag any extra edits.
9. Re-check the diff against the original ask: anything un-addressed? Anything un-asked-for?

### Copywriting lens

If you've configured project context docs, run **Sweep A (project-specific)** first per the §Customizing for your project section. Then run **Sweep B (universal craft)** below. If no project docs, skip straight to Sweep B.

#### Sweep B — Universal copy craft

1. Headline maps to the audience's actual problem in their words — not a feature, not a category claim.
2. Every claim has a number, a name, a quote, or a guarantee attached. Strip ones that don't.
3. Read aloud (in your head). Flag any sentence you stumbled on or any brochure word ("seamless," "robust," "leverage," "unlock").
4. CTA is specific, singular, reachable from the section's scroll position.
5. The "so what" is answered after every feature mention. Stopping at the feature is a draft.
6. Voice consistency — pick three random sentences; same writer?
7. Copy-specific proof check (extends universal item 2): testimonial names, customer counts, "as seen in" logos, named case studies. Mark numbers as placeholders if you wrote them.
8. **For deep polish, offer the `copy-editing` 7-sweep handoff — note whether project docs are still loaded in context for it.**

### Plan / strategy doc lens

1. First paragraph survives a stranger reading it cold — states goal, constraint, success criterion.
2. Each step has an owner, a checkable output, a way to know it failed. Vague verbs ("explore," "consider") are Tier B.
3. Dependencies ordered correctly — if step 4 needs step 2's output, that's explicit.
4. Hidden assumptions surfaced as risks, not facts ("assuming the API supports X").
5. Scope: what's deliberately *not* in this plan? If that section doesn't exist, write it.
6. Failure modes handled, not just happy path. What happens when step 3 returns 0 results?
7. Estimates and numbers spot-checked. "20 minutes" actually 20 minutes, or "20 if everything I haven't checked also works"?

### Other (configs, JSON, schedule output, prompts, misc)

Run universal pre-flight only. Open the report with: "No specialized lens for this work type — universal pre-flight only. For deeper review, point me at what specifically to check."

---

## Phase 4 — Report findings

Use this exact format:

```
## Self-review: [work type detected]

Scope: [one line — what was reviewed]
Verdict: [CLEAN / PARTIAL / NEEDS WORK]

### Tier A — blockers ({n})
- [file:line or section]: [one-line problem statement]
  Evidence: [quote / line of code / specific sentence]
  Fix: [one-line proposed fix, or "needs your call"]

### Tier B — should fix ({n})
- [same shape]

### Tier C — nice to have ({n})
- [same shape, often style/taste]

### What's right (don't second-guess)
- [2-4 bullets — what worked]

### Scope declared
Reviewed: [list]. Not reviewed: [list, with reason].

Next step (pick one):
  • Get a fresh Sonnet to review independently
  • Apply Tier A fixes
  • Propose Tier B fixes inline
  • [copy reviews only] Hand off to `copy-editing` for the 7-sweep deep pass
  • Done — I'll handle it from here
```

**Verdict decision rule:**
- **CLEAN** = zero Tier A, zero Tier B. (Tier C may exist; doesn't downgrade.)
- **PARTIAL** = zero Tier A, ≥1 Tier B.
- **NEEDS WORK** = ≥1 Tier A.

Tier C never affects the verdict — it's noise floor.

The "What's right" section is non-negotiable. It prevents the regression loop where review feedback breaks correct decisions.

---

## Phase 5 — Offer fresh-eyes (AFTER report, not before)

Once the user has seen the in-context findings, append the offer at the end of the report (the "Next step" line above includes it).

**Auto-dispatch without asking** ONLY when the user's original trigger phrase contained an explicit cue:
- "fresh eyes"
- "fresh sonnet"
- "another model"
- "you're biased"
- "feed into sonnet"
- "cross-model"

In every other case, wait for the user to pick "Get a fresh Sonnet" before dispatching.

### Subagent dispatch

Use the `Agent` tool with:
- `subagent_type: "Explore"` (read-only by design — review must not accidentally edit files)
- `model: "sonnet"` (the cross-model point — never use opus here, defeats the purpose)

Pass this prompt template:

```
You are a fresh reviewer. The session below produced [WORK_TYPE]. You have NOT
seen the prior conversation — that is intentional. Your job is to spot what the
original author missed because they were anchored to their own approach.

WORK PRODUCED:
{verbatim output — file diffs for code, full text for copy, full doc for plans}

ORIGINAL INTENT (one paragraph from the user's request):
{paraphrased ask}

YOUR TASK:
1. First read: does this actually solve the stated intent? Yes / No / Partial.
2. List concrete issues using these tiers:
   Tier A — broken or wrong (bug, factual error, contradicts intent, fabricated claim)
   Tier B — should fix before shipping (weak section, missing piece, scope creep)
   Tier C — taste / polish (reasonable disagreement, style preference)
3. List what the original author got RIGHT and shouldn't second-guess (prevents
   review-feedback regressions where "fixes" break correct behavior).
4. One paragraph: what would a hostile reviewer say?

Be terse. No preamble. No "great work overall." Findings only.
```

### Merging fresh-eyes results

When the subagent returns:
- Append new findings to the existing tier list, tagged `[FE]`.
- If fresh-eyes contradicts the in-context pass on the same issue, surface BOTH verdicts ("In-context: Tier B / FE: Tier A"). Don't silently pick.
- Re-evaluate the verdict using the merged tier counts.

---

## Phase 6 — Offer to fix

After the report and the optional fresh-eyes round:

- **Tier A blockers found:** Ask "Want me to apply Tier A fixes?" Wait for confirmation. Never auto-apply.
- **Tier B issues:** Propose inline only when the user asks for B fixes specifically.
- **Tier C:** For the user's eyes only. Don't offer to fix unless explicitly requested.

If the user declines all fixes, the review is done. Don't re-pitch.

---

## Anti-patterns — DO NOT do these

1. **Don't restate what the work does.** The user just watched it happen. No "this code adds a function that…"
2. **Don't add hypothetical-future TODOs.** "Consider caching later" is not a finding. Findings are about what's wrong now.
3. **Don't cheerlead.** No "overall this is solid." No "great approach." Tier list and move on.
4. **Don't auto-fix without confirmation** — even Tier A. Review finds, doesn't patch.
5. **Don't duplicate domain skills.** When `copy-editing` / `simplify` / `security-review` is the right tool, hand off. Be honest about being the shallow lens.
6. **Don't fabricate findings.** If the universal pass is clean, say so in one line. Inventing Tier C polish to look thorough is the worst failure mode for a review skill.
7. **Don't grow scope.** Out-of-scope observations get a one-line mention, not a full investigation.
8. **Don't run on trivial changes.** The Phase 1 trivial-change guard exists for a reason. A typo fix gets one line.

---

## When NOT to fire (trigger discipline)

The skill description constrains triggers to *reflexive phrasing about Claude's own recent output*. Do NOT fire when:

- "Are you sure the [external API/library/fact] supports X?" → user is asking about a third party, not your work.
- "Look at this file" / "what do you think of this" → ambient curiosity, not a review request.
- The user is mid-task and hasn't received output yet.

When in doubt, check whether there is recent assistant output that could plausibly be the review target. If not, don't fire.
