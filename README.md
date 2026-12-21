# Roblox and 3D Creator Skills

A clean, standalone export of 19 installed Codex skill packages. This repository keeps each package in its own directory and preserves included license, credit, and upstream-origin files. Package contents and authorship remain with their respective creators; inclusion here is not a claim of ownership.

## Roblox-focused starting points

- [`video-to-roblox-mocap`](video-to-roblox-mocap/) — video-to-animation workflows, R6/R15 guidance, capture setup, and checks. Its prior local workspace outputs are intentionally excluded.
- [`blender-character-workflow`](blender-character-workflow/) and [`model-characters`](model-characters/) — build and prepare character models and rigs.
- [`blender-image-to-3d`](blender-image-to-3d/) — make assets from image references. Local evaluation results are excluded.
- [`game-asset-modeling`](game-asset-modeling/) — engine-oriented asset preparation; use its optional pipeline only when a project's prerequisites and target fit.
- [`reference-modeling`](reference-modeling/) and [`capybala-object-anatomy`](capybala-object-anatomy/) — reference-led shape and proportion work.
- [`environment-artist`](environment-artist/), [`lowpoly-tree-generation`](lowpoly-tree-generation/), [`uv-guided-texturing`](uv-guided-texturing/), and [`vehicle`](vehicle/) — focused environment, vegetation, texture, and vehicle work.
- [`sculpt-models`](sculpt-models/) and the five [`scenario-zbrush-*`](scenario-zbrush-character-creature/) folders — optional sculpting and ZBrush specialists when that application is part of the workflow.

Additional installed packages included in the export: [`3d-generalist`](3d-generalist/), [`blender-image-to-3d`](blender-image-to-3d/), and [`use-3d-software`](use-3d-software/). See each `SKILL.md` for its intended scope.

## Roblox delivery reminder

A Blender, GLB, Babylon, Unity, or ZBrush check alone does not prove Roblox compatibility. Validate any final asset with the Roblox-compatible import, rig/material/collision requirements, and actual Studio or runtime checks appropriate to the project.

## Privacy and what was excluded

This export excludes the local mocap `workspace/`, image-to-3D evaluation results, Codex's built-in `.system` skills, Git metadata, and generated or machine-specific files. It contains no Roblox user ID, project ID, personal username, account credential, API-key value, or copied account data. `.gitignore` blocks common credential and local-output paths.

Before publishing, scan the working copy and review the GitHub repository visibility. Do not add private project assets or local work files.

## Licenses and source attribution

Keep each package's own `LICENSE`, `LICENSE-*`, `UPSTREAM.md`, `CREDITS.md`, `THIRD_PARTY.md`, and source notices with that package. In particular, some material uses noncommercial or share-alike terms; check the package's notices and upstream terms before redistribution or any commercial use. This index does not replace those terms.

## Contents

The 19 selected packages in this snapshot are: `3d-generalist`, `blender-character-workflow`, `blender-image-to-3d`, `capybala-object-anatomy`, `environment-artist`, `game-asset-modeling`, `lowpoly-tree-generation`, `model-characters`, `reference-modeling`, `scenario-zbrush-character-creature`, `scenario-zbrush-expert`, `scenario-zbrush-paint-render`, `scenario-zbrush-retopology-export`, `scenario-zbrush-sculpting`, `sculpt-models`, `use-3d-software`, `uv-guided-texturing`, `vehicle`, and `video-to-roblox-mocap`.
