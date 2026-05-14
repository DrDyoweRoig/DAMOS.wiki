# FFEI

**Module:** Food-Flow Estimation Index and watershed drainage metrics  
**Pipeline position:** Step 6 — run on the same oriented, cut, and polygon-standardised meshes used for AutoMorph.

---

## Purpose

FFEI quantifies the functional food-retention capacity of the occlusal surface using a watershed-based hydrological analogy. The central metric — the Food-Flow Estimation Index — measures what proportion of the occlusal area channels food material toward the central fovea rather than allowing it to escape laterally. This provides an operationally explicit index of processing efficiency that complements the topographic metrics computed by AutoMorph.

---

## Theoretical background

The module is grounded in the hydrological analogy introduced by Ungar & M'Kirera (2003): the occlusal surface of a tooth can be treated as a topographic landscape in which food particles move downslope under loading, following drainage paths determined by surface geometry. Regions that drain toward the central fovea retain food for further processing; regions that drain toward the periphery allow food to escape.

FFEI is computed by segmenting the occlusal surface into watershed drainage basins, identifying which basins terminate at or near the central fovea, and expressing the area of those "productive" basins as a fraction of total occlusal area:

```
FFEI = area of basins draining to central fovea / total occlusal area
```

Values range from 0 (all food escapes) to 1 (all food is retained at the central fovea).

---

## Controls

| Control | Description |
|---|---|
| Min basin area (mm²) | Minimum watershed basin size to include; smaller basins are merged with neighbours. Prevents noise-induced micro-basin fragmentation. |
| Smooth before compute | Apply Laplacian smoothing passes to the mesh before watershed segmentation. Reduces artefactual basin fragmentation on noisy meshes. |
| Central fovea radius (mm) | Search radius used to identify the central fovea. Basins draining within this radius of the detected central minimum are classified as "productive". |
| **Run** | Compute FFEI for the currently loaded mesh. |
| **Run Batch** | Process all loaded meshes and export results. |

---

## Metrics computed

### Primary metric

| Metric | Range | Description |
|---|---|---|
| **FFEI** | 0–1 | Fraction of total occlusal area covered by drainage basins terminating at the central fovea. The core index of food-retention capacity. |

### Drainage basin descriptors

| Metric | Units | Description |
|---|---|---|
| n_basins | — | Total number of watershed drainage basins detected across the occlusal surface. |
| n_cusps | — | Number of cusp peaks detected (local maxima). |
| n_depressions | — | Number of foveas or depressions detected (local minima). |
| basin_area_gini | 0–1 | Gini coefficient of basin area distribution. 0 = all basins equal in area; 1 = one basin dominates. Measures basin size heterogeneity. |

### Surface geometry descriptors

| Metric | Units | Description |
|---|---|---|
| slope_mean | ° | Mean face slope across the full occlusal surface. |
| slope_sd | ° | Standard deviation of face slopes. |
| z_range | mm | Vertical range of the occlusal surface (maximum Z − minimum Z). |
| cusp_fovea_depth | mm | Mean cusp apex Z minus the deepest fovea Z. A measure of functional occlusal relief depth. |
| primary_fovea_depth | mm | Depth of the deepest detected fovea below the cusp plane. |

---

## Display styles

| Style | Description |
|---|---|
| Basins | Watershed regions colour-coded by basin ID. Each colour represents a distinct drainage basin. |
| Height | Z-elevation colourmap. |
| Slope | Face slope magnitude colourmap. |
| Shaded | Neutral shading; no scalar overlay. |

---

## Single-mesh workflow

1. Load a mesh and navigate to it in the file list.
2. Set Min basin area, smoothing, and central fovea radius.
3. Click **Run**.
4. Results appear in the metric panel; switch to the **Basins** display style to inspect the watershed segmentation.
5. Verify that the central fovea was correctly identified (it is marked in the viewer). If not, adjust the central fovea radius and re-run.

---

## Batch workflow

1. Set the **Input folder** and **Output folder**.
2. Configure parameters as described above.
3. Click **Run Batch**.
4. Each specimen produces a `*_ffei.csv` file.
5. A combined `ALL_FFEI.csv` is written to the output folder at batch completion.

---

## Interpreting FFEI

| FFEI value | Functional interpretation |
|---|---|
| > 0.6 | High food-retention capacity. A large proportion of the occlusal surface funnels food toward the central fovea, maximising contact time and processing efficiency. Associated with soft or sticky food processing. |
| 0.3 – 0.6 | Moderate retention. Generalist surface geometry capable of processing a range of food types. |
| < 0.3 | Low retention. Food escapes rapidly toward the periphery. Associated with surfaces optimised for slicing, shearing, or processing hard or fibrous items where speed of escape is functionally relevant. |

> These thresholds are provided as interpretive guidelines. Absolute FFEI values are best interpreted comparatively within a dataset rather than in isolation. Wear state, tooth type, and body size should be considered when drawing dietary inferences.

---

## Methodological notes

- FFEI is sensitive to the central fovea radius parameter. Use a consistent value across all specimens in a study and report it in methods.
- On heavily worn teeth, the central fovea may be obliterated or displaced. In such cases, FFEI values may not be directly interpretable using the thresholds above; comparisons between differently worn specimens require caution.
- The Min basin area threshold should be set relative to the total mesh area and the level of surface noise. A value of 0.5–1.0 mm² is appropriate for most human molar datasets.
- FFEI and AutoMorph metrics are complementary. Integrating FFEI with DNE, OPCR, and RFI provides a more complete picture of functional tooth morphology than either set alone.

---

## Original references

| Concept | Citation |
|---|---|
| Hydrological analogy / occlusal food flow | Ungar, P.S., M'Kirera, F. (2003). A solution to the worn tooth conundrum in primate functional anatomy. *Proceedings of the National Academy of Sciences*, 100(7), 3874–3877. |

---

## Next step

→ Combine `ALL_Topography.csv` and `ALL_FFEI.csv` for multivariate statistical analysis in R or Python (PCA, discriminant analysis, regression on dietary or ecological variables).
