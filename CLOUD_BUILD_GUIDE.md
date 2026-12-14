# Cloud Windows Build Guide

This repository builds the supplied Godot project on a GitHub-hosted Windows runner. The developer's personal computer does not need Godot installed.

## Pinned engine

The workflow currently uses Godot **4.2.2 Standard**, Windows x86_64. This is a deliberate compatibility pin based on the project's `config/features` value of `4.2` and its existing Windows build guide. It is not described as an LTS release.

## Run the build

1. Open the repository's **Actions** tab.
2. Select **Build Windows Release**.
3. Select **Run workflow** and use the `main` branch.
4. Open the completed run.
5. Download the **VesperCounty-Windows-Build** artifact.

A source-archive or workflow update pushed to `main` also triggers the workflow.

## Output

The ZIP is expected to contain:

- `VesperCounty.exe`
- `VesperCounty.pck`
- `README.txt`
- `LICENSES.txt`
- `BUILD_INFO.txt`

The executable and PCK must remain in the same folder. Extract the ZIP fully before running the executable.

## Test behavior

The workflow imports the project and attempts the four provided SceneTree suites. It records each result in `build-reports/TEST_RESULTS.txt` and keeps individual logs.

The release export is attempted even when a test suite fails, so an inspectable build can still be produced. In that case, the workflow is marked failed and the artifact must not be described as a verified passing build.

## Known limits

- GitHub Actions builds the Windows executable, but it does not perform a full interactive gameplay test.
- A generated executable is not proof that all vehicle physics, traffic behavior, or performance targets work correctly.
- The project source archive is the exact source supplied for this build. Update that archive when the Godot project changes.
