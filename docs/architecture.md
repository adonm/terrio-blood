# Architecture

`terrio-blood` is structured as a multi-member Blood workspace (`workspace.blood`) mirroring the crate split of [opengeos/terrio](https://github.com/opengeos/terrio).

## Workspace Layout

```text
terrio-blood/
├── workspace.blood            # Workspace members: crates/terrio, crates/terrio_cli, wasm
├── crates/
│   ├── terrio/                # Core geospatial library (`terrio`)
│   │   ├── package.blood
│   │   └── src/
│   │       ├── error.blood    # TerrioError enum
│   │       ├── types.blood    # Bounds2, GeoTransform, PixelType, DriverKind, DatasetInfo
│   │       ├── raster.blood   # RasterBand, Window, RasterDataset
│   │       ├── vector.blood   # Geometry, Feature, FieldValue, VectorLayer
│   │       ├── format.blood   # Magic-byte & extension format detection + Fs probe
│   │       └── terrio_tests.blood
│   └── terrio_cli/            # Command-line interface (`terrio_cli`)
│       ├── package.blood
│       └── src/
│           ├── main.blood
│           └── cli_tests.blood
├── wasm/                      # Zero-import browser WebAssembly package (`terrio_wasm`)
│   ├── package.blood
│   └── src/
│       └── wasm.blood
└── docs/                      # Zensical documentation source (blood.terrio.dev)
```

## Design Principles

- **Explicit capability boundaries**: filesystem I/O is isolated behind Blood's `needs { std.sys.Fs }` effect, keeping format parsers pure and testable in-memory via `provide { std.sys.MemFs }`.
- **Zero-import WebAssembly**: `crates/terrio` avoids host-only FFI so `wasm/` compiles cleanly to `wasm32-unknown-unknown --emit cdylib` with zero host imports.
- **Modular CRS engine**: coordinate reference system transforms are developed in [opengeos/terrio-crs-blood](https://github.com/opengeos/terrio-crs-blood) and integrated into `terrio-blood` in Phase 1.
