# AutoMorph

**Module:** Occlusal topographic metric computation  
**Pipeline position:** Step 5 — run on oriented, cut, and polygon-standardised meshes.

---

## Purpose

AutoMorph computes a comprehensive set of quantitative metrics describing the topographic complexity and geometry of the occlusal surface. These metrics capture surface relief, curvature, orientation diversity, and cavity structure, and are designed for use in comparative studies of diet, function, and tooth wear across taxa or time periods.

---

## Mesh preparation controls

AutoMorph includes optional pre-processing steps that are applied to the mesh before metric computation. These do not modify the saved mesh files — they are applied internally for computation only.

| Control | Description |
|---|---|
| Smooth iterations | Number of Laplacian passes before metric computation (0–100). Recommended: 0–2. |
| Target faces | Optional decimation before computing (0 = use the full mesh as loaded). |

> **Note:** If meshes have already been standardised with PolyTrim, leave Target faces at 0 to avoid double decimation.

---

## Metrics computed

### Slope and relief metrics

| Metric | Units | Description | Reference |
|---|---|---|---|
| Mean slope | ° | Mean angle of each face normal relative to the vertical (+Z axis). Measures average surface steepness. | Ungar & M'Kirera 2003 |
| Slope SD | ° | Standard deviation of face slopes. Measures topographic heterogeneity. | |
| Simple Relief | mm | Maximum Z − minimum Z. The total vertical height of the occlusal surface. | |
| Area 3D | mm² | True surface area of the mesh in three dimensions. | |
| Area 2D | mm² | Projected surface area onto the XY plane. | |
| Relief | — | 100 × (Area 3D / Area 2D). Percentage excess of 3D over 2D area; a measure of surface complexity. | M'Kirera & Ungar 2003 |
| RFI₁ | — | Area 3D / Area 2D. The Relief Feature Index in ratio form. | Boyer et al. 2010 |
| RFI₂ | — | ln(√RFI₁). Log-scaled form of RFI; normalises the distribution for comparative analysis. | Boyer et al. 2010 |

### Curvature metrics

| Metric | Units | Description | Reference |
|---|---|---|---|
| DNE | — | Dirichlet Normal Energy. Measures overall surface curvature by integrating the squared deviation of face normals across the mesh. High DNE = sharp cusps (unworn); low DNE = flat surface (worn or low-relief morphology). | Bunn et al. 2011 |

### Orientation diversity

| Metric | Units | Description | Reference |
|---|---|---|---|
| OPCR | — | Orientation Patch Count Rotated. Counts the number of distinct orientation regions across 8 rotation steps and averages the result. High OPCR = many orientation patches = dietary breadth; low OPCR = few dominant surfaces = dietary specialisation. | Boyer et al. 2010 |

### Size metrics

| Metric | Units | Description |
|---|---|---|
| MD | mm | Mesiodistal bounding-box length. Requires a consistently oriented mesh. |
| BL | mm | Buccolingual bounding-box width. Requires a consistently oriented mesh. |

### Cavity visibility

| Metric | Units | Description | Reference |
|---|---|---|---|
| PCV Mean | — | Mean Projected Cavity Visibility across all vertices. Values approach 0 when the surface is dominated by foveas; values approach 1 when it is dominated by cusps. Predicts the probability of occlusal contact. | Berthaume et al. 2019 |
| PCV SD | — | Standard deviation of per-vertex PCV. Measures spatial heterogeneity in cavity visibility. | Berthaume et al. 2019 |
| PCV Min | — | Minimum PCV value. Depth of the most enclosed fovea. | Berthaume et al. 2019 |

---

## Display styles

After computing metrics on a single mesh, the occlusal surface can be visualised with different scalar fields mapped to the colourmap:

| Style | Colourmap | Description |
|---|---|---|
| Elevation | gist_earth | Height colourmap. Default view. |
| Slope | turbo | Face slope in degrees. |
| Shaded | — | Neutral bone-like shading; no scalar overlay. |
| DNE | inferno | Per-face DNE energy density. Highlights areas of high curvature. |
| Orientation | tab10 | OPCR orientation bins; each colour represents a distinct orientation patch. |
| PCV Skyline | RdYlGn | Per-vertex PCV value. Red = deep fovea; green = cusp apex. |

---

## Single-mesh workflow

1. Load a mesh and navigate to it in the file list.
2. Set smooth iterations and target faces if desired.
3. Click **Compute Metrics**.
4. Results appear in the metric table in the control panel.
5. Change the display style in the viewer to visualise different scalar fields.
6. Click **Save current CSV** to export the metric table for this specimen.

---

## Batch workflow

1. Set the **Input folder** (containing the prepared `.ply` or `.obj` meshes).
2. Set the **Output folder** (destination for CSV files).
3. Click **Run Batch**.
4. Progress is shown in the log. Each specimen produces a `*_topography.csv` file.
5. A combined `ALL_Topography.csv` is written to the output folder when the batch completes.

---

## Interpreting results

| Observation | Likely interpretation |
|---|---|
| High DNE, low PCV Mean | Unworn or lightly worn tooth; sharp, well-defined cusps |
| Low DNE, high PCV Mean | Substantially worn tooth; cusps flattened, foveas exposed or obliterated |
| High OPCR | Diverse array of surface orientations; associated with mixed or hard-object diets |
| Low OPCR | Few dominant orientations; associated with dietary specialisation (e.g. folivory, hard-seed predation) |
| RFI₁ >> 1 | High topographic relief; mechanically efficient at fracturing hard or tough food items |
| High Slope SD | Heterogeneous surface with steep and shallow regions; typical of cuspidate unworn molars |

---

## Methodological notes

- DNE values are sensitive to mesh resolution. Always use polygon-standardised meshes (see [PolyTrim](PolyTrim)) and report the target face count used.
- OPCR is computed as the mean of 8 orientation patch counts at rotations of 0°, 22.5°, 45°, 67.5°, 90°, 112.5°, 135°, and 157.5°.
- MD and BL measurements are bounding-box approximations and require that all meshes share the same mesio-distal and bucco-lingual axis alignment. Verify orientation consistency with MeshOrient before interpreting these values.

---

## Original metric references

| Metric | Citation |
|---|---|
| DNE | Bunn, J.M., Boyer, D.M., Lipman, Y., St. Clair, E.M., Jernvall, J., Daubechies, I. (2011). Comparing Dirichlet normal surface energy of tooth crowns, a new technique of molar shape quantification for dietary inference, with previous methods in isolation and in combination. *American Journal of Physical Anthropology*, 145(2), 247–261. |
| OPCR, RFI | Boyer, D.M., Evans, A.R., Jernvall, J. (2010). Evidence of dietary differentiation among insectivorous micromammals from functional analysis of jaw morphology and micro-CT data. *American Journal of Physical Anthropology*, 141(3), 376–388. |
| RFI (original) | Boyer, D.M. (2008). Relief index of second mandibular molars is a correlate of diet among prosimian primates and other euarchontan mammals. *American Journal of Physical Anthropology*, 136(3), 307–328. |
| PCV | Berthaume, M.A., et al. (2019). Dental topography and textural analysis of three contemporaneous hominid molar tooth types. *Journal of Human Evolution*, 129, 109–125. |
| Mean slope / Relief | Ungar, P.S., M'Kirera, F. (2003). A solution to the worn tooth conundrum in primate functional anatomy. *Proceedings of the National Academy of Sciences*, 100(7), 3874–3877. |

---

## Next step

→ [FFEI](FFEI): compute functional food-flow metrics on the same prepared meshes.
