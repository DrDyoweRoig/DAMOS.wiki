# Interface Overview

DAMOS uses a three-panel layout that remains consistent across all modules.

---

## Layout

```
┌──────────────────────────────────────────────────────────────────┐
│  [Home] [MeshOrient] [AutoPlaneCut] [PolyTrim] [AutoLMK]        │  ← Tab bar
│         [AutoMorph]  [FFEI]                      specimen [1/N]  │
├──────────────┬─────────────────────────────┬────────────────────┤
│              │                             │                    │
│  File list   │     3D Viewer               │  Control panel     │
│              │                             │  (active module)   │
│  [Load]      │  [Reset][Occlusal][Front]   │                    │
│  [Folder]    │  [Side][Axes][Edges]        │                    │
│              │                             │                    │
│  file1.ply   │                             │                    │
│  file2.ply   │                             │                    │
│  ...         │                             │                    │
│  [◀][▶]      │                             │                    │
├──────────────┴─────────────────────────────┴────────────────────┤
│  Status bar                                                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## Panels

| Panel | Description |
|---|---|
| **Tab bar** | Switch between modules. The active tab is highlighted in blue. The specimen counter (1/N) shows the index of the currently selected mesh. |
| **File list** | Lists all loaded meshes. Click to select; use ◀ ▶ buttons or Left/Right arrow keys to navigate. |
| **3D Viewer** | Interactive PyVista viewport. Left-drag to rotate, right-drag to pan, scroll to zoom. |
| **Control panel** | Right-side panel. Content changes depending on the active module tab. |
| **Status bar** | Displays the current file name, face count, and messages from the active module. |

---

## Viewer toolbar

| Button | Action |
|---|---|
| Reset | Reset camera to the default isometric view |
| Occlusal | Top-down view along –Z (standard dental occlusal view) |
| Front | Front view (XZ plane) |
| Side | Side view (YZ plane) |
| Axes | Toggle world-axis indicator in the viewport corner |
| Edges | Toggle mesh edge wireframe overlay |

---

*See also: [Loading Meshes](Loading-Meshes) · [Keyboard Shortcuts](Keyboard-Shortcuts)*
