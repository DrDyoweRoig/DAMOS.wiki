# MeshOrient

**Module:** Mesh orientation  
**Pipeline position:** Step 1 — must be run before AutoPlaneCut, AutoLMK, AutoMorph, and FFEI.

---

## Purpose

MeshOrient standardises the spatial orientation of 3D dental meshes so that the occlusal surface faces **+Z** (upward). This is a prerequisite for all downstream modules, which assume a consistent coordinate frame.

---

## When to use it

Use MeshOrient whenever your meshes arrive in arbitrary orientation — for example, directly from a scanner, from a photogrammetry reconstruction, or from a third-party repository. If your meshes are already oriented with the occlusal surface facing +Z, this step can be skipped.

---

## Orientation modes

### Manual

Rotate the mesh freely using three sliders (X, Y, Z rotation in degrees). Inspect the result in the 3D viewer in real time. When the occlusal surface is aligned with +Z to your satisfaction, click **Set as reference** to save this orientation as the alignment target for subsequent automatic processing.

**When to use:** For the first specimen in a new dataset, or for specimens that are too different from the reference for automatic alignment to succeed.

### Semi-automatic

Applies PCA-based alignment followed by ICP (Iterative Closest Point) registration to the loaded reference, then allows fine-tuning with the sliders. The PCA step rotates the mesh so that its principal axes match those of the reference; ICP minimises the RMS surface distance to the reference.

**When to use:** When meshes are roughly oriented but require minor correction. Faster than full manual alignment.

### Automatic (batch)

Aligns every mesh in the file list to the reference using PCA + ICP without user intervention. Specimens whose ICP convergence error exceeds the threshold are flagged for manual review.

**When to use:** Standard choice for large datasets once a reference has been established with the manual or semi-automatic mode.

---

## Controls

| Control | Description |
|---|---|
| Mode selector | Switch between Manual, Semi-auto, and Automatic modes |
| X / Y / Z sliders | Manual rotation around each axis, in degrees |
| **Set as reference** | Save the current mesh orientation as the alignment target for ICP |
| **Load reference** | Load a previously saved reference mesh (`.ply`) |
| Threshold (mm) | ICP convergence threshold; specimens exceeding this RMS error are flagged |
| Output folder | Destination directory for oriented output meshes |
| **Run Batch** | Process all meshes in the file list |
| **Abort** | Interrupt batch processing after the current specimen finishes |

---

## Output

- Oriented meshes are saved as `*_oriented.ply` in the selected output folder.
- Specimens whose ICP error exceeds the threshold are **flagged** (highlighted in orange in the file list) and must be reviewed manually.
- After batch completion, a summary displays the count of successfully oriented specimens and flagged specimens.

---

## Limitations and known issues

- ICP alignment requires that the reference and target share broadly similar morphology. Using a reference from a different tooth type (e.g. an upper molar as reference for lower premolars) will produce poor alignments.
- Highly worn specimens may have insufficient surface relief for ICP to converge reliably; these should be aligned manually.
- The module does not correct for mirror-image orientations (e.g. left vs right teeth). Ensure all specimens are in the same dental position before running batch alignment, or use separate references per tooth type.

---

## Tips

- Use a well-preserved, unworn specimen of median size as the reference for best ICP performance.
- After batch, always spot-check a representative subset of oriented meshes using the **Occlusal** view button before proceeding to AutoPlaneCut.
- The reference mesh can be reloaded in future sessions with **Load reference**, avoiding the need to re-orient manually.

---

## Next step

→ [AutoPlaneCut](AutoPlaneCut): remove sub-occlusal geometry from the oriented meshes.