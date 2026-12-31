# terrio-blood

**terrio-blood** is a pure-[Blood](https://github.com/anomalyco/blood) (`v0.0.28`) port of [terrio](https://github.com/opengeos/terrio): geospatial raster, vector, and point cloud I/O without C dependencies, targeting native binaries, WASI, and zero-import browser WebAssembly.

## Current State

- **Workspace scaffold**: ready with `crates/terrio` (core types, `GeoTransform`, `Bounds2`, raster/vector data models, format detection), `crates/terrio_cli` (`terrio info`, `terrio formats`), and `wasm/` (zero-import `wasm32-unknown-unknown` cdylib).
- **CRS engine**: already ported with full feature parity in [opengeos/terrio-crs-blood](https://github.com/opengeos/terrio-crs-blood) ([crs-blood.terrio.dev](https://crs-blood.terrio.dev)): 41 `+proj=` methods, 13,922 embedded EPSG/ESRI/IAU 2015 CRSs, WKT1/WKT2/PROJJSON/GeoKeys, and NTv2/GeoTIFF shift grids.

## Quick Example

```sh
blood check
blood lint
blood test

blood run terrio_cli.main -- formats
blood run terrio_cli.main -- info path/to/file.tif
```

## Next Steps

- [Installation](installation.md): install Blood (`v0.0.28`) and build the workspace.
- [Command Line (CLI)](cli.md): available subcommands in the scaffold.
- [Architecture](architecture.md): workspace layout and Blood capability boundaries.
- [Roadmap](roadmap.md): phased porting milestones from `terrio`.
