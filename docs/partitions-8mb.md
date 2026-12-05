The 8 MiB flash variant is not covered by the current README, which lists the 4 MiB XZ000-G7 layout as the only supported one. I have a full dump from one 8 MiB unit and this PR documents its partition map so the layout can be reviewed and built against.

Source: `/proc/mtd` on the unit, read with `/dev/mtdNro` for each partition. Total flash is 0x800000 (8 MiB). Each dump was checked byte-exact against its `/proc/mtd` size.

| Partition | Name | Size | Bytes | Notes |
|---|---|---|---|---|
| mtd0 | uboot | 256 KiB | 262144 | |
| mtd1 | hwconfig | 64 KiB | 65536 | |
| mtd2 | rootfs1 | 3776 KiB | 3866624 | active bank |
| mtd3 | rootfs2 | 3776 KiB | 3866624 | inactive bank |
| mtd4 | userconfig | 320 KiB | 327680 | |

The two rootfs banks are the same size as the single bank on the 4 MiB board, so the 8 MiB unit appears to use an A/B scheme on top of the same firmware size.

Open question on uboot size: reading the layout, uboot has 256 KiB and the 8 MiB flash has room to grow it. Growing it would need space taken from another partition, most likely one of the rootfs banks, since the total is fixed. I have not made that change in this PR. I'd like the maintainer's view on whether the uboot partition should be enlarged for lz4 builds and extra commands, and which partition should give up the space.

Not verified:
- Whether U-Boot or the build scripts hardcode partition offsets. I have not read those sources.
- Whether the recovery paths (MaskROM, SPL and timed U-Boot recovery) work with a different uboot size.
- Behaviour on any other 8 MiB unit. This layout is from one dump.

Changes in this PR: documentation only, with no firmware image or build change.
