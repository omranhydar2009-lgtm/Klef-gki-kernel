# LI9 Kleaf migration overlay

This ZIP is an overlay for the existing `my kernel source` GitHub repository.

## Install
1. Make a backup/branch of the existing repository first.
2. Extract this ZIP at the repository root, preserving the `.github` and `config` folders.
3. Allow the files to merge/replace. The workflow at `.github/workflows/build-kernel.yml` is replaced.
4. Commit and push.
5. Open GitHub Actions -> **Build LI9 Kernel (Kleaf)** -> **Run workflow**.

## Fixed build target
- TECNO LI9 / ARM64 / 4K pages
- Android 15 GKI, Linux 6.6.66
- Kernel common commit from the supplied build manifest: `9de961d64`
- KernelSU Next tag: `v3.5.0`
- Kprobes enabled
- KPM and SUSFS disabled

## Important
This is a first migration build, not a guaranteed bootable kernel. The workflow intentionally stops if the pinned kernel commit, Kleaf target, final config, or Image output does not match expectations. Do not flash the result merely because the workflow is green. Compare the resulting Image and boot packaging against the known-working LI9 kernel first.

The AnyKernel3 package uses the WildKernels `gki-2.0` branch. Confirm its device/partition handling for LI9 before flashing. A successful build does not prove that the package is suitable for the device.
