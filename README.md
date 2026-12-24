# dada-aosp manifest

Pinned Repo manifests for building Qualcomm CodeLinaro Android 17 on Xiaomi 15 (`dada`).

## Files

The table below describes each manifest file in this repository.

| File | Purpose |
| --- | --- |
| `default.xml` | Unified manifest that combines pinned QSSI (`LA.QSSI.17.0.r1-13400-qssi.0`), vendor (`LA.VENDOR.15.4.0.r1-22500-pakala.QSSI16.0`), and `dada-aosp` device and hardware projects |
| `kernel.xml` | Sibling workspace manifest for `kernel_xiaomi_sm8750`, `kernel_xiaomi_sm8750-devicetrees`, and `kernel_xiaomi_sm8750-modules` |
| `clo-lock.json` | Machine-readable record of the pinned CodeLinaro tags, manifest branch, and techpack inclusion records |

## Syncing

Use [dada-aosp/builder](https://github.com/dada-aosp/builder) (`./scripts/sync.sh`) to initialize and sync both `default.xml` and `kernel.xml`. Use `scripts/bump_clo_manifest.py` from [dada-aosp/builder](https://github.com/dada-aosp/builder) to regenerate `default.xml`, `kernel.xml`, and `clo-lock.json` when moving to newer CodeLinaro tags.

## Upstream and credits

These manifests combine pinned tags from [Qualcomm CodeLinaro](https://git.codelinaro.org/clo/la) and the [Android Open Source Project](https://source.android.com) with device, hardware, and kernel repositories derived from [xiaomi-dada](https://github.com/xiaomi-dada) and [The LineageOS Project](https://github.com/LineageOS).

## License

This repository is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
