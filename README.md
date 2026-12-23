# Marching Cubes WGSL

![Marching Cubes WGSL](assets/banner.jpg)

WebGPU/WGSL compute-shader marching cubes engine with a headless CPU reference implementation, Lorensen & Cline (1987) lookup tables, procedural scalar fields, and a Three.js geometry descriptor adapter.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![WebGPU](https://img.shields.io/badge/WebGPU-WGSL-cyan.svg)](https://www.w3.org/TR/webgpu/)

## Install

```bash
npm install marching-cubes-wgsl
```

Requires Node.js >= 20 (ESM). `@webgpu/types` is a peer dependency for TypeScript WebGPU definitions.

## Quick Start

### 1. WebGPU Compute Extractor

```ts
import { MarchingCubesExtractor } from 'marching-cubes-wgsl';

const adapter = await navigator.gpu.requestAdapter();
const device = await adapter!.requestDevice();

const extractor = new MarchingCubesExtractor({
  gridSize: [48, 48, 48],
  worldMin: [-1.2, -1.2, -1.2],
  worldMax: [1.2, 1.2, 1.2],
  isoLevel: 1.0,
  fieldMode: 'metaballs', // 'metaballs' | 'gyroid' | 'torus'
  maxVertices: 1_000_000,
});

await extractor.init(device);

// Dispatches @workgroup_size(8, 8, 8) compute pass and submits to device.queue
extractor.extract(performance.now() * 0.001);

// Storage + vertex buffer (32 bytes per vertex: position vec4f + normal vec4f)
const vertexBuffer = extractor.getVertexBuffer();

// Helper calculations
const vramBytes = extractor.calculateVRAMBytes();
const [wgX, wgY, wgZ] = extractor.calculateWorkgroups();

// Clean up GPU buffers when done
extractor.dispose();
```

### 2. Headless CPU Reference Marcher

```ts
import { CPUReferenceMarcher, MarchingMath } from 'marching-cubes-wgsl';

const mesh = CPUReferenceMarcher.extractMesh(
  (x, y, z) => MarchingMath.sampleMetaballs(x, y, z, 0.5),
  [32, 32, 32],
  [-1, -1, -1],
  [1, 1, 1],
  1.0
);

console.log(mesh.triangleCount, mesh.vertexCount);

const area = CPUReferenceMarcher.computeSurfaceArea(mesh);
const bbox = CPUReferenceMarcher.computeBoundingBox(mesh);
```

### 3. Procedural 3D Noise Fields

```ts
import { SimplexNoise3D, CPUReferenceMarcher } from 'marching-cubes-wgsl';

const noise = new SimplexNoise3D(42);
const mesh = CPUReferenceMarcher.extractMesh(
  (x, y, z) => noise.fbm(x * 2.0, y * 2.0, z * 2.0, 4),
  [32, 32, 32],
  [-1, -1, -1],
  [1, 1, 1],
  0.2
);
```

Also provides `noise.sample(x, y, z)`, `noise.billow(...)`, and `noise.ridged(...)`.

### 4. Three.js Geometry Adapter

```ts
import { ThreeMeshAdapter } from 'marching-cubes-wgsl';

const descriptor = ThreeMeshAdapter.createGeometryDescriptor(mesh);
descriptor.updateThreeGeometry(threeGeometry); // copies positions/normals into existing attributes

const fits = ThreeMeshAdapter.validateBufferCapacity(mesh, maxVertices);
const clamped = ThreeMeshAdapter.clampMeshToCapacity(mesh, maxVertices);
```

## Exported API

- **Classes**: `MarchingCubesExtractor`, `CPUReferenceMarcher`, `ThreeMeshAdapter`, `MarchingMath`, `SimplexNoise3D`
- **Lookup tables**: `EDGE_TABLE` (`Uint32Array`, 256 entries), `TRIANGLE_TABLE` (`Int32Array`, 4096 entries), `CORNER_OFFSETS`, `EDGE_CONNECTIONS`
- **WGSL shaders**: `densityFieldShader`, `marchingCubesShader`
- **Types**: `DensityFieldMode`, `GridConfig`, `MarchingMesh`, `MarchingTelemetry`

### `MarchingMath` static methods

- `interpolateEdge(p1, p2, val1, val2, isoLevel)`
- `sampleMetaballs(x, y, z, time?)`
- `sampleGyroid(x, y, z, scale?)`
- `sampleTorus(x, y, z, majorRadius?, minorRadius?)`
- `calcGradient(densityFn, x, y, z, eps?)`
- `computeTriangleArea(v0, v1, v2)`
- `isInsideBBox(point, min, max)`

## Development

```bash
npm install
npm run build   # tsc -> dist/
npm test        # vitest run
npm run benchmark
```

An interactive browser demo lives in [`examples/index.html`](examples/index.html).

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
