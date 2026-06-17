Second of three PRs splitting up #8065, stacked on #8174. Adds the `@blueprintjs/icons/next` entrypoint and the static icon components consumers import directly.

## What's here

This adds a second icon pipeline next to the legacy one, with its own SVG sources, generator, generated tree, and published subpath. The result: `import { AirplaneIcon } from "@blueprintjs/icons/next"` resolves to a static, tree-shakeable React component. There's also a small legacy→next name-map utility for migration tooling. No runtime or dynamic loading is included here; that's deliberate, and we'll add it later if it earns its keep.

### The `@blueprintjs/icons/next` subpath

A nested `next/` entry (`next/package.json` + `next/index.d.ts`) makes the subpath resolve to the compiled generated tree. The type barrel lives physically at `next/index.d.ts` (rather than being a pure `package.json` redirect) so TypeScript auto-import emits the canonical `@blueprintjs/icons/next` specifier instead of a deep `lib/esm/next/generated` path. Runtime JS resolves via `main`/`module`; types resolve via the physical `.d.ts`.

### Static components

A new generator (`scripts/generate-next-icon-components.mjs`) reads the next SVG sources and writes one self-contained `.tsx` per icon, with the path data inlined as a `const` and a named export. Outlined icons export `<Name>Icon`; icons that also have a filled style export `<Name>FilledIcon` as well. Each component renders into `SvgIconContainerNext`, a thin `<svg>` wrapper (close to the legacy `SVGIconContainer`) that takes its color from `currentColor` and its size from a `size` prop. Since every icon is its own module with a named export, bundlers drop everything you don't import.

The generated tree (`src/next/generated/`, gitignored and produced at build time) contains:

- `components/*.tsx` - one module per icon/variant (`<Name>Icon`, plus `<Name>FilledIcon` where a filled variant exists)
- `components/index.ts` - a flat barrel re-exporting every component
- `manifest.ts` - `icons-next.json` validated and re-emitted as a typed const (`nextIconManifest`), plus the `NextIconName` string-literal union and `NextIconManifestEntry` type, which back search and the gallery
- `index.ts` - the package barrel for the `/next` subpath (components + manifest + container + a re-export of the main `@blueprintjs/icons` entry)

### How this differs from the legacy static pipeline

The legacy pipeline encodes size as two path sets in one component (separate 16px and 20px grids, switched at render time). The next pipeline encodes style as two separate components (outlined and filled), both drawn on a single 16px grid and scaled by the `size` prop. The two share the same overall shape (resources → generator → gitignored generated tree → `tsc` → `lib` → published entry), but the next one keeps its own source set, generated namespace, and subpath.

### Name-map utility

`getNextIconName()` / `LegacyToNextIconNameMap` (generated from `icons-name-map.json`) translate a legacy icon name to its next-generation equivalent (e.g. `add` → `circle-plus`). This is what a migration codemod can consume to rewrite legacy icon references.

### Verification

`icons:verify` now also checks `icons-next.json` and `icons-name-map.json` against the SVGs on disk: manifest entries are well-formed, `hasFilled` matches what's actually on disk, the manifest and the outlined directory line up both ways, every filled icon has an outlined counterpart, and every legacy icon maps to a real next icon.

### Docs & stories

Two smaller pieces ride along with the components: an `Icons/Next Icon Gallery` Storybook story (outlined / filled / compare) and a `next-icons` docs page with a searchable icon browser.

## Stack

1. assets + manifests (#8174)
2. **(this PR)** static icon components
3. dynamic `IconNext` component
