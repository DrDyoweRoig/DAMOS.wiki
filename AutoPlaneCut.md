# AutoPlaneCut

**Module:** Occlusal plane detection and mesh trimming  
**Pipeline position:** Step 2 — requires oriented meshes (occlusal surface facing +Z).

---

## Purpose

AutoPlaneCut detects the occlusal plane of a dental mesh and trims the mesh at that plane, discarding sub-occlusal geometry (root, cervical margin remnants, mandible or maxilla fragments). The result is a crown-only mesh cropped at the level of the lowest point of the occlusal basin — the standard preparation for topographic and functional analysis.

---

## Detection methods

Three methods are available. The appropriate choice depends on morphological complexity and the homogeneity of the dataset.

### Robust

Fits a robust plane to the upper percentile of Z values across the mesh. The percentile parameter controls how high (or low) the cut plane is placed: a higher percentile places the plane closer to the cusp tips; a lower percentile places it deeper into the crown.

**When to use:** Homogeneous samples with a clear, flat-ish occlusal surface. Works well for worn teeth where cusp definition is reduced.  
**Limitation:** May fail on teeth with pronounced lingual or buccal tilt if the mesh was not perfectly oriented.

### Cusp-bounded minimum

Detects the N principal cusps using the internal MorphologyEngine, constructs their convex hull in the XY plane, locates the lowest Z value within that polygon, and cuts at that Z level. This approach is morphology-adaptive and does not assume a flat occlusal surface.

**When to use:** Recommended for most analyses. Handles complex, multi-cusp morphologies (e.g. upper molars, hypsodont forms) and unworn teeth with deep inter-cusp basins.  
**Limitation:** Requires that cusps be detectable (i.e. not fully worn). The Preset selector should be adjusted to match the expected cusp count.

### Custom Z

Cuts the mesh at a user-specified Z value. The value can be read from the status bar when hovering over the mesh in the 3D viewer.

**When to use:** When the exact cut height is known in advance, or when the other methods produce inconsistent results across a dataset and a standardised absolute height is preferable.

---

## Morphology presets

The **Preset** selector adjusts internal cusp-detection parameters (expected cusp count, minimum cusp height, minimum inter-cusp distance) for the morphology of the specimens being processed.

| Preset | Typical use case |
|---|---|
| Human bunodont | *Homo sapiens* molars (4–5 cusps) |
| Cercopithecid | Bilophodont cercopithecine and colobine molars |
| Hominoid | Complex ape molars with variable cusp count |
| Custom | Manual entry of cusp count and detection parameters |

---

## Controls

| Control | Description |
|---|---|
| Method selector | Robust / Cusp-bounded minimum / Custom Z |
| Preset | Morphology preset for cusp detection |
| Percentile | (Robust method) Upper percentile of Z values used to fit the cut plane |
| **Preview** | Show the detected cut plane as a translucent disc in the 3D viewer |
| **+** / **–** | Nudge the plane up or down in Z |
| Z value field | Direct entry of the cut height |
| **Apply cut** | Cut the current mesh and save the result |
| Input folder | Source folder for batch processing |
| Output folder | Destination folder for cut meshes |
| **Run Batch** | Process all meshes in the input folder |

---

## Preview and manual adjustment workflow

1. Load a mesh and navigate to a representative specimen.
2. Select the detection method and preset.
3. Click **Preview**. The detected cut plane appears as a translucent disc in the viewer.
4. Inspect the plane position using the **Occlusal** and **Front** views.
5. If the plane is too high or too low, use **+** / **–** or edit the Z value directly.
6. Once the preview is satisfactory, click **Apply cut** for the current specimen, or proceed directly to **Run Batch** if the parameters generalise to all specimens.

---

## Output

- Trimmed meshes are saved as `*_cut.ply` in the selected output folder.
- The input mesh is not modified.

---

## Limitations and known issues

- The Robust method is sensitive to the presence of attached bone or root material that extends above the cervical margin; these should be removed before processing.
- The Cusp-bounded minimum method requires at least 3 detectable cusps to construct a convex hull. Heavily worn teeth or teeth with fewer than 3 cusps should be processed with the Robust or Custom Z methods.
- All methods assume the mesh is oriented with the occlusal surface facing +Z. Run MeshOrient first if this is not the case.

---

## Tips

- Always run Preview on at least 5–10 specimens spanning the morphological range of your dataset before committing to a batch run.
- For datasets mixing different tooth types, consider running AutoPlaneCut separately for each tooth type using the appropriate preset.
- The Z value shown after Preview can be copied and used as the Custom Z value for a subsequent batch if consistent absolute height is desired.

---

## Next step

→ [PolyTrim](PolyTrim): standardise polygon count across all cut meshes.
