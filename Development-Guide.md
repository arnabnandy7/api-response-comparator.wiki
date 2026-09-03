# Development Guide

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run build` | Production build and Next.js type validation. |
| `npm run start` | Serve a production build. |
| `npm run lint` | Run ESLint. |
| `npm test` | Run Vitest once. |
| `npm run test:coverage` | Run tests with V8 coverage. |

## Workflow

1. Create a branch for one focused change.
2. Read affected source and tests first.
3. Keep comparison/parsing in `src/lib` and shared shapes in `src/types`.
4. Add mirrored tests under `test/` and preserve accessibility and themes.
5. Run `npm test`, `npm run lint`, and `npm run build`.
6. Update documentation when behavior changes.

## Invariants to preserve

- Any two environments work; the first populated Dev/QA/Prod input is baseline.
- Inactive environments create no differences.
- Different diff types at one path remain separate rows.
- JSON, URL, and cURL actions use independent input/loading state.
- cURL is never shell-executed; proxy security controls remain enforced.
- Reset invalidates in-flight responses.
- Copy/download uses the full result, not the filtered view.

Use Vitest and React Testing Library; query UI by role, label, or text. Stub
Undici/browser `fetch` at the transport boundary. Cover two-source permutations,
mixed outcomes, and input-mode isolation.

`postinstall` applies `patch-package`; npm overrides pin patched `postcss` and
`uuid`. Change these only when updates make them unnecessary and audit, tests,
lint, and build remain clean.

## Pull request checklist

- [ ] Focused change with tests
- [ ] Two-source behavior preserved
- [ ] Transport and proxy boundaries preserved
- [ ] Accessibility and themes preserved
- [ ] Tests, lint, and build pass
- [ ] Documentation updated

See repository [CONTRIBUTING.md](https://github.com/arnabnandy7/api-response-comparator/blob/main/CONTRIBUTING.md).

