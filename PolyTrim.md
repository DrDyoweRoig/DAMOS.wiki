# PolyTrim

**Module:** Polygon count standardisation  
**Pipeline position:** Step 3 — run after AutoPlaneCut, before AutoLMK, AutoMorph, and FFEI.

---

## Purpose

PolyTrim decimates 3D dental meshes to a user-defined target polygon count and optionally applies Laplacian smoothing before decimation. Its primary function is to ensure that all specimens in a dataset have a comparable mesh resolution, which is a methodological requirement for metrics such as DNE and OPCR that are sensitive to polygon density.

---

## Why polygon standardisation matters

Topographic metrics computed on meshes of different resolutions are not directly comparable. A mesh with 100,000 faces will produce systematically different DNE and OPCR values than the same tooth scanned at 10,000 faces. Decimating all specimens to the same target before analysis removes this source of variation and ensures that observed differences reflect biology rather than scanning protocol.

---

## Controls

| Control | Description |
|---|---|
| Target faces | Desired number of triangular faces after decimation |
| Smooth iterations | Number of Laplacian smoothing passes applied before decimation (0 = no smoothing) |
| **Preview** | Apply decimation to the current mesh and display the result in the viewer |
| **Apply & Save** | Save the decimated (and optionally smoothed) mesh |
| **Run Batch** | Process all loaded meshes and save results to the output folder |

---

## Target face count recommendations

| Target | Appropriate use |
|---|---|
| 5 000 | Faster batch processing; acceptable for comparative studies where absolute metric precision is secondary |
| 10 000–20 000 | Recommended for most analyses: sufficient for DNE, OPCR, RFI, and shape metrics; good balance of precision and computation time |
| > 50 000 | Maximum precision; appropriate for fine-detail PCV computation or high-resolution landmark placement |

> **Note:** Use the same target face count for all specimens within a study. Mixing target counts within a dataset invalidates comparisons.

---

## Smoothing

Laplacian smoothing reduces high-frequency noise (scan artefacts, minor surface roughness) before decimation. This can improve the stability of curvature-based metrics such as DNE.

**Recommended range:** 0–3 iterations.  
**Caution:** Excessive smoothing (> 5–10 iterations, depending on mesh size) progressively eliminates biologically meaningful surface relief — particularly fine foveae and secondary enamel wrinkling. Apply sparingly.

---

## Output

- Decimated meshes are saved as `*_trimmed.ply` in the selected output folder.
- A batch log records the face count before and after decimation for each specimen. This log can be used to verify that all specimens reached the target within tolerance.

---

## Limitations and known issues

- The decimation algorithm preserves overall shape but may slightly distort fine morphological detail at very low face counts (< 5,000). Validate landmark placement and metric values against undecimated meshes if working near this threshold.
- Smoothing and decimation are applied in sequence: smoothing first, then decimation. The order cannot be reversed within the module.
- PolyTrim does not re-orient or re-crop meshes. Run MeshOrient and AutoPlaneCut first.

---

## Tips

- Preview the decimation result on a high-relief specimen and a worn specimen from your dataset before committing to a target face count. Both extremes of the morphological range should be represented adequately at the chosen target.
- If the batch log shows that some specimens could not reach the target (i.e. their original face count was lower than the target), do not upsample — reduce the target to match the lowest-resolution specimen in the dataset, or exclude those specimens and document the decision.

---

## Next step

→ [AutoLMK](AutoLMK): automatic and manual 3D landmark placement on the standardised meshes.
