---
name: typescript-review
description: Review TypeScript code against established guidelines — Effective TypeScript (Dan Vanderkam), the official TypeScript Handbook / Do's and Don'ts, the Google TypeScript Style Guide, and Uncle Bob's Clean Code / SOLID. Use when the user asks to review, audit, or assess TypeScript (.ts/.tsx) code quality, find code smells, or check a change against TypeScript best practices. Accepts an optional target (file, directory, git diff, or branch); defaults to the current diff, or the whole project if there is no diff.
---

# TypeScript Review

Review TypeScript code against four sources and report findings that are concrete, prioritized, and actionable. Every finding cites the guideline it comes from.

| Tag    | Source |
|--------|--------|
| `[ETS]` | *Effective TypeScript*, 2nd ed. (Dan Vanderkam) |
| `[TS]`  | Official TypeScript Handbook, "Do's and Don'ts", and tsconfig reference |
| `[GTS]` | Google TypeScript Style Guide |
| `[CC]`  | Robert C. Martin (Uncle Bob): *Clean Code*, SOLID, *Clean Architecture* |

The full checklist is in [references/guidelines.md](references/guidelines.md). Read it before you start the review.

## Workflow

### 1. Determine scope
- If the user named a target (path, glob, PR, branch), review exactly that.
- Otherwise, if `git diff HEAD` is non-empty, review the changed TypeScript lines and their immediate context.
- Otherwise, review every `.ts`/`.tsx` file under the project source root (skip `node_modules`, `dist`, `build`, generated files, and `*.d.ts` from dependencies).
- Say which scope you chose at the top of the report.

### 2. Gather context first
- Read `tsconfig.json`: note `strict`, `noImplicitAny`, `strictNullChecks`, `noUncheckedIndexedAccess`, `target`, `module`. Settings that are off are themselves findings (`[TS]`/`[ETS]`).
- Read the ESLint config and `package.json` scripts if they exist.
- Read the tests next to the code: they show the intended public API and behaviour. Treat that API as a contract: suggest changes to it, but flag any suggestion that would break callers or tests.
- Read `CLAUDE.md` if present: project rules override generic style guidance.

### 3. Run the tooling (when available)
Run what the project already has, and do not install anything:
- `npx tsc --noEmit -p <tsconfig>`: type errors are always **Critical**.
- `npm run lint` (or `npx eslint <scope>`): fold relevant warnings into findings and don't just paste the lint output.
- `npm test`: note failing tests, but do not try to fix them during a review.

If a command fails because dependencies are missing, say so and continue with the manual review.

### 4. Review manually against the checklist
Go through [references/guidelines.md](references/guidelines.md) section by section:
1. Type safety and the type system
2. Types design
3. Functions and control flow
4. Classes and object design (SOLID)
5. Naming and formatting
6. Comments and documentation
7. Error handling
8. Tests
9. Modules and project configuration

Look for **patterns**, not only single lines. Duplicated logic across 8 places is one finding with 8 locations, not 8 findings.

### 5. Classify severity
- **Critical**: bugs, type unsoundness that can crash at runtime (unsafe `!`, `as` casts hiding a real mismatch, `any` leaking into logic), compile errors, broken invariants.
- **Major**: design problems that make change risky: duplication, SRP/OCP violations, missing domain types (primitive obsession), magic values, functions over ~20 lines or with deep nesting, misleading names.
- **Minor**: style-guide deviations (naming case, `==` vs `===`, `private _x` prefixes, redundant type annotations, noise comments).
- **Nit**: purely cosmetic; include only if there is little else to report.

Do not report something as a finding when the code is fine and only differs from your personal taste. If a guideline conflicts with a project convention in `CLAUDE.md`, follow the project.

### 6. Write the report

Use this structure:

```markdown
# TypeScript Review — <scope>

**Scope:** <files / diff reviewed>
**Tooling:** tsc: <result> · eslint: <result> · tests: <result>
**Summary:** <2–4 sentences: overall health and the top 3 themes>

## Critical
### C1. <Short title> `[ETS Item N]` `[CC]`
- **Where:** `path/file.ts:L12-L40` (+ other locations)
- **Problem:** what is wrong and why it matters (the concrete risk, not just "violates rule X").
- **Guideline:** one-line paraphrase of the rule being applied.
- **Fix:** concrete suggestion, with a short before/after snippet when it helps.

## Major
### M1. ...

## Minor
### m1. ...

## Positives
- What the code already does well (keep this short and specific).

## Suggested order of work
1. ... (smallest safe step first; tests before refactors)
```

Rules for the report:
- Every finding has a file:line location and at least one source tag. For Effective TypeScript, cite the item number when you are confident of it; otherwise cite only `[ETS]`.
- Quote at most ~10 lines of code per snippet.
- Keep the fix proportional: prefer the smallest change that resolves the problem.
- Do **not** modify code during a review unless the user explicitly asks for fixes.
- If the user asked for the findings to be saved to a file, write the report there (e.g. `docs/ReviewFindings.md`) and give a short summary in chat.
