# PUMA-GS

[简体中文](README.zh-CN.md)

This is the project repository for **PUMA-GS**, which will host the project source code and related resources. **HuiZhou_UW_dataset** is available here as one component of the project.

## Project code release

**The project source code will be organized and released as soon as possible after the paper is accepted.**

The PUMA-GS implementation will be published in this repository. The currently available resources are the HuiZhou_UW_dataset images, documentation, and integrity manifests.

## HuiZhou_UW_dataset

The dataset contains **248 underwater scene images across six scenes**.

**Scenes with color charts:** Coral Pinnacle, Folded Coral, Low Reef, and Pale Coral.

| Scene | Images | Format | Resolution (width × height) |
| --- | ---: | --- | --- |
| Coral Outcrop | 53 | JPEG | 931 × 525 |
| Coral Pinnacle | 50 | PNG | 3840 × 2160 |
| Folded Coral | 26 | PNG | 3840 × 2160 |
| Low Reef | 45 | PNG | 3840 × 2160 |
| Pale Coral | 22 | PNG | 3840 × 2160 |
| Reef Rubble | 52 | JPEG | 942 × 536 |
| **Total** | **248** | **105 JPEG + 143 PNG** | |

The original image files occupy **3,601,693,440 bytes** (approximately 3.60 GB / 3.35 GiB). Original scene names, filenames, and image bytes are preserved. All images are RGB.

### Download

Download the six scene archives from [dataset-v1.0.0](https://github.com/sjbzx/PUMA-GS/releases/tag/dataset-v1.0.0):

| Scene | Archive |
| --- | --- |
| Coral Outcrop | [HuiZhou_UW_dataset_coral_outcrop.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_coral_outcrop.zip) |
| Coral Pinnacle | [HuiZhou_UW_dataset_coral_pinnacle.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_coral_pinnacle.zip) |
| Folded Coral | [HuiZhou_UW_dataset_folded_coral.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_folded_coral.zip) |
| Low Reef | [HuiZhou_UW_dataset_low_reef.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_low_reef.zip) |
| Pale Coral | [HuiZhou_UW_dataset_pale_coral.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_pale_coral.zip) |
| Reef Rubble | [HuiZhou_UW_dataset_reef_rubble.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_reef_rubble.zip) |

Download all six archives to the same directory, then extract each into that directory. Their contents combine into this structure:

```text
HuiZhou_UW_dataset/
├── Coral Outcrop/
├── Coral Pinnacle/
├── Folded Coral/
├── Low Reef/
├── Pale Coral/
└── Reef Rubble/
```

The images are provided as Release assets. Cloning the repository or downloading GitHub's automatic “Source code” archive retrieves the documentation and manifests; download the scene archives above to obtain the images.

### Integrity checks

Download [SHA256SUMS.txt](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/SHA256SUMS.txt) alongside the six archives. On Linux, verify the downloads with:

```bash
sha256sum -c SHA256SUMS.txt
```

After extracting all six archives, individual image checksums can be verified from inside `HuiZhou_UW_dataset`:

```bash
sha256sum -c /path/to/PUMA-GS/metadata/SHA256SUMS.images.txt
```

[file_manifest.csv](metadata/file_manifest.csv) lists every image's relative path, byte size, SHA-256 checksum, dimensions, and format. [scene_summary.json](metadata/scene_summary.json) records scene-level statistics. Image paths in `file_manifest.csv` and `SHA256SUMS.images.txt` are relative to `HuiZhou_UW_dataset/`.

### License

The dataset images, metadata, and documentation in this release are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full license text.

When reusing the dataset, credit **HuiZhou_UW_dataset**, link [this repository](https://github.com/sjbzx/PUMA-GS) and the license, and indicate any changes. The project code's license will be specified when the code is released.
