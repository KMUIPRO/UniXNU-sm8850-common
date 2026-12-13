# UniXNU-sm8850-common (reconstructed, 12GB+256GB iceland)

Shared SM8850P (Snapdragon 8 Elite Gen 5, "canoe"/"kaanapali") platform support for UniXNU,
reconstructed for the **OnePlus Pad 3 Pro (OPD2513, iceland, 12GB+256GB)** adaptation.

The iceland author's private feed (`UniXNU-sm8850-common@8ac73efc…`) is not published.
This tree was rebuilt from public sources and the device's own live FDT:

- Base structure/skeleton: [Sunshineix/UniXNU-sm8850-common](https://github.com/Sunshineix/UniXNU-sm8850-common) @ `01dc053d` (the public SM8850 feed used by the booting pma120 port)
- Layout/patch-series conventions: [UniXNU/UniXNU-sm8850-common](https://github.com/UniXNU/UniXNU-sm8550-common)
- Hardware facts (gic/ufs/smmu/uart/cpus/gpu): the 12GB+256GB unit's live FDT
  (`device-evidence/fdt.live.dts.txt`, `memory-map.json`)

## Scope

- SoC facts: `soc.toml`
- Kernel configuration fragment: `configs/sm8850.config` (intentionally minimal; the
  device defconfig carries the switches)
- SoC device tree include: `dts/sm8850.dtsi` (labels `ufshc`/`ufsphy_mem` match the
  `&ufshc`/`&ufsphy_mem` references in `UniXNU-iceland/dts/iceland.dts`)
- XNU SoC patch series: `patches/xnu-12377/series`
  - `platform-power.patch` – XNU_SHENG_PMGR hook block required by the os-level
    `zzz-boot-progress.patch` context (inert unless XNU_SHENG_PMGR is defined)
  - `native-smp-secondary.patch` – secondary CPUs numbered by MPIDR Affinity1
    (SM8850P prime cores 0x10000/0x10100); required for 8-core SMP
- `patches/xnu/` mirrors the same two patches (pma120-style series layout)

## Wired into the iceland device repo

`UniXNU-iceland-12g256g/feeds.toml` declares `local = "../UniXNU-sm8850-common"`, and
`board.toml` consumes `soc:configs/sm8850.config`, `soc:patches/xnu-12377/series` and
`soc:dts`. With this tree in place all SoC references resolve.

## Notes

- The XNU patch series order the device expects is: arch (UniXNU/profiles/arch/arm64e) →
  soc (this tree) → os (macos-27.3-26C5035r profile) → device (iceland). The device's
  board-level patch contexts (e.g. `boot_progress_stage("original PMGR nub returned")`)
  were written against exactly this chain.
