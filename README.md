# UCS-Builds

UCS-Builds holds the GitHub Actions workflow that builds the UCS kernel
image from a `UCS-kernel` commit and publishes it as a GitHub artifact
(and optionally as a release).

## Contents

- `.github/workflows/build-kernel.yml` — GitHub Actions workflow that:

  1. Checks out `OpenSoft-Foundation/UCS-kernel` at a given ref
     (`workflow_dispatch` input `kernel_ref`, defaults to `main`).
  2. Installs build dependencies (`build-essential`, `gcc`, `python3`,
     `qemu`, etc.).
  3. Clones sibling repositories (`moonshine`, `UCShell`, `Kadaver`,
     `pkgman`, `Bash-UCS`) next to `UCS-kernel`.
  4. Builds the static non-PIE x86_64 `ET_EXEC` bash payload
     (`Bash-UCS/scripts/build-bash.sh`).
  5. Stages the resulting bash binary into `disk/bin/bash`.
  6. Builds the kernel image (`make -C UCS-kernel` →
     `../Builds/ucs.img`).
  7. Runs `tools/test_boot.py` (serial shell/memory/ring‑3, Ctrl+C
     interrupt, PS/2 keyboard IRQ).
  8. Uploads the built image as the `ucs-kernel-image` artifact.

## Setup

Add a secret named `ORG_PAT` to this repo
(Settings → Secrets and variables → Actions → Repository secrets). It
must be a GitHub PAT with read access to all private sibling repos:

- `OpenSoft-Foundation/moonshine`
- `OpenSoft-Foundation/UCShell`
- `OpenSoft-Foundation/Kadaver`
- `OpenSoft-Foundation/PKGMan`
- `OpenSoft-Foundation/Bash-UCS`
- `OpenSoft-Foundation/UCS-kernel`

## Triggers

- `workflow_dispatch` — run manually with optional `kernel_ref`.
- Push to `main` or tags matching `v*`.

The workflow requires the `ORG_PAT` secret because several sibling repos
are private.
