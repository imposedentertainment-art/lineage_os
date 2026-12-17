# Lenovo Tab P11 (2nd Gen) TB350FU ROW — LineageOS

This repository is the source of truth for preparing and installing a compatible LineageOS build on one device:

- **Device:** Lenovo Tab P11 (2nd Gen), Wi-Fi / ROW
- **Model:** TB350FU
- **Bootloader product:** `tulip_row_wifi`
- **Stock firmware observed:** `TB350FU_S231044_260105_ROW`
- **Host:** Samsung Galaxy S24 Ultra running Termux
- **Connection:** wired USB-C, using Android USB host access from Termux

This is an Android-only workflow. A desktop PC is not part of the plan.

## Current status: preparation only

**Do not run a flashing command from this repository yet.** The current tablet is still on Lenovo stock firmware. Its bootloader is unlocked, but its dynamic-partition / A-B layout has not been proven compatible with the available community installer.

The previously examined Tv14 package did not provide a safe, verified stock-to-Lineage first-install path for this tablet. The later Tv18 package explicitly describes itself as requiring an already prepared LineageOS A/B installation. It is therefore not a valid first-install package for the tablet in its current state.

The repository will not contain a flash routine until the stock-to-Lineage partition preparation method, all required images, their hashes, and a recovery path have been independently checked.

## Project principles

1. Identify the exact tablet before every operation.
2. Keep the bootloader unlocked. Never relock it while running modified firmware.
3. Preserve user data unless a documented, necessary step explicitly requires otherwise.
4. Verify every downloaded archive and image against a trusted checksum manifest.
5. Check the complete partition layout before writing any image.
6. Fail closed: an unknown device, missing partition, checksum mismatch, USB interruption, or unexpected Fastboot mode must stop the workflow.
7. Never automatically reboot after a failed or incomplete flash.
8. Keep large ROM binaries outside Git history. The repo stores scripts, manifests, provenance, and instructions; downloads are pinned and verified.

## Intended workflow

1. Termux clones or updates this public repository.
2. Termux installs/validates the required Android-side tools.
3. The S24 Ultra connects to the tablet over USB-C.
4. Read-only diagnostics identify the device, bootloader state, active slot, Fastboot mode, partition inventory, and available storage.
5. The host downloads the approved device-specific package and verifies it.
6. A separate, reviewed installer may be added only after the stock partition preparation route is proven.
7. Installation runs from the S24 Ultra. The tablet is not expected to run the installer itself.

## Repository map

- `docs/DEVICE.md` — known hardware and bootloader facts.
- `docs/INSTALL-PLAN.md` — installation stages and release acceptance criteria.
- `docs/STATUS.md` — current blockers and what has not been verified.
- `scripts/README.md` — script policy and execution stages.

## Important distinction

Unlocking the bootloader is not the same as preparing the A/B dynamic-partition layout required by a particular ROM package. A package that updates an existing LineageOS installation must not be treated as a stock conversion installer.

See [STATUS](docs/STATUS.md) before doing anything to the tablet.
