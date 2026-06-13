# Build

Building Temme locally is straightforward. Run:

```bash
pnpm prod
```

That command will:

- remove previous build artifacts from `dist` and `build`
- build the distributable package with `tsup`
- generate the browser-ready documentation bundle at `docs/assets/js/lib/temme.js`

## Available scripts

| Command          | Description |
|------------------|-------------|
| `pnpm clean`     | Deletes the `dist` and `build` folders. |
| `pnpm build`     | Builds the package outputs into `dist` using `tsup`. |
| `pnpm dev`       | Runs `tsup` in watch mode for development. |
| `pnpm build:docs`| Builds the browser bundle used by the docs website. |
| `pnpm prod`      | Runs `clean`, `build`, and `build:docs`. |
| `pnpm test`      | Runs the unit test suite. |
| `pnpm typecheck` | Runs TypeScript type checking without emitting files. |
| `pnpm lint`      | Runs the linter. |
| `pnpm lint:fix`  | Runs the linter and applies automatic fixes where possible. |

# Summary

**Temme** gives you a declarative, object-based way to generate HTML with JavaScript.

If you want to create DOM structures from data, reuse node definitions through templates and references, and avoid verbose manual DOM code, **Temme** provides a compact and flexible approach that matches the current library API and behavior.
