# Vulkan Medical Volume Viewer · Downloads

[下载 v1.2 气道差异复核试用 ZIP](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.2/VulkanMedicalVolumeViewer-v1.2-win-x64-lung-review.zip) · [v1.2 发布说明](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/tag/v1.2) · [所有版本](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases)

Vulkan CT 查看与肺部复核工具。用于软件演示和研究体验，请勿用于临床诊断。

## v1.2 气道差异复核试用

在 Windows x64 上完整解压 ZIP，双击 `Launch-Demo.cmd`，再按 `START-HERE.html` 打开合成复核。在 **Cases** 导入随包的 `Airway-Candidate.dcm`，逐区定位、采纳或保留改动。保存后可重开继续，并交付含区域证据的 HTML、DICOM SEG 和病例 ZIP。体验使用预置遮罩，需要支持 Vulkan 的显卡驱动。 [SHA-256 清单](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.2/SHA256SUMS.txt)

需要随包提供自动分割模型时，可使用下面的 v1.0 肺部模型安装版或 v0.9 全功能安装版。

## 100 秒看懂 CT 分割复核

这是一款离线运行的 Windows 桌面工具。打开一套真实胸部 CT，自动标出肺叶与气道，再从 3D 定位到原始切面，做局部修正并保存。视频最后演示如何把结果导出成 HTML 报告和病例 ZIP。

普通话配音 · 首页预览为 1080p · [下载 4K UHD 原片（45 MB）](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.0-rc1/VulkanMedicalVolumeViewer-v1.0-Product-Intro-4K-zh-CN.mp4)

https://github.com/user-attachments/assets/e45b0f02-6bc7-4452-aa0e-8822777a96ae

演示使用公开的 NLST-110494 基线 CT。[NLST 数据来源](https://doi.org/10.7937/TCIA.HMQ8-J677) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## v1.0 Windows x64 离线候选版下载

- **轻量免安装版**。下载 [轻量 ZIP](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.0-rc1/VulkanMedicalVolumeViewer-v1.0-win-x64-lung-review.zip)，解压后双击 Launch-Demo.cmd。
- **肺部模型安装版**。下载 [单文件安装器](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.0-rc1/VulkanMedicalVolumeViewer-v1.0-win-x64-lung-models-Setup.exe)，安装后从开始菜单打开 Vulkan Medical Volume Viewer v1.0 Candidate。R231、TotalSegmentator 五肺叶和气道模型随包。
- 两种包都从包内 START-HERE.html 开始，使用合成病例练习。[SHA-256 清单](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/download/v1.0-rc1/SHA256SUMS.txt)

## 真实 CT 分割与气道修正

使用 NLST-110494 的基线序列实录双层推理、三切面和 3D 预览、邻层检查与局部修正。复核选中的孤立模型片段后，示例移除了 82 个气道体素，肺叶遮罩保持一致。

https://github.com/user-attachments/assets/de81a42f-00d6-48ea-a875-32cd4f277fa3

数据来自 National Lung Screening Trial Research Team (2013)，Data from the National Lung Screening Trial (NLST)，The Cancer Imaging Archive，经 NCI Imaging Data Commons 获取。[数据集 DOI](https://doi.org/10.7937/TCIA.HMQ8-J677) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [TCIA 数据使用政策](https://www.cancerimagingarchive.net/data-usage-policies-and-restrictions/)

## v1.0 Windows x64 离线候选版演示

约 4 分钟，中文字幕。使用候选版构建 d59ea6e 和包内合成病例。

https://github.com/user-attachments/assets/58fc07c3-4acf-4402-9d69-189660d8909d

- **00:05** 启动、三切面和 3D 查看
- **00:26** 手工分割、撤销重做和 Ctrl 拾取
- **01:07** 多病例工作台与肺叶、气道双层复核
- **01:39** 气道断开区域的标记、修正和复检
- **02:45** HTML、DICOM SEG、病例 ZIP 导出及导入

## v0.9 公开下载

| 下载方式 | 操作 |
| --- | --- |
| 轻量免安装 ZIP | 下载文件名以 `-lung-review.zip` 结尾的包，完整解压到可写目录，双击 `Launch-Demo.cmd`。 |
| 全功能安装版 | 下载 `-full-Setup.exe` 和 `-VISTA3D-01.zip` 至 `-VISTA3D-05.zip`。将 6 个文件放在同一目录，保持分卷为 ZIP，再运行 Setup。 |

安装或解压后打开 `START-HERE.html`，按交接指南体验病例切换、气道修正、HTML 导出和病例迁移。全功能版同时提供 R231 双肺、TotalSegmentator 常规结构、五肺叶和气道，以及 VISTA3D 点选分割。

全功能版要求 Windows 11 x64 和支持 Vulkan 的显卡驱动。VISTA3D 另需支持 CUDA 12.8 的 NVIDIA GPU 和驱动。Setup 暂未签名。每个附件的 SHA-256 见 Release，第三方许可随安装介质提供。

VISTA3D 模型权重由 NVIDIA Corporation 按 NVIDIA Open Model License 提供。CUDA 和 cuDNN 运行时随软件提供，供该应用使用。完整模型许可和 Intel OpenMP 许可也可以在下载仓库查看。[第三方许可和声明](licenses/)
