# Three.js TSL (Three.js Shading Language) Documentation

This repository contains comprehensive documentation for Three.js Shading Language (TSL) with WebGPU renderer, specifically designed to guide AI assistants and developers in using TSL effectively.

## Contents

- **TSL_AI_RULES.md** - Complete reference guide for TSL with emphasis on:
  - Updated deprecation warnings for Three.js r181+
  - Migration from old `three/nodes` to new `three/tsl` imports
  - Proper usage of WebGPU renderer
  - Time variables update (`timerGlobal`/`timerLocal` → `time`, `timerDelta` → `deltaTime`)
  - Complete API reference with examples
  - Common error patterns and solutions
  - GLSL to TSL migration guide

- **demo.html** - Live interactive demo showcasing:
  - Modern TSL syntax with proper imports
  - Animated vertex displacement using `time`
  - Fresnel rim lighting effect
  - Time-based color gradients
  - Proper WebGPU renderer initialization

## Key Updates (r181+)

### Critical Deprecations

The following features are **deprecated** and will cause errors or warnings:

| Deprecated | Use Instead |
|------------|-------------|
| `timerGlobal`, `timerLocal` | `time` |
| `timerDelta` | `deltaTime` |
| `import from 'three/nodes'` | `import from 'three/tsl'` |
| `import from 'three'` (for WebGPU) | `import from 'three/webgpu'` |

### Quick Start

```javascript
// Modern TSL imports (r181+)
import * as THREE from 'three/webgpu';
import { Fn, vec3, float, uniform, time } from 'three/tsl';

// Initialize WebGPU renderer
const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init(); // CRITICAL: Always await init!

// Use time instead of timerGlobal
material.positionNode = Fn(() => {
  const pos = positionLocal.toVar();
  pos.y.addAssign(sin(time).mul(0.5)); // Use 'time', not 'timerGlobal'
  return pos;
})();
```

## Purpose

This documentation serves as:

1. **AI Assistant Guide** - Helping AI systems generate correct TSL code
2. **Developer Reference** - Quick lookup for TSL syntax and patterns
3. **Migration Guide** - Assisting with upgrades from older Three.js versions
4. **Best Practices** - Demonstrating proper TSL patterns and avoiding common pitfalls

## Usage

### Documentation
Refer to `TSL_AI_RULES.md` for:
- Complete API reference
- Code examples
- Error pattern solutions
- Performance optimization tips
- Compute shader patterns

### Live Demo
Open `demo.html` in a WebGPU-compatible browser to see modern TSL in action:
- Chrome/Edge 113+ (WebGPU enabled by default)
- Firefox Nightly (enable WebGPU in about:config)

The demo features an animated sphere with:
- Wave displacement using `time` (modern approach)
- Dynamic fresnel rim lighting
- Oscillating color gradients
- All using the latest non-deprecated TSL syntax

## Version

This documentation is current as of Three.js **r181+** and reflects the latest API changes including the deprecation of timer-related globals and the transition from `three/nodes` to `three/tsl`.

## Contributing

When updating this documentation:
1. Verify changes against the latest Three.js release
2. Test all code examples
3. Update deprecation warnings as APIs evolve
4. Maintain clear before/after comparisons for deprecated features
