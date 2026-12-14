# Vesper County: Street Legacy

An original third-person 3D open-world action game project built with Godot 4 and GDScript.

## Current project source

The full Godot source project supplied for the Windows build is stored at:

`source/VesperCounty_ExportReady_Source.tar.xz`

The archive extracts to `vesper_county/`, with `project.godot` at that project root. It contains the reported Milestone 1 foundation, Port Aurora world, NIGHTWATCH-01 Stage A, Phase 3 civilian vehicles and traffic, tests, and project documentation.

## Automated Windows build

This repository includes a GitHub Actions workflow:

`.github/workflows/build-windows.yml`

- Godot is pinned to **4.2.2 Standard** to match the project's Godot 4.2 feature baseline.
- The workflow downloads the matching Windows x86_64 editor and export templates on a GitHub-hosted Windows runner.
- It imports the project, executes all four included headless test suites, and exports a Windows Desktop Release using the existing GL Compatibility preset.
- A push to `main` that changes the source archive or workflow starts a build automatically.
- You can also run it manually from **Actions → Build Windows Release → Run workflow**.

When the export succeeds, download the `VesperCounty-Windows-Build` artifact. It contains `VesperCounty_Windows.zip` and test logs/results. Keep `VesperCounty.exe` and `VesperCounty.pck` together after extracting the ZIP.

## Verification status

A successful static file check is not the same as a successful Godot runtime test. Check the latest Actions run and its `TEST_RESULTS.txt` before treating a build as verified. The workflow deliberately reports test failures even if it was still able to produce an inspectable executable.

## Hardware and project status

The project currently uses GL Compatibility and primitive placeholder geometry. It is not a finished GTA-scale game. NPCs, police, combat, story missions, save/load, settings persistence, additional regions, and later NIGHTWATCH-01 stages remain future work.
