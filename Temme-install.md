# Installation

There are several ways to get **Temme**, depending on how you want to use it.

## Package manager

The current published package name is scoped, so install it like this:

```bash
# Using npm
npm install @eoussama/temmejs

# Using pnpm
pnpm add @eoussama/temmejs

# Using yarn
yarn add @eoussama/temmejs
```

Bower is not part of the current supported workflow.

## CDN

Temme can also be consumed in the browser through a CDN if you target a browser-ready build.

For package details and version targeting, refer to jsDelivr:

- `https://www.jsdelivr.com/package/npm/@eoussama/temmejs`

If you are using this repository directly, the browser-ready bundle used by the docs is generated locally at:

```text
docs/assets/js/lib/temme.js
```

## Manual download

If you prefer downloading artifacts manually, use the GitHub releases pages:

- latest release: `https://github.com/EOussama/temmejs/releases/latest`
- all releases: `https://github.com/EOussama/temmejs/releases`

## Build it yourself

If you want to build Temme yourself, clone the repository and install dependencies:

```bash
git clone https://github.com/EOussama/temmejs.git
cd temmejs
pnpm install
```

Then run:

```bash
pnpm prod
```

This will build the package outputs and generate the browser-ready docs bundle.
