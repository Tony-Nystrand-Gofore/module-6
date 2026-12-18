# Improvement Plan — `app/` (Tic-Tac-Toe)

This plan works through the findings in [ReviewFindings.md](ReviewFindings.md) (finding IDs such as **C1**, **M3** and **m2** refer to that report). Each step is small, keeps the tests passing, and ends in its own commit. That way any step can be reverted without losing the others.

## Ground rules

- **The tests stay green after every step.** Run `npm test` before each commit. If a step breaks them, revert it rather than patching forward.
- **Change behaviour and structure in separate steps.** Bug fixes (Phase 2) add tests and change behaviour. Refactors (Phase 3) change no behaviour and must not touch any test assertion.
- **Write each test before its fix.** For every bug, first add a test that fails, then make it pass.
- **One commit per step.** Make the commit message name the finding IDs it addresses.

## Target design

This is the end state the steps work towards:

```
app/src/
  types.ts      // Player, Position, BOARD_SIZE
  Board.ts      // owns the cells; answers questions about them
  Game.ts       // turn rules and winner detection
  index.ts      // export { Game } and the public types
  Game.test.ts
```

```ts
// types.ts
export type Player = 'X' | 'O';
export interface Position { readonly x: number; readonly y: number; }
export const BOARD_SIZE = 3;

// Board.ts (not exported from index.ts)
class Board {
  private readonly cells: (Player | undefined)[][];
  isInside(pos: Position): boolean;
  isOccupied(pos: Position): boolean;
  isFull(): boolean;
  symbolAt(pos: Position): Player | undefined;
  place(player: Player, pos: Position): void;
}

// Game.ts
export class Game {
  play(player: Player, x: number, y: number): void;
  winner(): Player | undefined;
}
```

**Decision: keep `play(player, x, y)` as the public signature.** It avoids rewriting every test call. Inside the code, `x, y` become a `Position` at once. You could switch to `play(player, position)` later, but it isn't needed to fix any finding.

---

## Phase 0: Baseline (≈15 min)

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 0.1 | Run `npm install` in `app/`, then `npm test` and `npm run lint`. Record the results. | — | All 10 tests pass. The lint errors are recorded. |
| 0.2 | Change the lint script's glob to double quotes (`eslint "src/**/*.ts"`) so it works on Windows. | m8 | `npm run lint` finds and checks both files. |

## Phase 1: Strengthen the safety net (≈30 min)

At this point you only change tests, not `Game.ts`.

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 1.1 | Replace the bare `toThrow()` calls with the actual messages: `'Invalid first player'`, `'Invalid next player'`, `'Invalid position'`. | M6 | The tests pass, and each one now fails if the wrong error is thrown. |
| 1.2 | Add a `playMoves(game, moves)` helper and turn the six winner tests into `it.each` tables. | M6 | Same 10 passing tests, much less duplicated code. |
| 1.3 | Add a test for "no winner yet" (an empty board, and a game in progress). It describes current behaviour (`' '`) and is updated in step 3.1. | M6 | The test passes. |

## Phase 2: Fix the bugs (≈1–1.5 h)

Each step is: write a failing test, make the smallest fix, run the tests, commit.

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 2.1 | **Out-of-board coordinates.** Tests: `play('X', 3, 0)` and `play('X', -1, 0)` throw `'Invalid position'`, on the first move and on later moves. Fix: replace the `find(...)!` calls in `Board` with a lookup that throws, and validate the coordinates at the start of `Play`. | C2, M5 (remove the unused `tile`) | No `!` remains in `Board`. The new tests pass. |
| 2.2 | **Invalid symbols.** Tests: `'Z'` and `' '` are rejected as first and as next player. Fix: introduce `type Player = 'X' \| 'O'` in the `Play` signature, plus a runtime check for callers outside TypeScript. | C3 | `game.Play('Z', 0, 0)` throws an error at runtime and is a compile error in TypeScript. |
| 2.3 | **Columns and diagonals.** Tests: X and O win in each column and on both diagonals (`it.each`). Fix: see step 3.3. The quickest way to make these tests pass is to do the `WINNING_LINES` rewrite now, so 2.3 and 3.3 can be one commit. | C1, M1 | All 8 winning lines are tested and pass. |
| 2.4 | **Game over.** Tests: a move after a win throws `'Game is over'`, and a full board with no winner is a draw (`winner()` returns nothing, and further moves are rejected). Fix: a guard at the top of `Play`. | C4 | The new tests pass. |

## Phase 3: Refactor the structure (≈1–1.5 h)

No behaviour changes in this phase. No test assertions change, except step 3.1.

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 3.1 | Replace the `' '` sentinel: the board stores `Player \| undefined`, `winner()` returns `Player \| undefined`, and "first move" becomes an explicit `lastPlayer: Player \| undefined`. Update the test from step 1.3 to `toBeUndefined()`. | M3, m5 (`BOARD_SIZE`) | `grep "' '" src/Game.ts` finds nothing. |
| 3.2 | Move the tile logic into `Board`: `isOccupied`, `symbolAt`, `place`, `isFull`. `Game` no longer reads `.Symbol`, and the `Tile` interface and the `tiles` array are replaced by a private grid. Mark fields `readonly`. | M4, m4 | `Game` no longer accesses tile objects directly (no `.Symbol` chains). Nothing outside `Board` can change a cell. |
| 3.3 | Rewrite `Winner()` as a loop over a `WINNING_LINES` constant, if this wasn't already done in step 2.3. | M1 | `winner()` is about 10 lines and contains no repeated blocks. |
| 3.4 | Delete all comments that restate the code or contradict it. Give `Game` and its public methods short JSDoc comments that explain the rules. | M2 | No `//if ...` comments remain. |
| 3.5 | Split the code into `types.ts`, `Board.ts`, `Game.ts`, and add `index.ts`, which re-exports `Game`, `Player` and `Position`. | M7 (partly) | The tests import from `./Game` as before and pass. |

## Phase 4: Naming and formatting (≈30 min, mechanical)

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 4.1 | Rename to GTS casing: `Play` → `play`, `Winner` → `winner`, and drop the `_` prefixes. **This breaks the public API:** update every call in `Game.test.ts` in the same commit. | m1 | No PascalCase methods or properties remain. |
| 4.2 | Replace `==`/`!=` with `===`/`!==`, `var` with `const`, and remove redundant type annotations. | m2, m3, m7 | `npm run lint` passes with no errors. |
| 4.3 | Add Prettier with a `format` script, and run it once in its own commit. | m6 | Running `npm run format -- --check` reports no changes. |
| 4.4 | Add `@typescript-eslint/naming-convention` to the ESLint config so that m1 cannot come back. | m1, m8 | Lint enforces the naming rules. |

## Phase 5: Project configuration (≈30 min)

| # | Step | Addresses | Done when |
|---|------|-----------|-----------|
| 5.1 | Use `dist/` everywhere: `main`/`types` → `./dist/index.*`, the `clean` script, and `app/.gitignore`. | M7 | `npm run build` produces `dist/index.js` and `dist/index.d.ts`. |
| 5.2 | Add `tsconfig.build.json`, which excludes `**/*.test.ts`, and point the `build` script at it. Keep `tsconfig.json` for the editor, ESLint and Jest. | M7 | `dist/` contains no test files. |
| 5.3 | In `tsconfig.json`: remove the redundant `noImplicitAny`, add `noUncheckedIndexedAccess`, and raise `target` to `es2022`. | m8 | `tsc --noEmit` passes. Fix any new index-access errors with narrowing, not with `!`. |
| 5.4 | Dependencies: remove the unused `ts-node` and `tslib`. Bump `@types/node` to match the Node version you use. Align `ts-jest` with `jest@30` (or pin `jest@29`). | m8 | `npm ci`, `npm test`, `npm run lint` and `npm run build` all pass. |

---

## Definition of done

- [ ] Every finding in `ReviewFindings.md` is fixed, or deliberately deferred with a written reason.
- [ ] `npm test`, `npm run lint` and `npm run build` all pass with no errors.
- [ ] The tests cover all 8 winning lines, "no winner", a draw, out-of-board positions, invalid symbols, repeated players, occupied tiles, and moves after the game is over.
- [ ] `src/` contains no `!` non-null assertions, no `as` casts and no `any`.
- [ ] `winner()` returns `Player | undefined`, and no `' '` sentinel remains.

## Risks and how to handle them

| Risk | Mitigation |
|------|------------|
| The renames in step 4.1 break callers outside this repo. | No external callers are known, since `app/` is a kata. Rename in one commit together with the test updates. |
| Changing `winner()` from `' '` to `undefined` (step 3.1) silently breaks callers that compare the result to `' '`. | Step 1.3 adds a test that pins down the current behaviour, and step 3.1 updates it deliberately. |
| Upgrading dependencies (step 5.4) breaks Jest or ESLint. | Do it last, in its own commit, so it is easy to revert. |
| Mixing refactoring with behaviour changes hides regressions. | Phases 2 and 3 are kept separate. In Phase 3, test assertions stay unchanged. |

**Total effort:** about 4–5 hours, spread over about 20 small commits.
