# AviumUI OP46B1

Unofficial AviumUI 16.2.2 ROM for the **OPPO Reno10 5G (OP46B1 / PCAM00)**,
with the release documentation, patch series, and OTA metadata needed to
reproduce, port, and maintain the build.

> ROM artifacts (`.zip`, `.img`, `.tar.gz`) are intentionally **not** tracked
> in git — see `.gitignore`. They live in the build/release directory.

## Contents

| Path | Description |
|------|-------------|
| `RELEASE_NOTES.md` | User-facing release notes for 16.2.2 (install steps, verified fixes, known limits) |
| `FINAL_REPORT.txt` | Full on-device acceptance report (boot, camera, Dock, factory-reset paths) |
| `repositories.txt` | Every source repo carrying AviumUI modifications: head commit, working-tree patch, port commit series |
| `patches/rom/` | Uncommitted working-tree fixes (text diffs) for the repos above |
| `patches/commits/` | Per-repo port commit series (`.series.patch`), indexed by `INDEX.txt` |
| `patches/kernel/` | Kernel build inputs (EROSF/ksu-susfs/graduation features) |
| `patches/fox/` | OrangeFox recovery build inputs for OP46B1 |
| `ota/ota.json` | OTA metadata draft (version, size, SHA256, recovery image info) |

## Build inputs

- Base: LineageOS 16.2.2 tree for OP46B1, per `repositories.txt`
- Partitions: `/system` EROFS (lz4hc,9), `/vendor` + `/odm` ext4, `/data` f2fs with `fileencryption=ice`
- Recovery: OrangeFox R12.0 (`orangefox_OP46B1.img`, byte-identical to the one embedded in the OTA zip)

## Install

1. Boot into OrangeFox R12.0
2. For a clean install: Wipe → **Format Data**
3. Flash the release ZIP (or `fox flash <zip>`)
4. Reboot and complete the first-boot wizard

See `RELEASE_NOTES.md` for the full known-limitations list (factory-reset
behavior on this recovery side).

## License

Code changes are documented as patches here; the ROM is unofficial and
built on top of LineageOS — see `LICENSE`.
