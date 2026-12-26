# UCS-Builds

UCS-Builds holds the GitHub Actions workflow that builds the UCS kernel
image from a `UCS-kernel` commit and publishes the prebuilt distribution,
called **Lenix**, as a GitHub artifact and GitHub Release. The kernel itself
keeps the UCS name and version banner; only release-facing names use Lenix.

## Contents

- `.github/workflows/build-kernel.yml` — GitHub Actions workflow that:

  1. Checks out `OpenSoft-Foundation/UCS-kernel` at a given ref
     (`workflow_dispatch` input `kernel_ref`, defaults to `main`).
  2. Installs build dependencies (`build-essential`, `gcc`, `python3`,
     `qemu`, etc.).
  3. Clones sibling repositories (`moonshine`, `UCShell`, `Kadaver`,
     `pkgman`, `Bash-UCS`, `UCS-Build-Tools`) next to `UCS-kernel`.
  4. Builds the static non-PIE x86_64 `ET_EXEC` bash payload
     (`Bash-UCS/scripts/build-bash.sh`).
  5. Stages the resulting bash binary into `disk/bin/bash`.
  6. Builds the kernel image (`make -C UCS-kernel` →
     `../Builds/ucs.img`).
  7. Runs `tools/test_boot.py` (serial shell/memory/ring‑3, Ctrl+C
     interrupt, PS/2 keyboard IRQ).
  8. Uploads the built image as the arch-specific `lenix-<arch>-image`
     artifact (currently `lenix-x86_64-image`).
  9. Publishes a GitHub Release named `Lenix <version>` with
     `lenix-<arch>.img` attached (currently `lenix-x86_64.img`):
     - Push to `main` (or non-`v*` `kernel_ref`) → unstable prerelease titled
       `Lenix unstable-<short-commit>`, tagged `unstable-<short-commit>`.
     - Push of a `v*` tag (or `kernel_ref` starting with `v`) → full stable
       release titled `Lenix <tag>`, tagged with the version and marked latest.
     - Re-running a build for an existing tag updates that release's asset
       and metadata, removing stale assets with old filenames.

## Setup

None required. All sibling repositories
(`moonshine`, `UCShell`, `Kadaver`, `pkgman`, `Bash-UCS`, and
`UCS-kernel`) are public, so the workflow clones them without
authentication.

## Triggers

- `workflow_dispatch` — run manually with optional `kernel_ref`
  (a `v*` ref produces a stable release, anything else a prerelease).
- Push to `main` (prerelease) or tags matching `v*` (full release).
