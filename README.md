# terrio-blood

A pure-[Blood](https://github.com/anomalyco/blood) (`v0.0.28`) port of [terrio](https://github.com/opengeos/terrio): geospatial raster, vector, and point cloud I/O with zero C dependencies and zero-import WebAssembly builds.

Documentation: **[https://blood.terrio.dev](https://blood.terrio.dev)**

## Status

This repository is the initial workspace scaffold for porting `terrio` to Blood. Coordinate reference systems are already ported in the companion repository [opengeos/terrio-crs-blood](https://github.com/opengeos/terrio-crs-blood) (41 `+proj=` methods, 13,922 embedded EPSG / ESRI / IAU 2015 CRSs, WKT1/WKT2/PROJJSON/GeoKeys, and NTv2/GeoTIFF shift grids).

## Workspace Layout

- `crates/terrio`: core geospatial library (`Bounds2`, `GeoTransform`, `PixelType`, `RasterDataset`, `Geometry`/`Feature`/`VectorLayer`, magic-byte & extension format detection, `std.sys.Fs`-scoped dataset probing).
- `crates/terrio_cli`: command-line interface (`terrio info`, `terrio formats`, `terrio --version`, `terrio --help`).
- `wasm/`: zero-import `wasm32-unknown-unknown` cdylib target (`terrio_wasm`).
- `docs/`: Zensical documentation site deployed to `https://blood.terrio.dev`.

## Quick Start

```sh
blood check
blood lint
blood test

blood run terrio_cli.main -- --help
blood run terrio_cli.main -- formats
blood build terrio_wasm --target wasm32-unknown-unknown --emit cdylib -o terrio.wasm
```

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the phased porting plan across CRS integration, raster drivers (GeoTIFF/COG), vector drivers (GeoJSON, GeoParquet, GeoPackage, Shapefile, FlatGeobuf), point clouds (LAS/LAZ/COPC), remote VFS, and CLI/WASM parity.

## License

MIT (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
