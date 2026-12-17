# Installation plan

This document defines the intended workflow. It is not a flashing guide and contains no commands that write to the tablet.

## Stage 0 — preserve current state

- Keep the tablet on its current stock OS.
- Keep the bootloader unlocked.
- Do not alter slots or partitions.
- Back up anything important before any future installation attempt.

## Stage 1 — prepare the S24 Ultra

Termux is the only host environment. The repository will eventually provide a bootstrap script that checks the Android version, Termux packages, storage, USB permissions, and the presence of compatible ADB/Fastboot binaries.

Tool installation must be reproducible and sourced from maintained, verifiable releases. The workflow must account for the fact that Termux USB host access is not identical to ordinary Linux USB access.

## Stage 2 — read-only tablet audit

The tablet is connected by USB-C. Diagnostics must use the currently attached USB device and must not assume a stable `/dev/bus/usb` path.

The audit must stop if:
- the connected device is not `tulip_row_wifi`;
- the bootloader is locked;
- the device is not in the expected Fastboot mode;
- the required partition inventory cannot be read;
- the A/B layout differs from the reviewed manifest;
- USB commands time out or the connection is interrupted.

## Stage 3 — acquire and verify the ROM package

The repository must pin one exact release, not silently download a moving “latest” build.

Before extraction or flashing:
- verify the archive checksum from a separately recorded trusted manifest;
- verify every extracted image checksum;
- record the release version, source URL, file size, and hash;
- reject missing, extra, or mismatched required images.

Do not store multi-gigabyte ROM binaries in Git history. Download them to local Termux storage.

## Stage 4 — stock-to-Lineage preparation

This is the unresolved stage. It must be based on a documented method for this exact TB350FU ROW stock firmware.

No installer should be written by guessing partition sizes, copying A-slot metadata to B, or assuming that an update package can convert stock partition metadata.

## Stage 5 — install

A future installer must:
- run on the S24 Ultra;
- identify exactly one intended tablet;
- verify device identity, unlock state, mode, partition map, image hashes, and available space;
- display a complete write plan before asking for confirmation;
- stop on the first failed command;
- never erase user data or metadata unless a separately documented and unavoidable requirement is approved;
- never switch slots or reboot automatically after an error.

## Stage 6 — verify boot

After installation, verify the selected slot, Android boot, device identity, storage, Wi-Fi, audio, touch, cameras, charging, and recovery access. Keep the bootloader unlocked.

## Release acceptance

A repository release is install-ready only when the stock conversion method and installer have been reviewed against the actual tablet state. A successful download or a checksum match alone does not make a ROM safe to flash.
