# Stock partition research — TB350FU ROW

**Status: evidence collected, conversion method still unverified. Do not flash from this document.**

## Confirmed device storage family

Lenovo's official PSREF for the Tab P11 (2nd Gen) lists 64 GB and 128 GB storage as UFS-based MCP, UFS 2.2:
https://psref.lenovo.com/Product/Lenovo_Tablets/Tab_P11_2nd_Gen

This confirms that the TB350FU platform uses UFS storage. It does not establish the exact partition map of this individual tablet or its S231044 firmware.

## Community stock scatter file

A public community repository contains an MTK scatter file for project `tulip_row_wifi`, on branch:

`sys_mssi_t_64_cn_armv82_wifi_row-user-13-TP1A.220624.014-124-release-keys`

Source:
https://github.com/mosya234/TB350FU/blob/sys_mssi_t_64_cn_armv82_wifi_row-user-13-TP1A.220624.014-124-release-keys/MT6789_Android_scatter.txt

The UFS layout in that file lists:
- `super` in UFS LU2, starting at `0x51000000`, size `0x240000000` (9 GiB).
- `userdata` after it, starting at `0x291000000`.
- Separate early-firmware and boot-related A/B partitions.

This is useful evidence that a UFS `super` partition exists in a TB350FU ROW stock layout. It is **not** a verified map for the tablet's current `TB350FU_S231044_260105_ROW` build: the scatter branch identifies an Android 13-era build tag, while the tablet's recorded firmware is Android 14 / S231044. Do not reuse its addresses or sizes for flashing or partition modification.

## What this changes

The earlier investigation should not treat the missing B logical partitions as proof that the physical `super` partition is absent. A more likely area to investigate is the actual dynamic-partition metadata and slot/group configuration inside the current stock `super`, alongside the current Fastbootd view.

Android's documentation explains that dynamic partitions are managed through metadata inside `super`; retrofit configurations and normal dynamic-partition devices have different requirements:
- https://source.android.com/docs/core/ota/dynamic_partitions/implement
- https://source.android.com/docs/core/architecture/partitions

These generic Android documents do not prescribe a TB350FU conversion procedure.

## Required next evidence

1. Obtain the exact S231044 ROW stock firmware package from a trustworthy source and inspect its manifest/images without flashing.
2. Identify the exact storage size variant of this tablet.
3. Capture a fresh, read-only Fastboot/Fastbootd inventory from this tablet.
4. If possible, obtain and inspect the current stock `super` metadata/image read-only, then compare it with the Tv18 package's required logical partition names, sizes, groups, and slot configuration.
5. Find a device-specific, repeatable stock-to-Lineage preparation procedure, with a recovery path, before writing any partition.

## Safety boundary

Do not flash the community scatter file, a guessed `super_empty.img`, a stock `super.img`, or any Tv14/Tv18 image as an experiment. Do not erase, resize, recreate, or rewrite `super`, `userdata`, or `metadata` until the exact current firmware layout and supported conversion process are proven.
