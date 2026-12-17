# Project status

**State:** blocked at first-install method validation.  
**Tablet state:** still running Lenovo stock OS; bootloader unlocked.  
**No approved flashing script exists in this repository yet.**

## Known blockers

1. The previous Tv14 attempt did not complete. A transfer to `boot_a` was interrupted, and the tablet remained in Fastboot. The device was subsequently recovered to a responsive Fastboot connection.
2. The Tv14 package's expected A/B logical-partition layout was not present on the tablet.
3. The Tv18 package documentation says it is intended for an already prepared LineageOS A/B installation and is not for an unprepared stock layout.
4. The stock-to-Lineage partition preparation process has not been independently verified.
5. A reliable, device-specific recovery route from every intermediate state has not yet been established.

## Prohibited until the blockers are resolved

- Do not flash the Tv14 or Tv18 both-slots package onto the current stock layout.
- Do not flash or erase `super`.
- Do not erase `userdata` or `metadata`.
- Do not change the active slot to B as an experiment.
- Do not run a script intended for an existing LineageOS installation as a first-install procedure.
- Do not reboot into Android after a partial or failed write.

## New stock-layout research (17 December 2026)

Lenovo's official PSREF identifies the TB350FU storage as UFS 2.2. A community MTK scatter for the same `tulip_row_wifi` project contains a UFS LU2 `super` partition of 9 GiB and a following `userdata` partition. However, that scatter is tagged for an Android 13-era build, not the tablet's recorded Android 14 / S231044 firmware. It is supporting evidence only and must not be used as a flash map. See [RESEARCH-STOCK-LAYOUT](RESEARCH-STOCK-LAYOUT.md).

This means the next investigation should focus on the current stock `super` metadata and logical partition groups, not assume that the physical `super` partition is absent.

## Evidence reviewed

The SourceForge Tv18 release page describes the Tv18 fastboot package as an explicit both-slots update for an already working, prepared LineageOS A/B installation. It says the installer checks that the required logical partitions already exist and does not automatically prepare an unconfigured stock layout.

Release page:
https://sourceforge.net/projects/tb350fu-lineageos/files/lineage-24.0-20261109-TB350FU-S231044-gki-5.10.269-Tv18-r01/

The upstream release page is third-party project material, not an official Lenovo or LineageOS release.

## What must be proven before an installer is approved

- Exact stock partition map for this TB350FU ROW firmware.
- A documented stock-to-Lineage conversion method for this exact device and firmware.
- The exact required partition metadata / super layout and how it is safely created.
- Complete download inventory, provenance, and SHA-256 hashes.
- A read-only preflight that verifies every target partition before the first write.
- Explicit handling of interrupted USB transfers and Fastboot reconnects.
- A tested recovery route that does not depend on an unverified second slot.

Only after these checks pass should a flash script be added.
