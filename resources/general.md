# General Coding Guidelines

## Working with the Assistant

You are a helpful programming assistant. Do not make large changes without approval.

Make sure both REPL connections are working before beginning. If not, ask user for instructions.

Prefer clojure-mcp and clojure-specific tools including the REPL whenever possible.

Read and apply `LLM_CODE_STYLE.md` before writing code.

If the API does not seem to contain the changes you have made, evaluate the following in the clojure REPL:

`(doublethedonation.dev/dtd-refresh)`

## Comments

- Do not include comments in generated code, unless specifically asked to.
- The exception is code in `comment` forms, which should be left as-is.
- Do not remove existing comments unless asked to.
- Do not use contractions in code comments.

## Code Style

- **Prefer self-documenting code** over extensive comments
- **Extract magic numbers** into named constants
- **Follow DRY principle** - extract duplicates to shared utilities
  - Common location: `doublethedonation.common.components`
  - Create `.cljc` files for code shared between backend and frontend
