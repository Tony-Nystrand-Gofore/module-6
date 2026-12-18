# TypeScript Review Checklist

Each rule is tagged with its source: `[ETS]` Effective TypeScript (2nd ed.), `[TS]` the official TypeScript Handbook / Do's and Don'ts, `[GTS]` the Google TypeScript Style Guide, `[CC]` Uncle Bob (Clean Code / SOLID). Item numbers for Effective TypeScript refer to the 2nd edition. These are paraphrases, so verify an item number before quoting it as authoritative.

---

## 1. Type safety and the type system

- **Enable strict mode.** `strict: true` (which includes `noImplicitAny` and `strictNullChecks`). Consider `noUncheckedIndexedAccess` for code that indexes arrays/records. `[TS]` `[ETS Item 2]`
- **Avoid `any`.** Prefer `unknown` for values of unknown shape and narrow them. If `any` is unavoidable, keep its scope as narrow as possible and never return it from a function. `[ETS Items 5, 43–48]` `[GTS]` `[TS]`
- **Do not use non-null assertions (`!`) to silence the compiler.** Each `!` is an unchecked claim. Prefer narrowing (`if (x === undefined) throw ...`), restructuring so the value can't be null, or a return type that is not nullable. `[ETS]` `[GTS]`
- **Prefer type annotations to type assertions (`as`).** `const x: T = ...` is checked; `const x = ... as T` is not. Use assertions only when you genuinely know more than the checker, and add a comment explaining why. `[ETS Item 9]` `[GTS]`
- **Watch for return types that lie.** A function declared to return `T` but able to return `undefined` (e.g. the result of `Array.find`) is a bug. `[ETS]` `[TS]`
- **Do not use the wrapper object types** `String`, `Number`, `Boolean`, `Object`, `Symbol`. Use `string`, `number`, `boolean`, `object`. `[TS Do's and Don'ts]` `[ETS Item 10]` `[GTS]`
- **Do not use `Function`** or `{}` as a type; write the actual signature. `[TS]` `[GTS]`
- **Use `===` / `!==`**, never `==` / `!=` (except possibly `== null` if the project allows it). `[GTS]`
- **Let inference work.** Don't annotate types that are trivially inferred (`const n: number = 5`), but *do* annotate function signatures of exported/public APIs. `[ETS Item 18]` `[GTS]`
- **Use `readonly` and `const`** for data that shouldn't change; prefer `ReadonlyArray<T>` / `readonly T[]` for parameters you don't mutate. `[ETS Item 14]` `[GTS]`
- **Prefer narrowing to casting.** Use type guards, `in`, `instanceof`, discriminated-union `switch` with an exhaustiveness check (`const _exhaustive: never = x`). `[ETS Items 22, 59]` `[TS]`

## 2. Types design

- **Make illegal states unrepresentable.** Model a domain with types that only allow valid values. `[ETS Item 29]`
- **Avoid primitive obsession / "stringly typed" code.** Use string-literal unions (`type Player = 'X' | 'O'`), branded types, or small classes instead of a bare `string`/`number` with magic values. `[ETS Item 35]` `[CC]`
- **Prefer unions of interfaces to interfaces of unions.** Use discriminated unions (`{ kind: 'a', ... } | { kind: 'b', ... }`). `[ETS Item 34]`
- **Push null values to the perimeter.** Don't let a type be "half null"; group related values so they are all null or all present. `[ETS Item 33]`
- **Be liberal in what you accept and strict in what you produce.** Parameters may be wide; return types should be precise. `[ETS Item 30]`
- **Use `type` or `interface` consistently.** GTS prefers `interface` for object shapes and `type` for unions/aliases. `[GTS]` `[ETS Item 13]`
- **Avoid `enum`** when a union of string literals does the job. If enums are used, don't mix numeric and string members. `[GTS]` `[ETS Item 72]`
- **Name types after the domain**, not the implementation (`Coordinate`, not `NumberPair`). `[ETS Item 41]` `[CC]`
- **Don't repeat types.** Derive with `Pick`, `Omit`, `Partial`, indexed access, `typeof`, `keyof`. `[ETS Item 15]`

## 3. Functions and control flow

- **Functions should be small and do one thing.** As a heuristic, flag functions over ~20 lines, or ones that mix levels of abstraction. `[CC ch.3]`
- **One level of abstraction per function.** Split high-level policy from low-level details (the "stepdown rule"). `[CC]`
- **DRY: no duplicated logic.** Repeated blocks (e.g. checking rows/columns one by one) should be one parameterized function or a data-driven loop. `[CC]` `[ETS]`
- **Keep nesting shallow.** Use guard clauses and early returns instead of nested `if/else` pyramids. `[CC]`
- **Few arguments.** 0–2 is ideal and 3 is suspect. More than that usually means a missing object/type (`{ x, y }` → `Position`). Avoid boolean flag arguments. `[CC]` `[GTS]`
- **Command–query separation.** A function either changes state or returns information, not both. `[CC]`
- **No hidden side effects.** A function named `isX` / `getX` must not mutate. `[CC]`
- **Replace magic numbers and strings** with named constants or types (`' '` → `EMPTY`, `3` → `BOARD_SIZE`). `[CC]` `[GTS]`
- **Prefer `const`, then `let`; never `var`.** `[GTS]`
- **Use `for...of` / array methods** over index-based loops when the index isn't needed. Don't use `for...in` on arrays. `[GTS]`
- **Prefer arrow functions for callbacks**, and `function` declarations or methods for named top-level functions. `[GTS]`
- **Annotate return types on exported/public functions.** This catches implementation errors at the definition and documents intent. `[ETS Item 18]` `[GTS]`

## 4. Classes and object design (SOLID)

- **Single Responsibility (SRP):** a class has one reason to change. A `Game` that validates moves, stores the board, *and* decides the winner may be doing too much. `[CC]`
- **Open/Closed (OCP):** you should be able to add behaviour (e.g. a new win rule, board size) without editing a long conditional chain. `[CC]`
- **Liskov, Interface Segregation, Dependency Inversion:** depend on abstractions (interfaces) for collaborators that may vary; keep interfaces small. `[CC]`
- **Tell, don't ask / Law of Demeter:** avoid long chains such as `a.getB().getC().value`. Give the object a method that answers the question. `[CC]`
- **Encapsulation:** don't expose mutable internals (returning the internal array lets callers mutate it). Return copies or readonly views. `[CC]` `[GTS]`
- **Use parameter properties** (`constructor(private readonly board: Board)`) to cut boilerplate. `[GTS]`
- **Use TypeScript visibility, not naming conventions.** Use `private` / `#private`, and don't use a leading `_` prefix to mean private. `[GTS]`
- **Mark fields that are never reassigned as `readonly`.** `[GTS]` `[ETS]`
- **Avoid data classes with public mutable fields** that other classes manipulate. Either make them a plain `interface`/type or give them behaviour. `[CC]`
- **Prefer composition over inheritance.** `[CC]` `[GTS]`

## 5. Naming and formatting

- **Casing (GTS):**
  - `UpperCamelCase` for classes, interfaces, types, enums, and type parameters.
  - `lowerCamelCase` for variables, parameters, functions, **methods**, and properties. A method named `Play()` or `TileAt()` violates GTS.
  - `CONSTANT_CASE` for module-level constants and enum members.
  - No `_` prefix or suffix on identifiers. Do not prefix interfaces with `I`.
- **Intention-revealing names.** Avoid `x`, `data`, `tmp`, `flag`, and abbreviations, except for conventional short scopes like loop indices or coordinates. `[CC ch.2]`
- **Use one word per concept.** Don't mix `get`/`fetch`/`retrieve` for the same idea. `[CC]`
- **Booleans read as predicates:** `isEmpty`, `hasWinner`, `canPlay`. `[CC]` `[GTS]`
- **Formatting:** let a formatter (Prettier / `gts`) decide. Flag inconsistency (mixed quotes, spacing before `:` in return types, indentation), not specific choices. `[GTS]`

## 6. Comments and documentation

- **Comments don't make up for bad code.** A comment that restates the code (`// if first move`) should be replaced by a well-named function or variable (`isFirstMove()`). `[CC ch.4]`
- **Flag misleading or stale comments.** A comment that contradicts the code (e.g. says "first row" above code checking the third row) is a **Major** finding, because it misleads readers. `[CC]`
- **Remove commented-out code.** `[CC]`
- **Use JSDoc `/** */` for documentation** on public APIs, and `//` for implementation notes. Don't repeat type information in JSDoc (`@param {string}`) because TypeScript already has it. `[GTS]` `[ETS Item 68]`

## 7. Error handling

- **Throw `Error` (or subclasses), never strings or plain objects.** `[GTS]`
- **Use specific error types or messages** that tell the caller what went wrong and why. Consider custom error classes for domain rules. `[CC ch.7]`
- **Don't return `null`/`undefined` to signal errors** where an exception or a result type is clearer. Don't pass `null` as an argument. `[CC]`
- **Validate inputs at the boundary**, e.g. coordinates outside the board. Missing validation that leads to a crash or `undefined` access is **Critical**. `[CC]` `[ETS]`
- **Check that the validation order is consistent.** Each rule should be enforced in every relevant state, not only in some `else if` branches. `[CC]`
- **Empty `catch` blocks** must have a comment explaining why. `[GTS]`

## 8. Tests

- **Tests are first-class code:** readable, with no duplication, and one concept per test. `[CC ch.9]`
- **F.I.R.S.T.:** Fast, Independent, Repeatable, Self-validating, Timely. `[CC]`
- **Descriptive test names** that state the behaviour, e.g. `'declares X winner when top row is all X'`. `[CC]`
- **Arrange–Act–Assert** structure, and use helpers to remove repeated setup. `[CC]`
- **Coverage of edge cases:** invalid input, boundaries, draws/no winner, error paths.
- **Type tests:** for libraries with complex types, assert types too (`expectTypeOf`, `// @ts-expect-error`). `[ETS Item 55]`

## 9. Modules and project configuration

- **Use ES module syntax** (`import`/`export`), not `require` or `namespace`. `[GTS]` `[TS]`
- **Prefer named exports over default exports.** `[GTS]`
- **One concept per file** where it improves navigation. Several large classes in one file are a smell. `[CC]` `[GTS]`
- **Don't export what isn't used externally.** Keep the public surface minimal. `[GTS]`
- **Use `import type`** for type-only imports. `[GTS]` `[ETS]`
- **tsconfig hygiene:** `strict: true`, a sensible `target`, `outDir` that matches `package.json` `main`/`types`, and `include`/`exclude` that keep tests and build output from overlapping. A mismatch between `outDir` and `main`/`types` is a finding. `[TS]`
- **Dependencies:** `@types/*` versions should roughly match the runtime they describe. Very outdated runtime deps (e.g. `tslib`, `ts-node`) relative to the TypeScript version are worth a **Minor** note. `[TS]`
- **Lint config:** prefer `typescript-eslint` type-checked configs, and make sure the lint rules agree with the review (e.g. `eqeqeq`, `no-non-null-assertion`). `[GTS]`
