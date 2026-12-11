# Evangelion UI (EVA-UI) — source snapshot

Public snapshot of the MIT-licensed [Evangelion UI](https://www.ff.bio/ui/evangelion) source, assembled from the author's public shadcn registry (<https://www.ff.bio/r/registry.json>).

- Upstream: <https://www.ff.bio/ui/evangelion>
- Author: Soham Waychal
- Registry: <https://www.ff.bio/r/registry.json>
- License: MIT (see [LICENSE](LICENSE))

This is a snapshot, not the upstream project. Upstream remains the source of truth.

## What's in this repo

- `components/evangelion/` — 49 source files: the EVA-UI base (`shell.tsx`, `theme.tsx`, `fonts.ts`, `sfx.ts`, styles) plus the components and blocks whose contents ship in the public registry (telemetry charts, hex field, connectors, flow, sync, emergency, and the optional post-processing shaders).
- `registry/` — the 48 registry item manifests, including the 26 items that carry file contents and the 22 stubs whose docs say to copy markup manually.
- `registry.json` — the upstream registry index.

## What's not included

The registry exposes 41 component entries, but only 26 items contain file contents. For the other 22 (button, input, dialog, tooltip, and similar), the registry has no files and the docs say to copy the markup manually from each component page. Those sources are therefore not vendored here; the stubs and their upstream docs links are included so you can fetch them from the original.

## Usage

This is a source snapshot, not a published npm package. To use it, install the `@ui-sdk/*` primitives listed in `package.json`, drop `components/evangelion/` next to your app, and wrap your UI in `EvaShell` (see the upstream docs for theming and install commands).

## License

MIT. See [LICENSE](LICENSE). The MIT license covers the code; it does not grant trademark or other rights in the Evangelion franchise.