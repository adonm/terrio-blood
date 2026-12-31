# Installation

## Prerequisites

- **Blood toolchain (`v0.0.28`)**: native builds require **Clang 16+** (`$BLOOD_CC`); browser WebAssembly builds require `wasm-ld`.
- **Git** to clone the repository.

## Install Blood

On macOS (arm64) or Linux (x86-64-v3 / arm64):

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Clone and Verify

```sh
git clone https://github.com/opengeos/terrio-blood.git
cd terrio-blood

blood check
blood lint
blood test
```

## Build Native CLI and WebAssembly

```sh
# Native CLI binary
blood build terrio_cli.main -o terrio

# Zero-import browser WebAssembly module
blood build terrio_wasm --target wasm32-unknown-unknown --emit cdylib -o terrio.wasm
```

## Build Docs Locally

```sh
uv venv --python 3.12
uv pip install -r requirements_docs.txt
.venv/bin/zensical serve
```
