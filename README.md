# Blender 3D Scene (Python scripting)

## Description

A 3D environment built in Blender using the Blender Python API for procedural or scripted elements (terrain, structures, materials). This was my Blender-focused final project: combining artistic layout with repeatable, code-driven setup.

## Technologies Used

- Blender (3.x recommended; match the version you used in class if possible)  
- Python (Blender’s bundled Python / `bpy` API)  
- Supporting assets (e.g. FBX models, image textures) when included in the repo  

## How to Run / Installation

1. Install [Blender](https://www.blender.org/download/) (use the same major version you built the scene with, if you commit a `.blend` file).  
2. Open `FinalProject.blend` in Blender if the file is present (often under `Blender_Final_Proj/` in this monorepo layout).  
3. To re-run or inspect scripting: Blender → **Scripting** workspace → open `Blender_Final_Proj/FinalProject.py` (path may be `FinalProject.py` at repo root after you split this folder into its own repository) → run per your course instructions.

If large binary assets (`.blend`, `.mp4`, `.fbx`) are not in GitHub, add them via **Releases**, Google Drive, or similar and link below under Demo.

## Screenshots or Demo

- Embed a render screenshot: `![Render](docs/render.png)`  
- If available, link **`FinalProject.mp4`** or upload it to YouTube / Drive and link here  

## What I Learned

- Using **`bpy`** to automate scene setup instead of only clicking through the UI.  
- Managing **assets and materials** so a scene stays organized and reproducible.  
- Tradeoffs between **file size** (blend, textures, video) and what belongs in Git versus external hosting.  

## Future Improvements

- Parameterize key dimensions (terrain size, object counts) at the top of the script.  
- Document the exact Blender version and render settings used for the final submission.  
- Add a short “making of” storyboard or second camera pass for presentation.  

## Contents (when all files are present)

| File | Description |
|------|-------------|
| `FinalProject.blend` | Blender scene |
| `Blender_Final_Proj/FinalProject.py` | Python script in monorepo; use `FinalProject.py` at root after splitting |
| `FinalProject.mp4` | Optional recording |
| `BoatModel.FBX` | Optional boat asset |
| Texture images | e.g. bark, brick, roof |
