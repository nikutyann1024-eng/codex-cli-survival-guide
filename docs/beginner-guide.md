# Codex Beginner's Guide — Practical Workflow

The 7 mistakes 90% of Codex beginners make, plus the 15 high-leverage techniques that separate productive users from frustrated ones.

## Mindset shift

Codex isn't smarter autocomplete. It's a **task-level AI Coding Agent** that reads your project, decomposes tasks, makes changes, and reviews itself. Using it like Copilot wastes 80% of what it's actually good at.

The first principle: **AI coding's core isn't generation — it's understanding.** If context is thin, the AI guesses. Once it guesses, output drifts.

## The 7 mistakes

### 1. Treating Codex like a chatbot

❌ `Build me a blog system.` — no stack, no architecture, no data source.

✅ Full task spec: framework, goal, constraints, files it must not touch.

### 2. No context

❌ `Why is this component throwing an error?`

✅ Hand over: error log, framework, related files, expected behavior, actual behavior, recent changes.

### 3. Asking for everything at once

❌ `Build me a SaaS.`

✅ Have it decompose first. List a plan per phase before any code.

### 4. Asking the AI to "just fix the bug"

❌ `Fix this bug.` → AI guesses, broad changes, drive-by refactors.

✅
```
Do NOT fix the bug yet.

First:
1. Identify root cause
2. Explain why
3. List possible fixes
4. Compare tradeoffs
5. Recommend smallest safe fix
```

**Real wreck story:** I asked Codex to fix a Next.js login bug. One line: "fix this login bug." It refactored the entire auth flow — NextAuth config, form schema upgraded to Zod 4, onSubmit rewritten as React Query mutation. Original bug not fixed. 20 new TypeScript errors. This is what unbounded prompts produce.

### 5. No scope limit

✅
```
Only modify:
- auth.ts
- login.tsx

Do not touch:
- package.json
- database schema
- unrelated files
```

### 6. Not making the AI review itself

After Codex writes code:
```
Review the code you just generated.

Check:
- bugs
- edge cases
- security risks
- performance issues
- maintainability
```

Generate-mode and review-mode focus on different things. The second pass catches what was missed first.

### 7. No project rule file

Set up `coding_rules.md` in your repo:
```md
- Keep diffs small
- No unnecessary dependencies
- Preserve architecture
- Prefer readability
- Do not rewrite unrelated code
```

Have Codex read it before every task. Stops the drift problem.

## Wrong way vs right way

| Wrong | Right |
|---|---|
| AI writes code immediately | AI analyzes the project + proposes plan first |
| One giant "build me a SaaS" prompt | 6-8 phases, plan per phase |
| No scope limit | Freeze modifiable files + list off-limits files |
| "Just fix the bug" | Find root cause → compare fixes → smallest safe fix |
| Fuzzy goals ("optimize this") | Explicit constraints (don't change APIs, no new deps, no reformat) |
| Copy AI output straight in | Switch to review mode as senior engineer, re-pass |
| Re-explain rules every session | `coding_rules.md`, AI reads it before every task |

## The 15 high-leverage techniques

1. **Analyze first, code later** — biggest beginner-to-pro gap
2. **Constrain first, generate second** — sharp boundaries = stable output
3. **Make the AI ask questions** — surface assumptions before acting
4. **Make the AI read the project first** — `Analyze this repository first.`
5. **Minimum-change principle** — `Apply the minimal possible fix.`
6. **Freeze modification scope** — prevent global pollution
7. **Debug: find cause, not fix** — locating > fixing
8. **Iterate, don't one-shot** — Analyze → Plan → Implement → Review → Test → Refine
9. **Make the AI review itself** — different mode, different focus
10. **Give the AI a role** — backend engineer / security engineer / QA — different attention
11. **Generate a plan document first** — plans are easier to review than code
12. **Learn Context Engineering** — capability ceiling is set by context quality
13. **Don't chase the perfect prompt** — iterate prompt fast instead
14. **Build long-term rule files** — stabilize and constrain
15. **Treat the AI as a junior engineer** — not god, not autocomplete

## The power-user workflow

Beginner:
```
Ask → Copy → Error → Ask again
```

Power user:
```
Define intent
→ AI analyzes context
→ AI proposes plan
→ Human reviews plan
→ AI implements (small change)
→ AI reviews itself
→ Human tests
→ AI refines
```

The difference isn't prompt quality. It's whether the AI is placed inside a controlled workflow.

## Codex vs Cursor vs Claude Code

| Tool | Strength | Weakness | Best for |
|---|---|---|---|
| Codex | Strong agent capabilities | Steeper learning curve | Developers building AI workflows |
| Cursor | Smooth IDE experience | Weaker agent flow | Beginners |
| Claude Code | Strong long-context understanding | Weaker execution | Large-project analysis |

How to choose:
- Brand new to AI coding → Cursor (easier IDE integration)
- Already understand the basics, want more complex multi-step tasks → Codex
- Frequently read large repos → Claude Code

## Takeaway

The gap between power users and beginners has never been who has the bigger model. It's who organizes the AI workflow better.

Full version with examples: https://dogesms.com/blog/codex-beginner-guide
