# Cloud Windows Build Guide

The user's PC does not need Godot installed. GitHub Actions downloads Godot and the export templates on a GitHub-hosted Windows runner.

## Project and source archive

The uploaded project archive is stored as 13 Base64 text parts under `source/`. The workflow:
1. Joins the parts in filename order.
2. Decodes the original TAR.XZ archive.
3. Verifies SHA-256 `48c37e31e64863547249d1b3e8a70945e1cbc2b0c9f2a8d95e55bcafe1d6952b`.
4. Extracts `vesper_county/project.godot`.

Do not rename the parts or change their contents without updating the workflow and expected checksum.

## Pinned engine

Godot **4.2.2 Standard**, Windows x86_64. The project config declares the 4.2 feature baseline and uses GDScript with GL Compatibility. 4.2.2 is a stable maintenance release, not an LTS release.

The workflow downloads the official editor and its matching export templates, installing them in the version-specific Godot export-template directory.

## Start a build

1. Open the repository **Actions** tab.
2. Select **Build Windows Release**.
3. Click **Run workflow** and choose the `main` branch.
4. Open the workflow run and inspect its job logs.
5. After the run completes, download the **VesperCounty-Windows-Build** artifact.

A push to `main` that changes the source parts or workflow also triggers a build.

## Output files

The release ZIP is expected to contain:
- `VesperCounty.exe`
- `VesperCounty.pck`
- `README.txt`
- `LICENSES.txt`
- `BUILD_INFO.txt`

Keep the executable and PCK in the same directory. Extract the ZIP completely before running the executable.

## Test and verification policy

The workflow attempts:
- `res://tests/test_milestone_1.gd`
- `res://tests/test_milestone_2.gd`
- `res://tests/test_nightwatch_stage_a.gd`
- `res://tests/test_phase_3.gd`

Results and logs are uploaded with the build artifact. Export is attempted even if an individual suite fails, but the workflow is marked failed after artifact upload. A failed test run is not described as a verified release.

GitHub Actions export verifies the build pipeline only. It does not perform full interactive playtesting, vehicle physics testing, or performance benchmarking on the user's laptop.
