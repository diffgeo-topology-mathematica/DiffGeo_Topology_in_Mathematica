# Elements of Topology, Differential Geometry and General Relativity for Physicists: A Mathematica-based Tutorial Approach

*Supplementary Mathematica notebooks for the book of the same title.*
[arxiv:2608.23266](https://arxiv.org/abs/2608.23266)

This repository collects the **Wolfram Mathematica** notebooks that accompany the book
*Elements of Topology, Differential Geometry and General Relativity for Physicists: A Mathematica‑based
Tutorial Approach*. They illustrate, compute, and visualize the ideas developed in the text — from open
covers, homotopy, manifolds and exterior calculus to curvature tensors, geodesics, Lie groups, the Hopf
fibration and Berry curvature. Each notebook is self‑contained and is meant to be read and run
cell‑by‑cell alongside the corresponding material in the book.

> Developed and tested with **Mathematica 12.3**. All required add‑on packages are bundled in
> [`Packages/`](Packages) — no separate installation is needed.

---

## Contents

- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Repository layout](#repository-layout)
- [Notebook index](#notebook-index)
- [Bundled packages & credits](#bundled-packages--credits)
- [Notes](#notes)
- [How to cite](#how-to-cite)
- [License](#license)

---

## Requirements

- **Wolfram Mathematica 12.3** (recommended). Most notebooks also run in later versions, but the bundled
  packages were checked against 12.3.
- A working LaTeX + Ghostscript installation is required **only** for `Visualize_Berry_curvature_z.nb`,
  which uses the [MaTeX](https://github.com/szhorvat/MaTeX) package for typeset plot labels.

## Getting started

1. Clone the repository (keeping the `Packages/` folder next to the notebooks):
   ```bash
   git clone git@github.com:diffgeo-topology-mathematica/DiffGeo_Topology_in_Mathematica.git
   ```
2. Open any notebook in Mathematica and evaluate it top‑to‑bottom (**Evaluation ▸ Evaluate Notebook**).

Notebooks that need an add‑on package load it from the local `Packages/` folder using a relative path,
so **run them from their location inside the repository** (the loader relies on `NotebookDirectory[]`).
The typical first cells look like:

```mathematica
SetDirectory[NotebookDirectory[] <> "/Packages/"];
<< DifferentialForms.m           (* or  << Ricci.m ,  << Difform.m  *)
```

and for the tensor‑calculus notebooks:

```mathematica
SetDirectory[NotebookDirectory[] <> "/Packages/RGTC/"];
Get["EDCRGTCcode.m"];
```

## Repository layout

```
DiffGeo_Topology_in_Mathematica/
├── *.nb                      # 47 topic notebooks (see index below)
└── Packages/                 # bundled add-on packages (third-party; see credits)
    ├── Ricci.m
    ├── DifferentialForms.m
    ├── Difform.m
    └── RGTC/
        ├── EDCRGTCcode.m      # EDC + RGTC tensor-calculus package
        └── RGTC.nb, ...       # its manual / helper notebooks
```

## Notebook index

### Topology
| Notebook | Topic |
|---|---|
| `Topology.nb` | Finite topological spaces: the topology axioms (`IsTopologyQ`), connectedness (`IsConnectedQ`), and open covers |
| `topspacediag_nelements.nb` | Topologies on an n-element set: random collections of subsets of {1, …, n}, testing which of them are topologies |
| `Cover.nb` | Open covers: testing whether a collection of sets covers a given set |
| `Heine Borel.nb` | The Heine–Borel theorem / compactness |
| `Homotopy.nb` | Homotopy of paths and maps |

### Manifolds, maps & vector fields
| Notebook | Topic |
|---|---|
| `Manifold_examples.nb` | Worked examples of manifolds and charts |
| `Stereographic_Projection.nb` | Stereographic projection of the sphere |
| `Tangent_space.nb` | Tangent spaces: links to related Wolfram Demonstrations |
| `Tangent_vector.nb` | Tangent vectors and their action on functions |
| `Vector_fields.nb` | Vector fields and their visualization |
| `Vector-calculus.nb` | Grad/div/curl and classical vector calculus |
| `Integral_curve.nb` | Integral curves of vector fields |
| `localflow.nb` | Local flow of a vector field: solving ∂f/∂t = v(f) by pulling back the initial data along the flow |
| `torus-vector-field.nb` | Vector fields on the torus |

### Differential forms & exterior calculus
| Notebook | Topic |
|---|---|
| `Exterior-derivative.nb` | The exterior derivative `d` |
| `Forms.nb` | Differential forms and the wedge product |
| `Hodge.nb` | Hodge star, duals, and orientation |
| `mukhi.nb` | Hodge star of forms on ℝ³ (the cross product as a Hodge dual) |
| `exactform.nb` | Closed vs. exact forms |
| `Stokesexamples.nb` | Generalized Stokes' theorem: volumes, fluxes, chains & boundaries |
| `Metric3d.nb` | Metrics, inner products of vectors and 1‑forms |
| `Push_forward.nb` | Pushforward of a vector by a map (Jacobian action `J·v`) |
| `pullback-1.nb` | Pullback of differential forms under coordinate maps |
| `SphericalCoordinates.nb` | Spherical coordinates via an orthonormal coframe (uses `Difform`) |
| `Maxwell.nb` | Maxwell's equations in the language of differential forms |

### Lie derivatives
| Notebook | Topic |
|---|---|
| `LieDerivative.nb` | Lie derivative of functions, vectors and forms |
| `Lie_Derivative_Schutz.nb` | Lie brackets & derivatives following Schutz (uses `Ricci`) |
| `Tensor-Lie.nb` | Lie derivatives of higher‑rank tensors (uses `Ricci`) |

### Connections, curvature & general relativity
| Notebook | Topic |
|---|---|
| `connection-curvature-test.nb` | Cartan's structure equations, connection & curvature forms (uses `Ricci`) |
| `riemann-ricci-scalar.nb` | Riemann/Ricci tensors, scalar curvature, Bianchi identities (uses `Ricci`) |
| `christoffel-curvature-geodesic-einstein.nb` | Christoffels, curvature, geodesics and the Einstein tensor |
| `schwarzschildmetric.nb` | Deriving the Schwarzschild metric from the vacuum equations (uses `Difform`) |
| `Schwarzschild_tensors.nb` | Curvature tensors of the Schwarzschild solution |
| `FRW.nb` | FRW cosmology: Friedmann equations (uses `EDCRGTC`) |
| `SchwarzschildGeodesic.nb` | Geodesics of the Schwarzschild spacetime (uses `EDCRGTC`) |
| `Geodesic_example_2D.nb` | Geodesics on a 2‑D (flat) example (uses `EDCRGTC`) |
| `PolarGeodesic2D.nb` | Great‑circle geodesics of the unit 2‑sphere (uses `EDCRGTC`) |

### Lie groups & linear algebra
| Notebook | Topic |
|---|---|
| `Introduction to SU2.nb` | The group SU(2), its algebra and representations |
| `Introduction to SU3.nb` | The group SU(3) and its structure |
| `SO(3).nb` | Rotations and the group SO(3) |
| `rotations.nb` | Rotation matrices and generators |
| `Lie-bracket-matrix.nb` | Matrix Lie brackets/commutators, and the Lie bracket [e_r, e_θ] of the polar-coordinate unit vector fields |
| `Perron-Frobenius.nb` | The Perron–Frobenius theorem for nonnegative matrices |

### Fiber bundles & topological physics
| Notebook | Topic |
|---|---|
| `hopf_fibration_visualization.nb` | The Hopf fibration: fibers as linked circles in ℝ³ |
| `berrymagnetic.nb` | Berry phase / curvature of a spin in a magnetic field (monopole, Chern number 1) |
| `berry_curvature.nb` | Haldane model: Berry curvature and the Chern number (Fukui–Hatsugai–Suzuki) |
| `Visualize_Berry_curvature_z.nb` | 3‑D visualization of Berry curvature / orbital moment (uses `MaTeX`) |

## Bundled packages & credits

The notebooks rely on the following third‑party Mathematica packages, included in `Packages/`. All credit
belongs to their respective authors; each package is redistributed under its own terms (see the header
comment inside each file).

| Package | Author | Reference |
|---|---|---|
| `Ricci.m` | John M. Lee (Univ. of Washington) | *Ricci: A Mathematica package for doing tensor calculations in differential geometry* — <https://sites.math.washington.edu/~lee/Ricci/> |
| `DifferentialForms.m` | Frank Zizza (add’ns by U. Jentschura) | Wolfram Library Archive, MathSource #482 — <https://library.wolfram.com/infocenter/MathSource/482/> |
| `Difform.m` | Jörg Enderlein (Univ. of Göttingen) | *Difform — a package for differential form algebra* — <https://www.joerg-enderlein.de/software> |
| `EDCRGTCcode.m` (EDC + RGTC) | Sotirios Bonanos (NCSR “Demokritos”) | *Exterior Differential Calculus / Riemannian Geometry & Tensor Calculus* — Wolfram MathSource #4484 — <https://library.wolfram.com/infocenter/MathSource/4484/> |

`Visualize_Berry_curvature_z.nb` additionally uses **MaTeX** by Szabolcs Horvát
(<https://github.com/szhorvat/MaTeX>), which must be installed separately and requires LaTeX + Ghostscript.

## Notes

- A few notebooks are large (multiple MB) because they store rendered 3‑D graphics — e.g.
  `hopf_fibration_visualization.nb`, `berry_curvature.nb`, `Visualize_Berry_curvature_z.nb`,
  `Manifold_examples.nb`, `Vector_fields.nb`, and `SphericalCoordinates.nb`. Re‑evaluating them
  regenerates the figures.

## How to cite

If you use these notebooks, please cite the accompanying book:

> B. Ananthanarayan, S. Bera, S. Chakrabarty, S. Das, A. Lahiri, S. Sheikh, and S. Talukdar,
> *Elements of Topology, Differential Geometry and General Relativity for Physicists:
> A Mathematica‑based Tutorial Approach*, arXiv:2608.23266 (2026),
> [https://arxiv.org/abs/2608.23266](https://arxiv.org/abs/2608.23266).
<!-- Add publisher, year, edition, and ISBN/DOI once the book is published. -->

Please also credit the third‑party packages under [Bundled packages & credits](#bundled-packages--credits).

## License

The notebooks in this repository are released under the **MIT License** — see [`LICENSE`](LICENSE).

The third‑party packages bundled in `Packages/` are **not** covered by this license: each remains under
its original author's terms (see the header comment inside each file, and the
[credits](#bundled-packages--credits) above).
