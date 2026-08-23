# Propositional Logic Equivalence Calculator

A professional, accurate web app for checking whether two propositional-logic
expressions are logically equivalent — with a real tokenizer/parser/AST, a
deterministic symbolic simplification engine built from named equivalence
laws, and an exhaustive truth table used as an independent correctness check.

Built with **React + TypeScript + Vite + Tailwind CSS**, math rendered with
**KaTeX**.

## Why this is trustworthy

- **No string replacement.** Expressions are tokenized, parsed into a real
  AST by a recursive-descent parser, and every transformation operates on
  that AST.
- **Every simplification step names a real law** (Identity, Domination,
  Idempotent, Complement, Double Negation, De Morgan's, Absorption,
  Implication, Biconditional) and includes a one-line justification. Rules
  are implemented as exact structural pattern matches — see
  `src/logic/laws.ts`.
- **The truth table is the ground truth.** The final "equivalent /
  not equivalent" verdict is always computed by exhaustively evaluating both
  original expressions over every variable assignment
  (`src/logic/truthTable.ts`), independent of whatever the symbolic
  simplifier managed to derive. If the simplifier cannot reduce both sides
  to an identical form (e.g. a case that needs the distributive law, which
  is not auto-applied to keep the rewrite system terminating and
  deterministic), the UI **says so explicitly** and reports that the
  equivalence was confirmed by the truth table instead of guessing.
- **65 automated tests** (`npm test`) cover the tokenizer, parser precedence,
  every individual law, semantic soundness of every rewrite step
  (brute-force checked against all variable assignments), the truth table
  builder, and full end-to-end equivalence checks — including the 6 mandated
  validation cases from the spec.

## Getting started

```bash
npm install
npm run dev       # start the dev server
npm run build     # type-check + production build to dist/
npm run preview   # preview the production build
npm test          # run the full test suite (vitest)
```

## Supported syntax

| Connective     | Accepted symbols     |
| -------------- | --------------------- |
| NOT            | `¬` `!` `~`            |
| AND            | `∧` `&` `&&`           |
| OR             | `∨` `\|` `\|\|`          |
| IMPLIES        | `→` `->`               |
| IFF            | `↔` `<->`              |
| Constants      | `T` `TRUE` / `F` `FALSE` (case-insensitive) |
| Variables      | letters, optionally followed by letters/digits/underscore, e.g. `P`, `Q1`, `Var_x` |
| Grouping       | `(` `)`                |

**Operator precedence** (loosest to tightest binding), exactly as required:

```
Biconditional  (loosest)
Implication              — right-associative
OR
AND
NOT
Parentheses / atoms      (tightest)
```

## Architecture

```
src/logic/
  types.ts        AST / token / error / result type definitions
  tokenizer.ts     source string -> Token[]
  parser.ts        Token[] -> AST (recursive descent, precedence-correct)
  formatter.ts      AST -> display string / LaTeX, variable collection
  evaluator.ts       AST + assignment -> boolean (ground-truth semantics)
  astUtils.ts        structural equality, canonical form, node builders
  laws.ts            one function per equivalence law (pattern match -> rewrite)
  simplifier.ts       fixpoint rewrite loop -> ordered list of named steps
  truthTable.ts        exhaustive truth table builder (independent verification)
  equivalence.ts        orchestrates parse -> simplify (both sides) -> truth
                         table -> final verdict, with honest fallback reporting
```

This mirrors the requested pipeline:
**Parser → AST → Simplification Engine → Law Matcher → Step Generator → Truth Table → Result.**

The UI (`src/components/*`, `src/App.tsx`) is a thin, purely presentational
layer over `checkEquivalence()` in `src/logic/equivalence.ts` — it never
invents or reorders results.

## Simplification strategy (and its honest limits)

The engine repeatedly scans the AST and applies, in priority order, the
first matching rule from `src/logic/laws.ts`:

1. Negation of a constant, Double Negation, De Morgan's (push ¬ inward)
2. Biconditional elimination (`P↔Q ≡ (P→Q)∧(Q→P)`), Implication elimination
   (`P→Q ≡ ¬P∨Q`)
3. Domination, Identity, Complement, Idempotent, Absorption

This is repeated to a fixpoint (no rule matches anywhere), so every
displayed step is a single, valid, named rewrite. Commutative and
associative law are used internally (e.g. to match `P ∨ ¬P` regardless of
operand order) and are documented in the in-app **law reference** panel.

Distributive-law expansion is **not** auto-applied during simplification
(freely mixing distribution with absorption can oscillate, and the spec asks
for a *deterministic, terminating* process). When two expressions are only
provably equivalent via distribution (e.g. `P ∧ (Q ∨ R)` vs
`(P ∧ Q) ∨ (P ∧ R)`), the app is explicit about this:

> "Symbolic simplification could not completely reduce the expressions to
> an identical form. Equivalence was verified using truth-table evaluation."

This is a deliberate design choice in favor of correctness: the app never
fabricates a symbolic proof it didn't actually perform.

## Error handling

Parsing failures are reported per-side with a specific, human-readable
reason — not a generic error:

- Empty expression
- Unbalanced parentheses (missing or extra)
- Missing operand
- Unsupported operator (e.g. `⊕`, `^`, `↑`, `↓`)
- Invalid syntax (e.g. two operands with no operator between them)
- Invalid variable name

## Testing

```bash
npm test
```

`src/logic/__tests__/equivalence.test.ts` includes the 6 mandated
validation cases:

1. `¬(P ∧ Q) ≡ ¬P ∨ ¬Q` → Equivalent
2. `P → Q ≡ ¬P ∨ Q` → Equivalent
3. `P ∧ Q ≡ P ∨ Q` → Not Equivalent
4. `P ∨ ¬P ≡ T` → Equivalent
5. `P ∧ ¬P ≡ F` → Equivalent
6. `¬(P ∨ Q) ≡ ¬P ∧ ¬Q` → Equivalent

`simplifier.test.ts` additionally brute-force verifies that **every single
rewrite step ever produced** preserves meaning across all possible variable
assignments — so an incorrect law could never silently ship.

## UI features

- LHS / RHS text inputs with an operator toolbar that inserts symbols at the
  cursor in whichever field was last focused
- Example problems (one click loads and solves)
- Step-by-step "proof ledger" for both LHS and RHS, each step showing the
  transformed expression (KaTeX), the law used, and a plain-English
  explanation
- Full truth table with per-row match indicator and a highlighted
  counterexample row when expressions are not equivalent
- Clear equivalence verdict banner
- Dedicated error panel for parse failures, per side
- Dark / light mode (persisted)
- Copy solution to clipboard, print/export via the browser's print dialog
- Collapsible law reference

## Tech stack

- React 19 + TypeScript
- Vite 8
- Tailwind CSS v4 (CSS-first `@theme` configuration, custom color tokens for
  light/dark mode)
- KaTeX / react-katex for mathematical notation
- Vitest + Testing Library for tests

## Project structure

```
propositional-logic-equivalence-calculator/
├── index.html
├── package.json
├── postcss.config.js
├── tsconfig.json / tsconfig.app.json / tsconfig.node.json
├── vite.config.ts
├── vitest.config.ts
├── README.md
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── index.css
    ├── logic/
    │   ├── types.ts
    │   ├── tokenizer.ts
    │   ├── parser.ts
    │   ├── formatter.ts
    │   ├── evaluator.ts
    │   ├── astUtils.ts
    │   ├── laws.ts
    │   ├── simplifier.ts
    │   ├── truthTable.ts
    │   ├── equivalence.ts
    │   └── __tests__/
    ├── components/
    │   ├── ExpressionInput.tsx
    │   ├── OperatorButtons.tsx
    │   ├── ExamplesPanel.tsx
    │   ├── StepsPanel.tsx
    │   ├── TruthTablePanel.tsx
    │   ├── ResultPanel.tsx
    │   ├── ErrorPanel.tsx
    │   ├── LawReference.tsx
    │   └── ThemeToggle.tsx
    └── hooks/
        └── useTheme.ts
```
