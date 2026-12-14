# Vesper County: Street Legacy

Original third-person 3D open-world action game project built with Godot 4 and GDScript.

## Source project

The complete user-supplied source archive is stored as 13 Base64 text parts in `source/`. The GitHub Actions workflow joins those parts, decodes the original TAR.XZ archive, verifies its SHA-256 checksum, and extracts the project before building.

The archive extracts to `vesper_county/` and contains the project supplied for this build, including the Milestone 1 foundation, Port Aurora world, NIGHTWATCH-01 Stage A, Phase 3 civilian vehicles and traffic, four headless test suites, and project documentation.

## Build Windows release without installing Godot locally

The workflow is `.github/workflows/build-windows.yml`.

- Uses a GitHub-hosted Windows runner.
- Downloads the official Godot **4.2.2 Standard** editor and matching export templates.
- Imports the project, attempts all four supplied headless test suites, and exports the existing **Windows Desktop x86_64 Release** preset.
- Keeps the project's GL Compatibility renderer.
- Starts automatically when source parts or the workflow change on `main`; it can also be started manually with `workflow_dispatch`.

Godot 4.2.2 is pinned as a compatibility choice for this project's `config/features=4.2` setting. It is a stable maintenance release, not an LTS designation.

## Download the Windows build

After a successful export, open the completed Actions run and download the `VesperCounty-Windows-Build` artifact. It contains `VesperCounty_Windows.zip` and available build/test reports.

Extract the ZIP before starting the game. Keep `VesperCounty.exe` and `VesperCounty.pck` in the same folder.

A workflow with failed headless tests may still upload an executable for inspection, but it is not a verified passing build. An Actions export also does not replace an interactive gameplay test on the target Windows PC.

## Current scope

The supplied project still uses primitive placeholder geometry. It is an early playable prototype, not a finished GTA-scale game. NPCs, police, combat, story missions, save/load, settings persistence, additional regions, audio, and later NIGHTWATCH-01 stages remain future work.
