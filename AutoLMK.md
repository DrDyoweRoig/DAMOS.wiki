# AutoLMK

**Module:** Automatic and manual 3D landmark placement  
**Pipeline position:** Step 4 — run on oriented, cut, and polygon-standardised meshes.

---

## Purpose

AutoLMK automatically detects and places morphological landmarks on the occlusal surface of 3D dental meshes: primary cusps, intercuspal points, the geometric centre of the cusp configuration, and semilandmarks distributed along the occlusal margin. Automatically placed landmarks can be reviewed and corrected manually for each specimen. Coordinates are exported in CSV format for use in geometric morphometric analyses.

---

## Landmark types

| Type | Description | Detection |
|---|---|---|
| **Cusps** | Local maxima of the occlusal surface; corresponds to primary cusps | Automatic |
| **Intercuspal** | Points of minimum Z between adjacent cusps | Automatic |
| **Centre** | Geometric centroid of the cusp point set | Computed automatically from cusp positions |
| **Semilandmarks** | Equally spaced points distributed around the occlusal perimeter | Automatic, count defined by user |

---

## Detection parameters

| Parameter | Description |
|---|---|
| Min cusp height (mm) | Minimum elevation above the occlusal plane for a surface maximum to qualify as a cusp |
| Min cusp separation (mm) | Minimum XY distance between two candidate cusp peaks; prevents double-detection of the same cusp |
| Smooth before detect | Apply light Laplacian smoothing before detection to suppress noise-induced false peaks |
| Semilandmark count | Number of equidistant semilandmarks to distribute around the crown margin |

---

## Manual editing

After automatic detection, each specimen should be reviewed in the 3D viewer. The following editing operations are available:

| Operation | How to perform |
|---|---|
| Select a landmark | Click the landmark label in the list to highlight it in the viewer |
| Move a landmark | Click **Pick**, then click the desired new location on the mesh surface in the 3D viewer |
| Delete a landmark | Select it in the list, then click **Delete** |
| Add a cusp | Click **Add cusp**, then click anywhere on the mesh surface to place a new cusp point |

Changes take effect immediately and are reflected in the exported coordinates.

---

## Batch processing

1. Set an **Input folder** (containing the prepared `.ply` meshes).
2. Set an **Output folder** (destination for landmark CSV files).
3. Adjust detection parameters as needed.
4. Click **Run Batch**.

> **Recommendation:** Before running batch, verify automatic detection on a representative subset of specimens covering the morphological range of the dataset. Correct any systematic errors in the detection parameters before proceeding.

---

## Output

### Per-specimen file

Each specimen produces a `*_landmarks.csv` file with the following columns:

```
file, label, type, x, y, z
```

Where `type` is one of: `cusp`, `intercusp`, `center`, or `semi_N` (where N is the semilandmark index).

### Combined file

A `ALL_Landmarks.csv` file containing all specimens is written to the output folder when the batch completes. This file is the direct input for geometric morphometric analyses in R (`geomorph`) or Python (`morphopy`, `scikit-shape`).

---

## Limitations and known issues

- Cusp detection may fail on heavily worn teeth where cusp topography has been substantially reduced. For such specimens, manual placement is required.
- The intercuspal detection assumes that adjacent cusps have already been correctly identified; errors in cusp placement propagate to intercuspal point positions.
- Semilandmarks are placed on the projected occlusal perimeter and may not adequately capture three-dimensional cervical margin geometry on teeth with strongly curved crowns.
- The module does not perform semilandmark sliding (projection to Procrustes tangent space). Sliding must be performed in downstream software (e.g. `geomorph::gpagen` with `ProcD = FALSE`).

---

## Tips

- Set Min cusp height and Min cusp separation conservatively for your tooth type before batch. Values that work for unworn molars will over-detect cusps on worn specimens.
- Use **Smooth before detect** for noisy scans (e.g. photogrammetric meshes), but disable it for high-resolution structured-light scans where the signal is already clean.
- For inter-observer or inter-session reproducibility studies, save detection parameter settings and apply them consistently across all batches.

---

## Next step

→ [AutoMorph](AutoMorph): compute occlusal topographic metrics on the prepared meshes.
