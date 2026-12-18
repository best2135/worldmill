<div align="center">
  <img src="docs/images/logo.svg" alt="WorldMill logo" width="112" height="112">
  <h1>WorldMill</h1>

  <p>
    <img src="https://img.shields.io/badge/Rust-Workspace-000000?logo=rust&logoColor=white" alt="Rust">
    <img src="https://img.shields.io/badge/GPU-wgpu%20%2B%20WGSL-0D9488" alt="wgpu + WGSL">
    <img src="https://img.shields.io/badge/API-Axum%20%2B%20WebSocket-2E7D32" alt="Axum + WebSocket">
    <img src="https://img.shields.io/badge/Cache-LRU%20%2B%20NVMe%20Zstd-4B5563" alt="LRU + NVMe Zstd">
    <img src="https://img.shields.io/badge/Web-WebGPU%20%2B%20TypeScript-3178C6?logo=typescript&logoColor=white" alt="WebGPU + TypeScript">
  </p>

  <p>
    <a href="#run-it-locally">Run locally</a> ·
    <a href="#how-it-fits-together">Workspace</a> ·
    <a href="#benchmarks">Benchmarks</a> ·
    <a href="#check-a-change">Checks</a> ·
    <a href="#documentation">Docs</a>
  </p>
</div>

WorldMill is a Rust and WebGPU procedural 3D world compiler and real-time spatial chunk streaming engine. A headless
`wgpu` GPU worker pool runs a 3-pass Surface Nets WGSL compute pipeline (`eval_density`, `build_vertices`,
`emit_indices`) to generate seamless terrain chunks with gradient normals, 3-tap SDF ambient occlusion, and six biomes,
then streams packed `WML1` binary frames over WebSockets directly into browser `GPUBuffer`s.

<p align="center">
  <img src="diagrams/04-worldmill-concrete-architecture.svg" alt="WorldMill concrete system architecture" width="860">
  <br>
  <em>End-to-end streaming architecture: frustum/LOD planner, headless wgpu worker slots, two-tier cache, and WebGPU explorer</em>
</p>

## Benchmarks

Measured on an RTX 4070 Ti SUPER (Vulkan, 4 GPU worker slots):

- **4,642 chunks/sec** and **10.87M triangles/sec** (`37,464` seamless Surface Nets triangles across 16 concurrent chunks in `3.45 ms`).
- **Zero-copy `WML1` binary WebSocket streaming** directly into browser `GPUBuffer`s, backed by an in-memory LRU cache (`WORLDMILL_MAX_MEM_CHUNKS`, default `1024`) and an atomic NVMe Zstd disk cache (`.worldmill-cache/`).

## Run it locally

You need Rust (with Vulkan/Metal/DX12 GPU support), Node.js, and a WebGPU-capable browser (Chrome, Edge, or Chromium).

1. Build the WebGPU frontend and start `worldmill-server`, which automatically serves `web/dist` at `http://127.0.0.1:8080`:

   ```bash
   (cd web && npm install && npm run build)
   cargo run --release -p worldmill-server
   ```

2. Or run in dev mode with Vite hot-reload (proxies `/ws` and `/api` to `:8080`):

   ```bash
   # Terminal 1: Rust + headless wgpu backend
   cargo run --release -p worldmill-server

   # Terminal 2: Vite WebGPU explorer at http://localhost:5173
   cd web && npm run dev
   ```

## How it fits together

| Component | Role |
|---|---|
| [`crates/worldmill-core`](crates/worldmill-core) | `ChunkCoord` (`24^3` cells: LOD 0 = `24m`, LOD 1 = `48m`), frustum/LOD priority planner (`compute_desired_chunks`), packed 32-byte GPU `Vertex`, and 40-byte header `WML1` binary codec. |
| [`crates/worldmill-gpu`](crates/worldmill-gpu) | Headless `wgpu` worker pool with FIFO slot leasing, non-blocking DMA readbacks, empty/below-bedrock short-circuiting, and the 3-pass WGSL compute pipeline (`shaders/surface_nets.wgsl`). |
| [`crates/worldmill-server`](crates/worldmill-server) | Tokio + Axum backend: `/ws` spatial streaming (`watch::channel` pose coalescing, mid-flight cancellation, single-flight deduplication, eviction lists), two-tier LRU + Zstd cache, and cancellable batch jobs (`/api/batch/jobs`, `/api/batch/bake`, `/api/stats`, bounded by `WORLDMILL_BATCH_CONCURRENCY`). |
| [`web/`](web) | Zero-framework TypeScript WebGPU 3D explorer with procedural sky dome, PBR-inspired biome shader, 5-octave Fresnel water plane (`y = -6.0`), live 2D HiDPI chunk minimap, camera presets (**Alpine Vista**, **Sky Arches**, **Crystal Caves**), and **LOD Tint** debug toggle. |

## Check a change

```bash
cargo test --workspace -- --nocapture    # unit tests and GPU chunk-generation benchmarks
```

## Documentation

- [diagrams/04-worldmill-concrete-architecture.svg](diagrams/04-worldmill-concrete-architecture.svg) ([Excalidraw source](diagrams/04-worldmill-concrete-architecture.excalidraw)): concrete system architecture
- [diagrams/01-rayforge-path-tracing-farm.svg](diagrams/01-rayforge-path-tracing-farm.svg): earlier concept exploration (path-tracing farm)
- [diagrams/02-shaderstream-gpu-vfx-engine.svg](diagrams/02-shaderstream-gpu-vfx-engine.svg): earlier concept exploration (GPU VFX streaming)
- [diagrams/03-worldmill-3d-asset-streaming.svg](diagrams/03-worldmill-3d-asset-streaming.svg): earlier concept exploration (3D asset streaming)
