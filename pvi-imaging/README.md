[Overview](../) · [Ring](../pvi-ring-prototype/) · **Imaging** · [Digital twin](../pvi-s4l/) · [DSP & human study](../pvi-dsp/) · [Machine learning](../pvi-ml/)

# pvi-imaging: a finite-element imaging library for the ring

This library turns 32 boundary voltages into an image of how conductivity changes inside the finger. I wrote it from scratch in MATLAB and validated it against EIDORS. Collaborators then ported it to Python with a real-time acquisition interface.

![Data acquisition and reconstruction pipeline](_figures/solver_flowchart_a.png)

The forward and inverse solvers are the textbook part. Most of the engineering sits in the meshing module underneath them: it generates a mesh for every ring size and builds every operator the solvers need. It gets the most space here because the thesis only covers it briefly.

*The code is not included; the folders show the original layout.*

## Meshing

![Mesh operations: refinement, Laplacian, rasterization](_figures/solver_flowchart_b.png)

Each mesh is a set of nodes, edges ("links") and triangles, plus the electrodes. Everything else is derived from them as sparse matrices, computed once per mesh and reused for every frame:

```mermaid
flowchart LR
    RING([ring size]) --> GEN[mesh generator]
    GEN --> M[(nodes · links · triangles<br/>electrodes · boundary tags)]
    M --> INC[incidence matrices]
    INC --> ADJ[adjacency matrices]
    ADJ --> L[Laplacian L<br/>regularization]
    INC --> REF[refinement<br/>+ coarse-to-fine map P]
    M --> RAS[rasterizer M<br/>mesh → 40 × 40 image]
    L & REF & RAS --> H5[(HDF5 export<br/>for the Python port)]
```

### Mesh generation from the ring geometry

**Problem:** standard EIT meshes are discs. The ring's inner wall is a circle cut flat wherever an electrode PCB sits, and both the circle and the flats change with ring size. The electrode pads also have to land exactly on mesh nodes.

**Approach:** generate the mesh from the ring's CAD parameters.

```text
d      = 0.8121 · size + 11.63                      # ISO inner diameter (mm), US sizes 6–15
domain = circle(d/2) ∩ regular octagon               # 8 flats, each 5.1 mm wide (PCB + clearance)
fixed  = boundary nodes every h₀ along the wall      # h₀ = 0.25–0.5 mm
         with the 4.5 mm gold pad centered on each flat (even padding on both sides)
mesh   = DistMesh(domain, fixed nodes,
                  target edge length h(p) = h₀ + 0.15 · dist(p, wall))   # fine at the wall, coarse inside
mesh   → fix orientation → extract links → tag boundary nodes, links and triangles
       → attach electrodes (their nodes, links, triangles, contact impedance) → sort
assert every triangle has positive area
```

- **Boundary first.** The wall nodes are placed explicitly before DistMesh fills the interior. That way the electrode pads are resolved exactly and symmetrically, instead of being whatever the mesher happened to put there.
- **Graded size.** Fields are steepest near the electrodes, so the target edge length grows linearly with distance from the wall.
- **Sorting.** Nodes are renumbered boundary-first by angle, and interior nodes in radial bands, then by angle. Triangles and links are sorted by centroid angle with boundary entities first. Every structure that refers to them (electrodes, element data) is remapped, so indices follow a predictable spatial order.
- **Built-in checks.** Invalid sizes, invalid spacings and inverted triangles all raise errors, and dedicated plots check the boundary tags and the ordering.

The result is one mesh per ring size (19 in total), with the same conventions throughout:

![One mesh per ring size](_figures/mesh_collection.png)

### Connectivity as sparse matrix products

**Problem:** every later operation asks a neighborhood question. Which triangles share an edge? Which links belong to a triangle? The first versions answered these with pairwise loops, at O(N²) cost per mesh. Those loops are still in the code, but only as test oracles.

**Approach:** store membership as binary incidence matrices. Then every relation is a sparse matrix product plus a threshold:

| Operator | Shape | Built as | Meaning |
|---|---|---|---|
| $`C_{NE}`$ | triangles × nodes | 1 if the triangle uses the node | incidence |
| $`C_{NL}`$ | links × nodes | 1 if the link uses the node | incidence |
| $`C_{EL}`$ | triangles × links | $`[C_{NE}C_{NL}^\top]_{kl} = 2`$ | the triangle contains the link |
| $`A_{EE}`$ | triangles × triangles | $`[C_{NE}C_{NE}^\top]_{kj} = 2`$ | the triangles share an edge |
| $`A_{LL}`$ | links × links | $`[C_{NL}C_{NL}^\top]_{lm} = 1`$ | the links share a node |
| $`A_{NN}`$ | nodes × nodes | from the link list | the nodes are joined by a link |

The thresholds encode the definition of adjacency: two triangles are adjacent if they share 2 nodes, i.e. an edge. Changing the threshold to 3 gives face-sharing tetrahedra, so the same code works for 3D meshes. Unit tests assert that every triangle has 3 nodes and every link has 2.

### Laplacian

The smoothness prior is the graph Laplacian of the triangle adjacency:

```math
\mathbf{L} = \mathbf{D} - \mathbf{A}_{EE}, \qquad \mathbf{D} = \operatorname{diag}\!\left(\mathbf{A}_{EE}\mathbf{1}\right)
```

Interior triangles get 3 on the diagonal and −1 for each neighbor. Boundary triangles have fewer neighbors, and every row sums to zero. In the inverse problem, $`\lVert \mathbf{L}\,\Delta\boldsymbol\sigma \rVert^2`$ penalizes differences between neighboring triangles. A constant change costs nothing; a checkerboard pattern costs the most.

### Refinement and the coarse-to-fine map

The solver uses two meshes to avoid the "inverse crime": a fine mesh for the forward problem and a coarse one for the reconstruction. Refinement builds the fine mesh from the coarse one:

```text
for each link:      add its midpoint as a new node
for each triangle:  find its 3 links (C_EL) and the links at each corner (C_EL ∧ C_NL)
                    → 3 corner triangles + 1 center triangle, 4 congruent copies of the parent at half scale
P[f, k] = 1         if fine triangle f lies inside coarse triangle k        # (4·N_K) × N_K, binary
```

- **Electrodes stay resolved.** Electrode node lists are interleaved with their new boundary midpoints, so the electrodes stay attached to the finer boundary.
- **Multiple levels.** Refining *r* times composes the maps: $`\mathbf{P} = \mathbf{P}_r \cdots \mathbf{P}_1`$.
- **Use in the solver.** The fine-mesh conductivity is $`\boldsymbol\sigma_{\text{fine}} = \mathbf{P}\,\boldsymbol\sigma`$, and by the chain rule the Jacobian with respect to the coarse mesh is $`\mathbf{J} = \mathbf{J}_{\text{fine}}\,\mathbf{P}`$.

### Rasterization

**Problem:** CNNs need pixel grids, but the solver outputs one value per triangle. Triangle size varies across the mesh, so one pixel can overlap several triangles and one triangle can cover several pixels. Sampling at points ignores both cases.

**Approach:** an exact, area-weighted map, computed once per mesh:

```text
grid      = N × N pixels over the mesh bounding box                  # N = 40 for the ML models
candidate = bounding-box overlap test for all (pixel, triangle) pairs  # one vectorized comparison
for each candidate pair (p, k):
    M[p, k] = area(pixel_p ∩ triangle_k) / area(triangle_k)          # polygon clipping
M = row-normalize(M);  pixels outside the ring → NaN
```

With $`\mathbf{M}`$ stored as a sparse matrix, rasterizing a whole recording is one product, $`\mathbf{X} = \mathbf{M}\,\boldsymbol{\Sigma}`$, where $`\boldsymbol{\Sigma}`$ holds triangles × frames. This is how [pvi-dsp](../pvi-dsp/#stage-03-reconstruction-and-segmentation) produces the 40 × 40 image sequences that [pvi-ml](../pvi-ml/) trains on.

| The rasterizer's own debug animation: one pixel (blue) against each triangle it overlaps (red) |
|:---:|
| <img src="_figures/mesh2img_test.gif" width="360"> |

### Export

The Laplacian, the coarse-to-fine map and the rasterizer are exported to HDF5 together with each mesh. The Python real-time port loads them instead of rebuilding them. A small extension also extrudes any 2D mesh into 3D layers, splitting each prism into 3 tetrahedra.

## Forward model

The forward model is the complete electrode model with first-order (linear) elements. One sparse Cholesky solve gives the electrode voltages for every injection pattern:

```math
\begin{bmatrix}\mathbf{A}_m + \mathbf{A}_z & \mathbf{A}_q\\ \mathbf{A}_q^\top & \mathbf{A}_d\end{bmatrix}
\begin{bmatrix}\mathbf{U}\\ \mathbf{V}\end{bmatrix}
= \begin{bmatrix}\mathbf{0}\\ \mathbf{Q}\end{bmatrix} I,
\qquad
F(\boldsymbol\sigma) = \mathbf{M}\,\mathbf{A}_{\boldsymbol\sigma}^{-1}\,\mathbf{Q}\,I
```

Here $`\mathbf{U}`$ holds the node potentials and $`\mathbf{V}`$ the electrode voltages. $`\mathbf{Q}`$ and $`\mathbf{M}`$ are the injection and measurement patterns, built for any bipolar configuration. The human study used skip-2 injection with skip-1 measurement.

## Inverse solver

The inverse solver does one-step Gauss–Newton difference imaging with the Laplacian prior:

```math
\Delta\boldsymbol\sigma = \left(\mathbf{J}^\top\mathbf{J} + \lambda^2\mathbf{L}^\top\mathbf{L}\right)^{-1}\mathbf{J}^\top\left(\Delta\mathbf{V} - \Delta F\right)
```

- **Jacobian from reciprocity.** Two forward solves (lead and reciprocal fields) give the Jacobian instead of one finite difference per triangle: $`J^{(p,q)}_k = -\tfrac{1}{I}\int_{\Omega_k}\nabla u^{(p)}\cdot\nabla u^{(q)}\,dV`$.
- **Closed-form starting point.** The homogeneous background is a 1-D least-squares fit: $`\sigma_0 = F(\mathbf{1})^\top F(\mathbf{1}) \,/\, \mathbf{V}_0^\top F(\mathbf{1})`$.
- **Dual mesh.** The reconstruction runs on the coarse mesh and the forward problem on the fine one (see [refinement](#refinement-and-the-coarse-to-fine-map)).

## Validation

| Test | Reference | Agreement |
|---|---|---|
| Forward solution on a resistor model | Closed-form solution | RMSE 3.9 × 10⁻¹⁴ V |
| Jacobian on a 16-electrode disc | EIDORS | RMSE 7.5 × 10⁻²¹ V·m/S |
| Reconstruction of open horse-ventilation data (1,784 frames) | EIDORS | RMSE 37.2 nS/m |
| Reconstruction of synthetic data from the finger digital twin | Known conductivity waveform | r² ≥ 0.998 ([pvi-s4l](../pvi-s4l/#synthetic-data-for-the-solver)) |

![Forward validation](_figures/validation_forward.png)

<details>
<summary>Inverse validation and the effect of the regularization weight λ</summary>

![Inverse validation](_figures/validation_inverse.png)
![Effect of λ on a water-tank phantom](_figures/validation_tuning.png)

</details>

## Folder layout

```
pvi-imaging/
├── data/                meshes and precomputed operators (local only)
├── external_packages/   mesh and FEM tools (generation, connectivity, refinement, rasterization), EIDORS, DistMesh
├── fem/                 forward and inverse solvers, validation scripts, mesh export
├── _figures/
└── _videos/
```
