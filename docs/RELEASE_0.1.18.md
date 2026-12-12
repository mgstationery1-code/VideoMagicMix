# VideoMagicMix v0.1.18 · 批次选材优化

Windows 10/11 x64，两个包任选一个。内含本地语音识别模型、FFmpeg、FFprobe、思源字幕字体和运行环境，无需安装 Codex、Python 或 Node.js。

- [完整安装包](https://github.com/mgstationery1-code/VideoMagicMix/releases/download/v0.1.18/VideoMagicMix-Setup-0.1.18-x64.exe)：双击按向导安装，适合长期使用。
- [免安装 ZIP](https://github.com/mgstationery1-code/VideoMagicMix/releases/download/v0.1.18/VideoMagicMix-Windows-0.1.18-x64.zip)：完整解压到新的短路径，打开 VideoMagicMix.exe。保留整个文件夹。
- SHA256SUMS.txt 用于核对下载；latest.yml 和 blockmap 供自动更新使用。Source code 不是运行包。

本次基于 12 月 6 日的 BalancedSearch 桌面版。更换生成数量后，重新预检会针对新数量比较多套整批方案，并按批次大小安排局部优化。显示实际安排的最高、平均复用率和超标对数。默认每条只和前 3 条比较 Body，Hook 不计入。相同最高值仍可能出现；搜索有上限，未找到达标方案不代表不存在。

同时包含手动选择 Body 目录后的扫描修复、配音人工复核、可选 Hook、多源素材和字幕位置预设。准备自己的 Excel、配音和视频素材，建议先试生成 1–3 条。

[新手教程](https://github.com/mgstationery1-code/VideoMagicMix/blob/main/docs/USER_GUIDE.md)
