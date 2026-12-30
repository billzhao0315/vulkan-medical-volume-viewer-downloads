# Vulkan Medical Volume Viewer · Downloads

[下载 v0.9 Windows x64](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases/tag/v0.9) · [All releases](https://github.com/billzhao0315/vulkan-medical-volume-viewer-downloads/releases)

Vulkan CT 查看与肺部复核工具，随包提供两份合成病例。用于软件演示和研究体验，请勿用于临床诊断。

## v1.0 Windows x64 离线候选版演示

约 4 分钟，中文字幕。使用候选版构建 d59ea6e 和包内合成病例。

https://github.com/user-attachments/assets/58fc07c3-4acf-4402-9d69-189660d8909d

[打开视频](https://github.com/user-attachments/assets/58fc07c3-4acf-4402-9d69-189660d8909d)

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
