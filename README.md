# LineageOS 24.0 device tree — Xiaomi Redmi K30i 5G (picasso / picasso_48m)

Device tree for the **Xiaomi Redmi K30i 5G** (and K30 5G siblings, SM7250 /
lito), ported to **LineageOS 24.0 (Android 17)**.

## Upstream / credits

This is a fork of
**[Akitlove/android_device_xiaomi_picasso](https://github.com/Akitlove/android_device_xiaomi_picasso)**
(branch `lineage-23.0`), which itself builds on Qualcomm's and LineageOS's
device trees. All inherited commits keep their original authors.

The device tree is licensed under **Apache-2.0** (see `LICENSE`), like the
upstream tree.

## Changes in branch `lineage-24.0-port`

* `picasso: LineageOS 24.0 port` — the only commit on top of upstream:
  * assert `picasso_48m` so the OTA can be sideloaded on the 48 MP variant,
    and show **Redmi K30i 5G** as `marketname`/`model` (`PRODUCT_MODEL` plus
    the libinit vendor override);
  * `PRODUCT_OTA_ENFORCE_VINTF_KERNEL_REQUIREMENTS := false`: the 4.19 lito
    kernel does not enable `CONFIG_CFI_CLANG`, which Android 17's kernel FCM
    level 7 requires. Only the OTA kernel metadata check is skipped; the
    kernel/boot image are unaffected;
  * drop the Rising maintainer properties and the GMS/Pico-GApps hooks — this
    is a pure LineageOS build with no GMS vendor partition.

Sibling repository:
[android_device_xiaomi_sm7250-common](https://github.com/moyuwuhen601/android_device_xiaomi_sm7250-common)
(LineageOS 24.0 port of the shared SM7250 device tree).

## Attribution

The LineageOS 24.0 port — including the changes listed above and the matching
kernel and common-tree fixes — was done by
**[@moyuwuhen601](https://github.com/moyuwuhen601) working together with an AI
assistant ([Claude Code](https://claude.com/claude-code))**, 2026-11. The AI
assistance is disclosed in the commit trailer (`Co-Authored-By: Claude Code`).
Credits for the base device tree belong to Akitlove and the LineageOS authors.
