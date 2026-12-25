# Evangelion UI (EVA-UI) — source snapshot

Public snapshot of the MIT-licensed [Evangelion UI](https://www.ff.bio/ui/evangelion) source, assembled from the author's public shadcn registry (<https://www.ff.bio/r/registry.json>).

- Upstream: <https://www.ff.bio/ui/evangelion>
- Author: Soham Waychal
- Registry: <https://www.ff.bio/r/registry.json>
- License: MIT (see [LICENSE](LICENSE))

This is a snapshot, not the upstream project. Upstream remains the source of truth. Last synced: 2026-12-25.

## What's in this repo

- `components/evangelion/` — 52 source files: the EVA-UI base (`shell.tsx`, `theme.tsx`, `fonts.ts`, `sfx.ts`, styles) plus the components and blocks whose contents ship in the public registry (telemetry charts, hex field, topographic map, connectors, flow, sync, emergency, and the optional post-processing shaders).
- `registry/` — the 49 registry item manifests, including the 27 items that carry file contents and the 22 stubs whose docs say to copy markup manually.
- `registry.json` — the upstream registry index.

## Coverage

The registry lists 42 component entries. Only 27 items contain file contents, so this snapshot vendors those 52 files (the base plus the telemetry/blocks and optional post-processing shaders). The other 22 entries are registry stubs with no files: their docs describe them as styled markup on `@ui-sdk/react` primitives and point to the docs page for the markup. Those pages publish usage examples rather than implementations, so there is no additional component source to vendor. The styles for most of them are already in the base CSS (`evangelion.css` / `evangelion-themes.css`), and the stubs are included for reference.

## Usage

This is a source snapshot, not a published npm package. To use it, install the `@ui-sdk/*` primitives listed in `package.json`, drop `components/evangelion/` next to your app, and wrap your UI in `EvaShell` (see the upstream docs for theming and install commands).

`package.json` pins `three` and `@types/three` to 0.188.0 instead of the 0.170.0 in the upstream manifests, because `vgpu@0.6.0` has a peer range of `three >=0.180.0 <0.200.0` and npm refuses to install the upstream pair. The manifests in `registry/` are left as upstream publishes them.

## License

MIT. See [LICENSE](LICENSE). The MIT license covers the code; it does not grant trademark or other rights in the Evangelion franchise.