# Device record

## Target identity

| Field | Recorded value |
|---|---|
| Device | Lenovo Tab P11 (2nd Gen) |
| Model | TB350FU |
| Region / variant | Wi-Fi ROW |
| Fastboot product | `tulip_row_wifi` |
| Stock build observed | `TB350FU_S231044_260105_ROW` |
| Android version observed | Android 14 |
| Bootloader | Unlocked |
| Last recorded active slot | `a` |
| Last recorded slot A state | successful |
| Last recorded slot B state | not successful / not bootable |
| Last recorded USB host | Samsung Galaxy S24 Ultra + Termux |

The tablet serial number is intentionally not stored in this public repository.

## Previously observed bootloader properties

These values were recorded during the earlier diagnostic session. They must be re-read from the connected tablet before any future operation:

- `product: tulip_row_wifi`
- `is-userspace: no` while in bootloader Fastboot
- `unlocked: yes`
- `current-slot: a`
- Slot A was reported successful.
- Slot B was reported unsuccessful / unbootable.

## Previous partition-layout finding

The earlier Fastbootd inspection exposed logical A-slot partitions but did not expose the corresponding B-slot logical partitions. Attempts to address the missing B logical partitions failed because those partition names were absent.

This is a **known blocker**, not permission to erase, resize, recreate, or otherwise modify `super`. The stock layout and any proposed conversion procedure must be fully understood before proceeding.

## Required live checks

A future read-only diagnostic must capture, at minimum:

- product and unlocked state;
- current slot and slot success state;
- bootloader Fastboot versus Fastbootd;
- physical `super` size;
- logical partition names, sizes, and slot suffixes;
- whether the expected A and B logical partitions exist;
- USB transport stability.

Never use the recorded values above as a substitute for live checks.
