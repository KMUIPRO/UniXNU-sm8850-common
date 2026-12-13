# Agent instructions

This repository owns shared SM8850P resources and platform operations.
Keep board peripherals, firmware selection, partition layout, and power
policy in the device repository (`UniXNU-iceland-12g256g`). Preserve runtime source
filenames, classes, symbols, bundle IDs, and protocol IDs.

Hardware facts for the iceland 12GB+256GB unit (GIC bases, CPU topology, memory
reservations, UFS geometry) are recorded in `device-evidence/` (live FDT,
memory-map.json, gpt-layout.txt); verify additions against that capture.

Run builds from the UniXNU checkout:

    ./unixnu defconfig iceland_macos_defconfig -D ../UniXNU-iceland-12g256g
    ./unixnu fetch
    ./unixnu build kernel
