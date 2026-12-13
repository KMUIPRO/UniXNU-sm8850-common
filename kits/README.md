# kits/

SoC platform kit sources live here (mirroring UniXNU-sm8550-common's kits/Sm8550Platform).
The SM8850 platform kits (GPU platform helpers etc.) are not needed yet: iceland's board
drivers (package/adreno840/*, package/power/*) build directly from the device repository,
and the shared kits (ArmSmmu4K, XnuPrelink, VerifiedRoot, AdrenoFirmware, AdrenoPM4)
are provided by the UniXNU checkout itself.
