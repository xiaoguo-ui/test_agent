## Cursor Cloud specific instructions

This is a Vue 3 + Vite frontend template project located in the `vue-template/` subdirectory. All development commands must be run from that directory.

### Quick reference

Standard commands are documented in `vue-template/README.md`. Key commands:

- `pnpm dev` — starts Vite dev server on http://localhost:3000
- `pnpm build` — production build to `dist/`
- `pnpm format` — run Prettier on `src/`

### Non-obvious caveats

- **ESLint flat config**: The project uses ESLint 10 with flat config (`eslint.config.js`). The `pnpm lint` script in `package.json` uses legacy flags (`--ext`, `--ignore-path`) that are incompatible with ESLint 10. To lint, run `npx eslint src/` directly instead of `pnpm lint`.
- **`@eslint/js` dependency**: The `eslint.config.js` imports `@eslint/js` which may not be listed in `package.json`. If linting fails with a module-not-found error for `@eslint/js`, install it: `pnpm add -D @eslint/js`.
- **esbuild build scripts warning**: pnpm may show a warning about ignored build scripts for `esbuild`. This does not affect Vite functionality — the dev server and builds work correctly without approving it.
- **No backend**: This is a frontend-only project. The proxy config in `vite.config.js` is commented out.
