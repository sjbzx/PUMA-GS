# PUMA-GS

[English](README.md)

本仓库是 **PUMA-GS** 项目的代码与相关资源仓库。**HuiZhou_UW_dataset** 是项目内容的一部分，目前已公开。

## 项目代码开源计划

**项目源代码将在论文接收后尽快整理并开源。**

PUMA-GS 的实现代码后续将在本仓库中发布。目前已提供 HuiZhou_UW_dataset 数据集、数据说明与完整性校验清单。

## HuiZhou_UW_dataset 数据集

该水下场景图像数据集包含 **6 个场景、248 张图片**。

**带色卡的场景：Coral Pinnacle、Folded Coral、Low Reef、Pale Coral。**

| 场景 | 图片数量 | 格式 | 分辨率（宽 × 高） |
| --- | ---: | --- | --- |
| Coral Outcrop | 53 | JPEG | 931 × 525 |
| Coral Pinnacle | 50 | PNG | 3840 × 2160 |
| Folded Coral | 26 | PNG | 3840 × 2160 |
| Low Reef | 45 | PNG | 3840 × 2160 |
| Pale Coral | 22 | PNG | 3840 × 2160 |
| Reef Rubble | 52 | JPEG | 942 × 536 |
| **合计** | **248** | **105 张 JPEG + 143 张 PNG** | |

原始图片共 **3,601,693,440 字节**（约 3.60 GB / 3.35 GiB），均为 RGB 图像。场景名称、图片文件名与图片内容保持原样。

### 下载方式

请在 [dataset-v1.0.0 发布页](https://github.com/sjbzx/PUMA-GS/releases/tag/dataset-v1.0.0) 下载以下 6 个场景压缩包：

| 场景 | 下载链接 |
| --- | --- |
| Coral Outcrop | [HuiZhou_UW_dataset_coral_outcrop.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_coral_outcrop.zip) |
| Coral Pinnacle | [HuiZhou_UW_dataset_coral_pinnacle.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_coral_pinnacle.zip) |
| Folded Coral | [HuiZhou_UW_dataset_folded_coral.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_folded_coral.zip) |
| Low Reef | [HuiZhou_UW_dataset_low_reef.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_low_reef.zip) |
| Pale Coral | [HuiZhou_UW_dataset_pale_coral.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_pale_coral.zip) |
| Reef Rubble | [HuiZhou_UW_dataset_reef_rubble.zip](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/HuiZhou_UW_dataset_reef_rubble.zip) |

将 6 个压缩包解压到同一目录，即可合并得到：

```text
HuiZhou_UW_dataset/
├── Coral Outcrop/
├── Coral Pinnacle/
├── Folded Coral/
├── Low Reef/
├── Pale Coral/
└── Reef Rubble/
```

图片保存在 Releases 的场景压缩包中。克隆本仓库或下载 GitHub 自动生成的“Source code”压缩包可以获取说明与校验清单；获取图片请使用上表中的场景下载链接。

### 完整性校验

将 [SHA256SUMS.txt](https://github.com/sjbzx/PUMA-GS/releases/download/dataset-v1.0.0/SHA256SUMS.txt) 与 6 个场景压缩包放在同一目录，在 Linux 下运行：

```bash
sha256sum -c SHA256SUMS.txt
```

解压全部场景后，也可以进入 `HuiZhou_UW_dataset` 目录，对每张图片逐一校验：

```bash
sha256sum -c /path/to/PUMA-GS/metadata/SHA256SUMS.images.txt
```

[file_manifest.csv](metadata/file_manifest.csv) 列出每张图片的相对路径、字节数、SHA-256 校验值、分辨率和格式；[scene_summary.json](metadata/scene_summary.json) 提供各场景的统计信息。元数据中的图片路径均相对于 `HuiZhou_UW_dataset/` 目录。

### 许可证

本次发布的数据集图片、元数据与说明文档采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)；完整许可文本见 [LICENSE](LICENSE)。

使用数据集时，请注明 **HuiZhou_UW_dataset**、提供[本仓库链接](https://github.com/sjbzx/PUMA-GS)及许可协议链接，并说明是否进行过修改。项目代码的许可证将在代码发布时另行说明。
