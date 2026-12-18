# TypeScript Review — `app/`

**Scope:** every file under `app/`: `src/Game.ts`, `src/Game.test.ts`, `package.json`, `tsconfig.json`, `eslint.config.mjs`, `jest.config.js`.
**Tooling:** tsc: not run · eslint: not run · tests: not run. `app/node_modules` is missing and nothing was installed, so this is a manual review only. The linter would flag some findings below once dependencies are installed. These are marked *(eslint)*.
**Summary:** `Game.ts` is a small but fragile Tic-Tac-Toe implementation. It only detects row wins, crashes with a `TypeError` on coordinates outside the board, and accepts any string as a player symbol. The three main themes are:
1. Unchecked `!` assertions hide `undefined` and cause crashes.
2. Primitive obsession: `string` symbols, the magic `' '` value, and `x, y` passed around as a data clump.
3. Heavily duplicated, misleadingly commented win-detection logic.

The tests cover only the happy path for rows and use bare `toThrow()`, so the tests would still pass if the code crashed for the wrong reason.

---

## Critical

### C1. Win detection ignores columns and diagonals `[CC]`
- **Where:** `app/src/Game.ts:27-67`
- **Problem:** `Winner()` checks only the three rows. A player who fills a column (e.g. `(0,0),(1,0),(2,0)`) or a diagonal is never declared the winner, and `' '` is returned. This is a functional bug in the core rule of the game. The tests only cover rows, so the bug goes unnoticed.
- **Guideline:** Code must implement the domain rules completely, and tests should cover each rule.
- **Fix:** First turn the win rules into data: a list of the 8 winning lines (3 rows, 3 columns, 2 diagonals), checked with one loop (see M1). Then add tests for columns and diagonals before you change the code.

### C2. Coordinates outside the board crash with `TypeError` `[ETS]` `[CC ch.7]`
- **Where:** `app/src/Game.ts:94`, `app/src/Game.ts:101`, `app/src/Game.ts:18`
- **Problem:** `Board.TileAt` and `Board.AddTileAt` use `find(...)!`. If `x` or `y` is outside `0..2`, `find` returns `undefined`:
  - On the first move, `AddTileAt` throws `TypeError: Cannot set properties of undefined`.
  - On later moves, `TileAt(x, y).Symbol` throws `TypeError: Cannot read properties of undefined`.

  The caller gets an internal crash instead of a domain error, and the declared return type `Tile` is a lie.
- **Guideline:** Validate input at the boundary. Don't use `!` to silence the compiler. A return type must not hide `undefined`.
- **Fix:**
  ```ts
  public tileAt(x: number, y: number): Tile {
      const tile = this.tiles.find(t => t.x === x && t.y === y);
      if (tile === undefined) throw new RangeError(`Position (${x}, ${y}) is outside the board`);
      return tile;
  }
  ```
  Also validate coordinates in `Game.play` before you use them.

### C3. Any string is accepted as a player symbol, which can corrupt game state `[ETS Item 29]` `[ETS Item 35]`
- **Where:** `app/src/Game.ts:5-24`
- **Problem:** `symbol` is a `string`, and the only check is `!== 'O'` on the first move. Some inputs it accepts:
  - `game.Play('Z', 0, 0)`: `'Z'` is an accepted player.
  - `game.Play(' ', 0, 0)`: the tile is written with the "empty" marker and `_lastSymbol` stays `' '`. The game still believes no move was made, so the next player can be anyone, including `'O'`.
  - After `X`, any symbol other than `X` (e.g. `'Z'`) is allowed.
- **Guideline:** Make illegal states unrepresentable. Use a literal union instead of a stringly-typed value.
- **Fix:** `type Player = 'X' | 'O';` and `type Cell = Player | undefined` (or an `EMPTY` constant), so the compiler rejects invalid symbols. The public `play` signature then takes `Player`.

### C4. Play continues after the game is won or the board is full `[CC]`
- **Where:** `app/src/Game.ts:5-25`
- **Problem:** `Play` never checks whether there is already a winner. Moves are accepted after a win, so a second "winner" can appear, and `Winner()` returns whichever row it checks first. Nothing represents a draw or a game-over state either.
- **Guideline:** Each rule should be enforced in every relevant state.
- **Fix:** Reject moves once `winner() !== undefined` or the board is full, using a dedicated error. Add tests for both cases.

---

## Major

### M1. Duplicated, long `Winner()` method `[CC ch.3]` `[CC]`
- **Where:** `app/src/Game.ts:27-67`, which repeats three nearly identical blocks (lines 29-38, 41-51, 54-64)
- **Problem:** The method is 40 lines long and makes the same `TileAt(...)!.Symbol` call 21 times. Adding columns or diagonals (C1) would mean pasting five more copies. This is a textbook case of duplicated code, a long method, and a design that breaks the Open/Closed principle.
- **Guideline:** DRY. Functions should be small. Use a data-driven loop instead of repeated blocks.
- **Fix:**
  ```ts
  const WINNING_LINES: ReadonlyArray<readonly [Position, Position, Position]> = [ /* rows, cols, diagonals */ ];

  public winner(): Player | undefined {
      for (const [a, b, c] of WINNING_LINES) {
          const s = this.board.symbolAt(a);
          if (s !== undefined && s === this.board.symbolAt(b) && s === this.board.symbolAt(c)) return s;
      }
      return undefined;
  }
  ```

### M2. Misleading and stale comments `[CC ch.4]`
- **Where:**
  - `app/src/Game.ts:8`: says "if player is X", but the code checks `symbol == 'O'`.
  - `app/src/Game.ts:40` and `:53`: say "first row", but they check rows 1 and 2.
  - `app/src/Game.ts:57`: says "middle row", but it checks the bottom row.
- **Problem:** These comments contradict the code and send readers in the wrong direction. The remaining comments (`//if first move`, `// update game state`) just restate the code.
- **Guideline:** Comments must not make up for unclear code. Stale or misleading comments are worse than none.
- **Fix:** Delete them, and use intention-revealing names instead, e.g. `isFirstMove()`, `isOccupied(position)`, `WINNING_LINES`.

### M3. Primitive obsession and the `(x, y)` data clump `[ETS Item 35]` `[CC]`
- **Where:** `app/src/Game.ts:2`, `:5`, `:66`, `:72-74`, `:87`, `:93`, `:97`
- **Problem:**
  - Symbols are bare strings with a magic `' '` meaning "empty", and the same `' '` also means "no move yet" and "no winner". One sentinel value carries three meanings.
  - `x, y` travel together through every signature.
  - `AddTileAt(symbol, x, y)` has three loosely typed positional arguments, which makes it easy to swap them.
- **Guideline:** Use domain types such as literal unions and small value types. Avoid magic values.
- **Fix:** Introduce `type Player = 'X' | 'O'`, `interface Position { readonly x: number; readonly y: number }`, and return `Player | undefined` from `winner()` instead of `' '`. Note that this changes the public return value of `Winner()`, which the tests compare to `"X"` and `"O"`. Those assertions still hold, but any caller that compares the result to `' '` would break.

### M4. Feature envy, message chains, and an anemic `Tile` data class `[CC]`
- **Where:** `app/src/Game.ts:18`, `:29-62` (`this._board.TileAt(x, y).Symbol`), and `:70-75`
- **Problem:** `Game` reaches through `Board` into `Tile` to inspect symbols, so the logic about tile contents lives in `Game` rather than `Board`. `Tile` is a bag of public mutable fields, and `TileAt` returns the internal object, so any caller can write `board.TileAt(0,0).Symbol = 'X'` and bypass every rule. This breaks encapsulation.
- **Guideline:** Tell, don't ask. Don't expose mutable internals.
- **Fix:** Give `Board` the methods that answer the questions: `isOccupied(pos)`, `symbolAt(pos)`, `place(player, pos)`. Make `Tile` fields `readonly`, or keep the cells private (e.g. a `(Player | undefined)[][]` grid).

### M5. Dead code in `AddTileAt` `[CC]`
- **Where:** `app/src/Game.ts:99`
- **Problem:** `const tile: Tile = {...}` is built and never used. The method then duplicates the `find` lookup from `TileAt` (line 94). *(eslint: `no-unused-vars`)*
- **Fix:** Delete the unused variable and reuse `tileAt()`, or index the grid directly.

### M6. Tests can't tell a rule violation from a crash, and coverage is thin `[CC ch.9]`
- **Where:** `app/src/Game.test.ts:12`, `:17`, `:22`, `:28`
- **Problem:**
  - `toThrow()` without an argument also passes on a `TypeError` crash (see C2), so the tests don't prove that the intended rule fired.
  - There are no tests for columns, diagonals, a draw, "no winner yet", coordinates outside the board, invalid symbols, or moves after a win.
  - All six winner tests repeat the same arrange code with different move lists.
- **Guideline:** Write self-validating tests, cover edge cases, and use helpers to remove repeated setup.
- **Fix:** Assert specific errors, e.g. `toThrow('Invalid first player')` or a custom error class. Add a helper such as `playMoves(game, [['X',0,0], ['O',1,0], ...])`, and use `it.each` for the win tables. Add the missing cases listed above.

### M7. Build output doesn't match `package.json` `[TS]`
- **Where:** `app/tsconfig.json:10` (`outDir: "./dist"`), `app/package.json:5-6` (`main`/`types` → `./build/index.*`), `app/package.json:12` (`clean` removes `build`)
- **Problem:**
  - `tsc` writes to `dist/`, but the package entry points and the `clean` script use `build/`.
  - There is no `src/index.ts`, so `build/index.js` would never exist anyway.
  - The tests are inside `include`, so with `declaration: true` they are compiled and emitted along with the library.
  - `app/.gitignore` ignores `build/`, but not `dist/` (the root `.gitignore` lists `TypeScript/dist/`, which doesn't match this layout).
- **Fix:** Pick one folder (e.g. `dist`), point `main`/`types`/`clean`/`.gitignore` at it, add `src/index.ts` that re-exports `Game`, and exclude `**/*.test.ts` from the build tsconfig.

---

## Minor

### m1. Naming does not follow GTS casing `[GTS]`
- **Where:** methods `Play`, `Winner`, `TileAt`, `AddTileAt` (`app/src/Game.ts:5`, `:27`, `:93`, `:97`); properties `X`, `Y`, `Symbol` (`:72-74`); private fields `_lastSymbol`, `_board`, `_plays` (`:2-3`, `:79`).
- **Problem:** Methods and properties should be `lowerCamelCase`. The `_` prefix duplicates what `private` already says. `_plays` also misnames what it holds: these are all 9 board tiles, not the plays made.
- **Fix:** Rename to `play`, `winner`, `tileAt`, `place`, `x`/`y`/`symbol`, `lastPlayer`, `board`, `tiles`. **Note:** renaming `Play`/`Winner` changes the public API and requires updating every call in `Game.test.ts`.

### m2. Loose equality `[GTS]`
- **Where:** `app/src/Game.ts:7`, `:9`, `:14`, `:18`, `:29-60`, `:94`, `:101`
- **Problem:** `==` and `!=` are used throughout. *(eslint: `eqeqeq` is configured as `error`, so `npm run lint` will fail.)*
- **Fix:** Replace them with `===` and `!==`.

### m3. Redundant `!` and type annotations `[ETS Item 18]` `[GTS]`
- **Where:** `app/src/Game.ts:29-62` (`TileAt(...)!`, although `TileAt` already returns `Tile`); `:2` (`: string = ' '`); `:87`, `:99` (`: Tile`); `:94`, `:101` (`(t: Tile) =>`).
- **Fix:** Remove the `!` and let inference supply these types once C2 is fixed. *(eslint: `no-non-null-assertion`, `no-unnecessary-type-assertion`)*

### m4. Fields that are never reassigned aren't `readonly` `[GTS]` `[ETS Item 14]`
- **Where:** `app/src/Game.ts:3` (`_board`), `:79` (`_plays`)
- **Fix:** `private readonly board = new Board();`

### m5. Magic number `3` `[CC]`
- **Where:** `app/src/Game.ts:83`, `:85`, and the hard-coded indices `0..2` in `Winner()`
- **Fix:** Use `const BOARD_SIZE = 3;`.

### m6. Inconsistent formatting `[GTS]`
- **Where:** `app/src/Game.ts`:
  - mixed brace styles (K&R in `Game`, Allman in `Tile`/`Board`)
  - mixed quotes (`'O'` vs `"Invalid..."`, `" "`)
  - a space before return-type colons (`) : void`)
  - a missing semicolon on `:94`
  - a missing trailing newline

  In `app/src/Game.test.ts`: a leading blank line, an import without a semicolon, and inconsistent `() =>{`.
- **Fix:** Add Prettier (or `gts`) and a `format` script, and let it decide.

### m7. `var` in tests and inconsistent test names `[GTS]` `[CC]`
- **Where:** `app/src/Game.test.ts:38`, `:51`, `:63`, `:76`, `:88`, `:101` (`var winner`); `:15` ("player x" in lowercase)
- **Problem:** *(eslint: `no-var` is `error`.)*
- **Fix:** Use `const`, or inline the call: `expect(game.winner()).toBe('X')`.

### m8. Weak, outdated, or misplaced settings and dependencies `[TS]`
- **Where:** `app/tsconfig.json`, `app/package.json`, `app/eslint.config.mjs`
- **Problems:**
  - `noImplicitAny` is redundant because `strict` already enables it.
  - Consider `noUncheckedIndexedAccess`, which matters once the board becomes an array.
  - `target: es6` is old for TypeScript 5.9.
  - `tsconfig.json` has a trailing comma (valid in JSONC but inconsistent).
  - `ts-node@8.7.0` and `tslib@1.7.1` are years out of date, unused by the code, and listed as runtime `dependencies`. They should be removed or moved to `devDependencies`.
  - `@types/node@7.10.9` describes Node 7.
  - `ts-jest@29` is paired with `jest@30`, so check its peer range.
  - The `lint` script quotes its glob in single quotes (`'src/**/*.ts'`). On Windows, where npm runs scripts through `cmd`, the quotes are passed through literally and the glob may match nothing. Use double quotes instead.
  - `eslint.config.mjs` would be stronger with `@typescript-eslint/no-unnecessary-type-assertion` (already in the type-checked preset) and `@typescript-eslint/naming-convention`, so that m1 is enforced automatically.

---

## Positives
- `strict: true` is on, and ESLint uses the type-checked `typescript-eslint` preset with `eqeqeq`, `no-var`, and `no-non-null-assertion` already configured. Once dependencies are installed, the tooling will catch several of these issues.
- Errors are thrown as `Error` objects, not strings, with readable messages.
- `Board` and `Tile` are not exported, so the public surface is just `Game`.
- The tests are behaviour-focused, use `beforeEach` for a fresh game, and have descriptive names. They are a usable safety net for refactoring.

## Suggested order of work
1. Run `npm install` in `app/`, and run `npm test` and `npm run lint` to get a baseline (expect lint errors from m2 and m7).
2. Strengthen the tests first (M6): assert specific error messages, and add failing tests for columns, diagonals, coordinates outside the board, invalid symbols, and moves after a win.
3. Fix the boundary crashes (C2) by removing the `!` and validating coordinates.
4. Introduce `Player` and `Position` types (C3, M3) and replace the `' '` sentinel.
5. Move the tile queries into `Board` (M4) and delete the dead code (M5).
6. Rewrite `Winner()` as a loop over `WINNING_LINES` (M1), which fixes C1, and delete the misleading comments (M2).
7. Add game-over and draw handling (C4).
8. Clean up the configuration (M7, m8), then apply the naming and formatting changes (m1–m7) in one mechanical commit, updating the test call sites at the same time.
