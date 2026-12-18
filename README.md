<div align="center">

```
 ▄▄▄▄  ▄▄▄▄▄ ▄▄  ▄▄ ▄▄▄▄ ▄▄▄▄▄▄ ▄▄▄▄  ▄  ▄ ▄▄▄▄ ▄▄▄▄▄▄
█ ▄▄▄ █▄▄▄  ███▄█▀ █▄▄▄   █▄▄█  █▄▄█▀ █  █ █▄▄▄   █▄▄█
 ▀▀▀▀ ▀▀▀▀▀ ▀▀  ▀▀ ▄▄▄█   ▀▀    ▀▀ ▀▀  ▀▀  ▄▄▄█   ▀▀
```

# ▶ GenStruct

**Generative Structure · Interactive 3D Topology Optimization in your browser**

![Single file](https://img.shields.io/badge/single--file-HTML-22c55e?style=flat-square&labelColor=000)
![Runs locally](https://img.shields.io/badge/runs-100%25%20local-22c55e?style=flat-square&labelColor=000)
![No dependencies](https://img.shields.io/badge/dependencies-none-22c55e?style=flat-square&labelColor=000)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square&labelColor=000)

*Pick a load case, press play, and watch a solid block carve itself into an efficient structure.*

</div>

---

## ✦ What is GenStruct?

GenStruct is a **self-contained web app** that runs 3D structural topology optimization (SIMP) entirely on your own device. Open one HTML file, and the finite-element solver runs in a Web Worker, with no server, no install, no upload and no account. Nothing leaves your machine.

It is built for **teaching, exploration and early-stage design**: architects, engineers and students can see how material wants to flow from loads to supports, then sculpt their own model and export it.

## ✦ Features

| | |
|---|---|
| **Solver** | 3D SIMP, 8-node hexahedral elements, density filter, optimality-criteria update, matrix-free Jacobi-preconditioned PCG |
| **Objectives** | Minimum compliance · minimax compliance over several load cases · stress minimization (p-norm von Mises) · compliant mechanism (force inverter) |
| **Robust design** | Eroded / nominal / dilated projection for feature-size control |
| **Porous infill** | Bone-like local-density limit |
| **Presets** | Cantilevers, bridges, corner torsion, canopy, long-span roof, tall tower (wind), hanging structure, quadcopter drone frame, compliant mechanism |
| **Sculpt 3D** | Click directly in 3D space to add or remove voxels, paint supports and loads (6 directions), brush size, Z-mirror, undo/redo |
| **Draw 2D** | Paint a front-view profile and extrude it along Z |
| **STL** | Import a mesh as the design domain · export the result |
| **FEM analysis mode** | Von Mises stress, displacement, or tension/compression maps with a colorbar |
| **Two views at once** | Voxel on the left, smooth "fluid" surface (surface nets) on the right |
| **UI** | Black-and-green VHS look, Indonesian–Sundanese ⇄ English switch |

## ✦ Quick start

1. Download **`GenStruct.html`**.
2. Double-click it. Any modern browser works (Chrome, Edge, Firefox, Safari).
3. Choose **Kasus preset** and press play, or switch to **Model sorangan** and sculpt your own.

That's it. There is nothing to build.

## ✦ How to use

**Preset cases**
Pick a case, set the resolution and volume fraction, and watch it evolve. Turn on *Aktifkeun moda analisis FEM* to colour the result by stress, displacement or tension/compression.

**Sculpt your own model**
`Model sorangan → Pahat 3D`
- **Left-click / drag** to add, erase, or mark supports (lime) and loads (red)
- **Right-drag**, **Shift+drag** or the **Orbit** tool to rotate; scroll to zoom
- Press **Optimasi ▶** to optimize your shape

## ✦ Under the hood

```
 sculpt / draw / STL ──► voxel domain ──► SIMP optimizer (Web Worker)
                                              │
              density filter ◄─ OC update ◄─ sensitivities ◄─ PCG solve (K u = f)
                                              │
                          voxel view  ◄───────┴───────►  fluid view
```

- Elements: trilinear hexahedra with 2×2×2 Gauss integration, ν = 0.3
- Penalization p = 3, E_min = 1e-6; PCG with warm start
- The UI stays responsive because the solver never runs on the main thread

## ✦ Honest limitations

GenStruct is an educational and exploratory tool, not a certified analysis package.

- No multigrid solver yet, so large grids are slow on modest devices
- Stress is minimized as a p-norm objective, not enforced as a hard constraint
- The porous infill is a heuristic local-density limit
- Tension-only structures (cables, membranes) are not truly modelled; the "hanging" preset and tension/compression colouring only hint at them
- Results are in relative units (unit load, unit modulus), not absolute stresses

## ✦ Roadmap ideas

- [ ] Geometric multigrid solver for much larger grids
- [ ] Cable / ground-structure mode for tension-only forms
- [ ] True stress constraints
- [ ] Remember language and settings between sessions

## ✦ Author

**Galuh Kresnadian Tedjawinata**
Lecturer, Department of Architecture, **Parahyangan Catholic University** (UNPAR)

Research: parametric design, computational architecture, structural optimization and low-carbon modular construction.

## ✦ License

Released under the **MIT License** · © 2026 Galuh Kresnadian Tedjawinata

<div align="center">

`▶ PLAY · TOPOPT 3D`

</div>
