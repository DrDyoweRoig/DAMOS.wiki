# Loading Meshes

---

## Opening files

| Action | Menu | Shortcut |
|---|---|---|
| Load one or multiple mesh files | File › Load Files… | `Ctrl+O` |
| Load all meshes in a folder | File › Load Folder… | `Ctrl+Shift+O` |

Loaded meshes appear in the file list on the left panel. The first mesh is selected and displayed automatically in the 3D viewer.

---

## Supported formats

| Format | Extension | Notes |
|---|---|---|
| Stanford Polygon | `.ply` | Recommended. Binary or ASCII. |
| Wavefront OBJ | `.obj` | Supported. |
| STL | `.stl` | Supported. |
| VTK Legacy | `.vtk` | Supported. |
| VTK XML | `.vtp` | Supported. |

---

## Navigating between specimens

Use the **◀ ▶** buttons at the bottom of the file list, or press the **Left / Right arrow keys**, to move between specimens. The specimen counter in the top-right of the tab bar shows the current index (e.g. `specimen [3/47]`).

---

## Important requirement

All processing modules expect meshes that meet the following conditions:

- **Crown only:** No root, mandible fragment, maxillary bone, or partial scan attached.
- **Occlusal surface facing +Z:** Required by AutoPlaneCut, AutoLMK, AutoMorph, and FFEI.

If your meshes do not meet these conditions, run [MeshOrient](MeshOrient) first and manually remove any non-crown geometry before loading into DAMOS.

---

*See also: [Interface Overview](Interface-Overview) · [MeshOrient](MeshOrient)*
