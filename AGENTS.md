# covdbg-vscode

Read [DEVELOPMENT.md](./DEVELOPMENT.md) before working in this checkout. It describes the contributor workflow; [README.md](./README.md) describes end-user behavior. Keep contributor documentation in DEVELOPMENT.md and user-facing documentation in README.md.

## Project layout

- This is the TypeScript covdbg VS Code extension for native Windows C++ coverage.
- `src/` contains extension code, including `src/runner/`, `src/mcp/`, `src/views/`, and `src/test/`.
- `scripts/` contains bundling, portable runtime download, and release validation scripts.
- `out/`, `test-out/`, and `coverage/` are generated outputs. The portable runtime archive lives in `assets/portable/`.

## Development and validation

Use the Node.js version in `.nvmrc` and npm scripts in `package.json` as the source of truth. Follow `.editorconfig`, `.prettierrc.json`, and `eslint.config.cjs` for style.

- Install dependencies with `npm ci`.
- `npm run compile` checks VS Code manifest versions, typechecks, and bundles the extension.
- `npm run build` additionally prepares the portable runtime, downloading a fresh portable archive on every build.
- `npm run watch` runs the watch bundler; F5 launches the VS Code Extension Development Host.
- For code changes, run relevant checks: `npm run typecheck`, `npm run lint`, and `npm test`. The test lifecycle compiles the extension and tests automatically.
- `npm run test:coverage` runs tests with coverage; `npm run format:check` checks formatting.
- PR validation also checks VS Code manifest versions, builds, and packages with `npm run package`. See `.github/workflows/pr.yml` for the full workflow.

Coverage viewing is independent of coverage execution. Full runner testing requires Windows and the covdbg runtime and license flow described in DEVELOPMENT.md.

## Releases

DEVELOPMENT.md describes the tag, the `Release VSIX` workflow, `VSCE_PAT` and `npm run release:check`. Around that:

- `PR Validation` runs only for pull requests into `main`. Cut a `release/X.Y.Z` branch off `develop` with `main` merged in: Dependabot merges straight into `main`, so `package.json` and the lockfile conflict; keep develop's newer pins.
- The ruleset on `main` needs an approving review from someone other than the PR author; squash merge only. Then tag `vX.Y.Z` on `main`.
- After the release, merge `main` back into `develop` (tree-identical, use `-X theirs`).
- The package bundles whatever covdbg `covdbg.com/download/latest` serves, with no version pin. Bump `covdbgBundledVersion` and release only once that download serves the matching covdbg.
- `VSCE_PAT` expires; track its expiry date.
- The Marketplace API shows a new version about 5 minutes after "Published". The extension host needs a restart after an in-place update ("No view is registered with id: covdbg.homeView" until then).
- A local `.vscode-test/` from e2e runs leaks into a locally packaged VSIX; CI packages are clean.
- `prettier --check` failures fail CI, even pre-existing ones.
- Any unknown `covdbg:` stdout line becomes a warning row in the Coverage view, so add new covdbg stdout progress lines to `PROGRESS_LINES` in `src/runner/runOutcome.ts`.
