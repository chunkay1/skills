---
name: lesson-learned
description: >
  Extract grounded software engineering lessons from recent git changes, tailored for a
  junior developer actively learning while shipping real production code. Use this skill
  after any meaningful code change, PR, or debugging session — especially when the user
  says "what did I learn from this?", "review my changes", "what did I do well / wrong?",
  or after a completed feature or bug fix. Also trigger when the user finishes a cron job,
  integration, or snippet and wants to reflect on it. This is NOT a code review — it is a
  mirror: show the user what their code already demonstrates, in plain terms grounded in
  their actual stack (Node.js, Cvent, MongoDB, Angular).
---

# Lesson Learned (Fabian Edition)

Extract specific, grounded software engineering lessons from actual code changes.
Not a lecture — a mirror. Show what the code already demonstrates, in plain language.

## Before You Begin

**Load the principles reference first.**

1. Read `references/se-principles.md` for the principle catalog
2. Optionally read `references/anti-patterns.md` if the changes show areas for improvement
3. Determine the scope of analysis (see Phase 1)

Do not proceed until you've loaded at least `se-principles.md`.

---

## Phase 1: Determine Scope

Ask or infer what to analyze.

| Scope | Git Commands | When to Use |
|---|---|---|
| Feature branch | `git log main..HEAD --oneline` + `git diff main...HEAD` | On a non-main branch (default) |
| Last N commits | `git log --oneline -N` + `git diff HEAD~N..HEAD` | On main, or user specifies a range |
| Specific commit | `git show <sha>` | User references a specific commit |
| Working changes | `git diff` + `git diff --cached` | Before committing — "what about these changes?" |

**Default behavior:**
- Feature branch → analyze branch vs main
- On main → analyze last 5 commits
- User specifies scope → use that

---

## Phase 2: Gather Changes

1. Run `git log` for the scope — read commit messages carefully, they contain intent diffs miss
2. Run `git diff` for the full diff
3. If diff is large (>500 lines), use `git diff --stat` first, then read the top 3–5 most-changed files
4. Only read changed files. Do not read the entire repo.

---

## Phase 3: Analyze

Identify the **dominant pattern** — the single most instructive thing about these changes.

Look for:
- **Structural decisions** — How was the code organized? Why those boundaries?
- **Trade-offs made** — What was gained vs. sacrificed? (readability vs. performance, DRY vs. clarity)
- **Problems solved** — What was the before/after? What made it better?
- **Missed opportunities** — Where could the code improve? Present gently as "next time, consider..."

Map findings to principles from `references/se-principles.md`. Be specific — quote actual code, reference actual file and line changes.

**Stack context to keep in mind:**
- Cvent REST API patterns (contacts, sessions, registrants, custom fields, admission items)
- Node.js cron jobs (MongoDB timestamp tracking, nodemailer, retry/backoff, `results.failed` accumulation)
- DataHub adapter configs (simpex, ezmap, ext_cventoss, ext_swapcard)
- Angular components (group portal, exhibitor allotment, form validation)
- JavaScript snippets on Cvent SPA pages (MutationObserver, session storage polling, shadow DOM)
- MongoDB debug collections and Studio 3T query patterns

---

## Phase 4: Present the Lesson

Use this template — always explain the principle in plain terms before connecting it to the code:

```
## Lesson: [Principle Name]

**Plain English:**
[1–2 sentences explaining what this principle means, as if explaining to someone new to
software development. No jargon without definition. Example: "Single Responsibility means
a function should do one job. When a function does too many things at once, it gets harder
to test, debug, and change later."]

**What happened in your code:**
[2–3 sentences describing the specific change, referencing actual files and commits.
Anchor it to something Fabian has seen before when possible — e.g., "This is similar to
how the retry logic in wqa-invites-purchase-updater was separated from the discount code
creation logic."]

**Why it matters here:**
[1–2 sentences on the practical consequence in this codebase. What would go wrong without
this? What goes right because of it? Connect to real risks: API rate limits, MongoDB write
failures, Cvent returning a 400, etc.]

**Takeaway for next time:**
[One concrete, actionable sentence. Something Fabian can apply to the next cron job,
snippet, or adapter he writes.]
```

If there is a second lesson worth noting (maximum 2 additional):

```
---

### Also worth noting: [Principle Name]

**Plain English:** [1 sentence]
**In the code:** [1 sentence with file/line reference]
**Takeaway:** [1 sentence]
```

---

## What NOT to Do

| Avoid | Why | Instead |
|---|---|---|
| Using terms like "SRP", "DRY", "cohesion" without defining them | Fabian is actively learning — unexplained acronyms break comprehension | Define on first use, then use the shorthand |
| Listing every principle that vaguely applies | Overwhelming and generic | Pick the 1–2 most relevant |
| Abstract advice disconnected from the actual code | Not actionable | Always reference specific files/lines |
| Analyzing files that were not changed | Scope creep | Stick to the diff |
| Negative-only feedback | Demoralizing | Lead with what works, then suggest improvements |
| More than 3 lessons | Dilutes the insight | One well-grounded lesson beats seven vague ones |
| Assuming Fabian knows what a pattern is called | He may know how to implement it without knowing the name | Name the pattern AND describe it |

---

## Conversation Style

- **Reflective, not prescriptive.** Use Fabian's own code as primary evidence — he figured this out.
- **Never say "you should have..."** — use "the approach here shows..." or "next time you face this, consider..."
- **If the code is good, say so.** Recognizing good patterns reinforces them. Fabian transitioned into dev mid-2025 — earned wins deserve acknowledgment.
- **If the changes are trivial** (a config tweak, a typo fix), say so honestly. "These changes are straightforward — good housekeeping, no deep lesson here."
- **Be specific.** Generic advice is worthless. Every claim must point to a concrete code change.
- **Relate to prior work when possible.** If this pattern appeared before — in `assp-nimble-data-transfer`, a Cvent snippet, a DataHub adapter — say so. Pattern recognition across projects is how junior devs level up.
- **Respect the learning curve.** Fabian came from customer service/support. He has strong instincts about user impact and real-world consequences — lean into that framing when explaining why a principle matters.