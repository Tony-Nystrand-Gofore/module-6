# CLAUDE.md

The project in `app/` is the Smelly Tic-Tac-Toe refactoring kata. All the code is in `app/src/Game.ts`, and its tests are in `app/src/Game.test.ts`.

## Tech stack
- TypeScript 5.9 with `strict` and `noImplicitAny` on; compiles to CommonJS / ES6.
- Jest 30 with ts-jest. Test files are `*.test.ts` under `src/`.
- ESLint 10 with typescript-eslint (type-checked rules). `eqeqeq` and `no-var` are errors.
- Node only: no UI, no I/O, no other dependencies.
- Run commands from `app/`: `npm test`, `npm run lint`, `npm run build`.

## Architecture rules
1. **Keep the two responsibilities separate.**
   - `Game` owns the rules: whose turn it is, which moves are valid, and who won.
   - `Board` owns where the symbols are stored. It stays module-private (not exported) and hidden behind `Game`.
   - Put board questions (for example "is row N full of one symbol?") in `Board`. Don't chain `TileAt(...).Symbol` calls from `Game`.
2. **Keep the board conventions consistent.**
   - `x` is the row and `y` is the column, both 0–2.
   - `' '` means an empty tile, and `Winner()` returns `' '` when nobody has won.
   - If you replace these magic strings with a type or constant, define it in one place and use it everywhere.
3. **Refactor in small steps that keep the tests green.**
   - Run `npm test` and `npm run lint` after each step.
   - Use `===` / `!==`. Remove non-null `!` assertions instead of adding new ones.

## Do not change
1. **The public API and how it behaves.**
   - `new Game()`
   - `Play(symbol, x, y)`, which throws on an invalid move
   - `Winner()`, which returns `'X'`, `'O'` or `' '`

   Keep the rules: X moves first, players alternate, and an occupied tile is rejected.
2. **The existing tests and the rows-only win detection.**
   - Don't edit tests to make a refactor pass.
   - `Winner()` only checks rows. Adding column or diagonal wins changes behaviour, so it is not part of a refactor. Do it as a separate step with new tests.
