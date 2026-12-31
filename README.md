# Aoi Boolean Calculator

A lightweight, browser-based Boolean algebra calculator. Enter a Boolean expression, simplify it, and follow the transformations that lead to the result.

**No installation or build step is required.** The calculator runs directly in your browser.

## Features

- **All letters A–Z** — use any uppercase or lowercase letter as a Boolean variable.
- **Flexible notation** — supports NOT, AND, and OR using common Boolean algebra symbols.
- **Step-by-step simplification** — displays the expression after each grouped transformation and names the Boolean law being applied.
- **Clear final answer** — the simplified expression is shown separately from the working.
- **Exact minimization for up to 8 variables** — compares minimum sum-of-products (SOP) and product-of-sums (POS) forms, then chooses the form with fewer literals, followed by fewer terms.
- **Equivalence verification** — checks the original and final expressions against all input combinations when there are no more than 20 variables.
- **Copy answer** — copy the final expression to your clipboard.
- **Responsive dark interface** — works on desktop and mobile browsers.

## Use it

Open the calculator:

**[Launch Aoi Boolean Calculator](https://boyyyyyy19.github.io/Aoi-Boolean-calculator/)**

1. Enter a Boolean expression.
2. Select **Simplify expression**.
3. Read the **Final simplified answer**.
4. Review **Step-by-step work** to see the transformations and laws used.

Use **Load example** to try the included expression, or **Clear** to start over.

## Expression syntax

| Operation | Supported notation | Example |
|---|---|---|
| NOT | Apostrophe, exclamation mark, or tilde | A', !A, ~A |
| AND | Adjacency, *, ·, or & | AB, A*B, A·B |
| OR | + or vertical bar | A+B, A|B |
| Grouping | Parentheses | (A+B')C |

AND has higher precedence than OR. Parentheses can be used to make the intended order explicit.

For example, (A+B')C means (A OR NOT B) AND C.

Variable names are case-insensitive and are normalized to uppercase.

## How simplification works

Aoi uses two approaches depending on the number of distinct variables:

- **Up to 8 variables:** it evaluates the truth table, finds prime implicants, and searches for a minimum SOP cover. It also derives a POS candidate and compares the two forms.
- **More than 8 variables:** it uses algebraic simplification rules, including normalization, duplicate removal, complements, absorption, factoring, and the consensus theorem. This path is not guaranteed to find the globally smallest possible expression.

The step display groups consecutive rewrites that use the same law so the solution is easier to follow.

## Verification and limits

- For up to **8 variables**, the calculator performs exact minimization using its current SOP/POS search.
- For up to **20 variables**, it can exhaustively compare the original and final expressions across every possible input combination.
- Above **20 variables**, exhaustive equivalence verification is skipped to avoid an impractical number of evaluations.
- For more than **8 variables**, the algebraic simplification path may produce a valid simplified expression without proving that it is globally minimal.

The number of truth-table combinations is 2^n, where n is the number of distinct variables. As a result, exhaustive verification becomes more expensive as the variable count grows.

## Run locally

1. Download or clone this repository.
2. Open index.html in a modern web browser.

There are no external libraries, package installs, or build tools required.

## Project structure

    Aoi-Boolean-calculator/
    └── index.html   # Calculator interface, parser, simplifier, and verification

## Contributing

Suggestions, bug reports, and improvements are welcome. Please include a sample expression and the expected result when reporting a calculation issue.

## License

No license is currently specified for this repository. Contact the repository owner before redistributing or reusing the code.
