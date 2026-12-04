---
name: nktfh100-code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) with focused parallel sub-agents: Bugs (logic errors and edge cases), Quality (best practices, repo standards, and fit with existing patterns), and Spec (only when the work follows a written .md spec or .html prototype/spec). Reports each axis separately. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Review of the diff between `HEAD` and a fixed point the user supplies, split into focused axes:

- **Bugs**: does the code break? Logic errors, edge cases, crashes, wrong data.
- **Quality**: is the code clean, does it obey the repo standards, and does it match the patterns the repo already uses?
- **Spec** (conditional): does the code do what the written spec or prototype asks for?

Each axis runs as its own **parallel sub-agent** so they don't pollute each other's context, then this skill aggregates their findings.

If the user asks for one axis only (e.g. "just look for bugs"), spawn only that sub-agent.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, use the merge-base with `main`.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`. If the user wants uncommitted work included, use `git diff <fixed-point>` instead.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside parallel sub-agents.

### 2. Decide if the Spec axis runs

Run the Spec sub-agent **only** when the work follows a written spec file:

- an `.md` spec, or
- an `.html` prototype or spec page,

that the user named, that came up earlier in the conversation, or that the diff itself adds or edits.

A spoken description of the change, a PR title, or commit messages are **not** a spec. With no spec file, skip the Spec axis without asking and say so in the final report.

### 3. Collect the standards sources

Find every file that documents how code should be written (`AGENTS.md`, `CLAUDE.md`, per-app `README.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, lint configs). Pass the list to the Quality sub-agent.

On top of whatever the repo documents, the Quality axis always carries the **smell baseline** below: a fixed set of code smells, mostly from Fowler (_Refactoring_, ch.3), that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, options, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.
- **Long Function**: a function that does several jobs and needs scrolling to follow. → extract each job into a well-named function.
- **Loops**: a manual loop with mutation where a `map`/`filter`/`reduce` pipeline says the same thing. → replace with the declarative pipeline, as long as it stays readable.
- **Dead Code**: unused functions, params, branches, exports, or commented-out code. → delete it.
- **Comments**: a comment that only restates the code, or explains code that a better name would make clear. → rename or extract, then delete the comment. Keep short comments that explain a non-obvious reason.

### 4. Spawn the sub-agents in parallel

Issue all sub-agent calls together, in the foreground, and aggregate the reports they return. Every prompt includes the diff command and the commit list.

**Bugs sub-agent** brief:

> Find real defects in the diff. Read the changed code and its callers and callees, not just the hunks. Look for:
>
> - logic errors, wrong conditions, off-by-one, wrong operator or field
> - edge cases: empty / null / undefined, zero, a single item, very large input, duplicates, missing relations
> - dates and time zones, number parsing, rounding
> - async issues: missing `await`, races, unhandled rejections, stale state
> - error handling that swallows failures or leaves partial writes
> - data that can be lost, leaked, or shown to the wrong user (auth and permission checks)
> - contract breaks between backend, frontend, and shared schemas
>
> For each finding give the file and line, a concrete failure scenario (input or state → wrong result), and a confidence (confirmed / likely). Drop anything you can't tie to a real scenario. Do not report style, naming, or structure. Under 400 words.

**Quality sub-agent** brief:

> Review the diff for code quality only. Do not hunt for bugs. Check three things:
>
> 1. **Repo standards**: every place the diff breaks a documented rule. Cite the file and the rule. Standards files: `<list from step 3>`.
> 2. **Existing patterns**: for each new piece (component, hook, service, query, schema, test, util), find 1–2 similar pieces already in the repo (same app first, then other apps and `packages/`). Report where the diff solves a solved problem a different way, re-implements a helper that already exists, or ignores the local naming, folder layout, error handling, or data-loading style. Quote the existing code it should match.
> 3. **Smell baseline**: any smell from the list below. Name it and quote the hunk. `<smell baseline from step 3, pasted in full>`
>
> A documented repo rule overrides the smell baseline. Smells are always judgement calls. Skip anything lint or the type checker already enforces. Mark each finding as a hard violation (breaks a documented rule) or a judgement call. Under 400 words.

**Spec sub-agent** brief (only if step 2 found a spec):

> The spec is `<path>`. Read it in full. Report: (a) requirements missing or only partly done; (b) behaviour in the diff the spec didn't ask for (scope creep); (c) requirements that look done but are done wrong. For an HTML prototype, compare the layout, text, states, and interactions it shows. Quote the spec line or prototype element for each finding. Under 400 words.

### 5. Aggregate

Present the reports under `## Bugs`, `## Quality`, and `## Spec` headings, verbatim or lightly cleaned. If the Spec axis was skipped, write one line saying no spec file was found. Do **not** merge or rerank findings across axes.

End with a one-line summary: the number of findings per axis and the worst issue within each axis.

## Why separate axes

Each axis catches what the others miss:

- Clean code that follows every pattern can still crash on an empty list → **Quality pass, Bugs fail.**
- Correct code can still re-invent a helper and ignore the app's conventions → **Bugs pass, Quality fail.**
- Correct, clean code can still build the wrong thing → **Bugs and Quality pass, Spec fail.**

A focused agent with one job looks deeper than one agent with three.
