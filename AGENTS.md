# Repository Guidelines

## Project Structure & Module Organization

This repository has no application code or established directory layout yet. Put new source code in `src/`, tests in `tests/`, and static assets in `assets/` unless the chosen framework requires a different structure. Keep related code and tests easy to locate, and document any framework-specific layout in `README.md` when it is introduced.

## Build, Test, and Development Commands

There are currently no build, test, or local run commands. When adding a toolchain, provide a small, documented set of commands for setup, development, testing, and production builds. Record the exact commands in `README.md` and ensure they work from the repository root. For example, a Node.js project might expose `npm run dev`, `npm test`, and `npm run build` through `package.json`.

## Coding Style & Naming Conventions

Follow the conventions of the language and framework introduced to the project. Use consistent indentation within each file, descriptive names, and one naming style per kind of item (for example, `snake_case` for Python modules or `kebab-case` for web assets). Add a formatter and linter with shared configuration before style differences become widespread. Run both before submitting changes.

## Testing Guidelines

No test framework or coverage threshold is configured. Add tests alongside the first functional code and document how to run them. Name tests for the behavior they check, such as `test_invalid_input.py` or `invalid-input.test.ts`. Cover successful behavior, expected failures, and regressions for each change.

## Commit & Pull Request Guidelines

There is no Git history from which to infer an existing commit convention. Use short, imperative commit subjects, such as `Add input validation`. Keep each pull request focused. Include a summary, testing performed, and any relevant issue link; add screenshots when changing a visual interface. Update documentation when commands, configuration, or behavior change.
