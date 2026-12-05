# 大冰的小屋 · 直播监控平台

[大冰的小屋 · 直播监控平台（GitHub Pages）](https://minhnghia10444-cell.github.io/xiaowu-live-monitor/) · [大冰的小屋 · 直播监控平台（WorkBuddy）](https://www.workbuddy.link/p/sUwCrDdwGOu8raO2rnfQb6)

macOS 本地录制台，支持单独或同时打开抖音、快手直播标签页，录制画面和声音，对可见直播数据和弹幕做本机 OCR。新增录制历史，按平台筛选本机最近 60 场，显示录制状态、开录时间和时长，可直接打开单场目录。

## 运行

- 需要 macOS 13 或以上版本及 Chrome。
- 分包内可打开「直播录制工具.app」。需要从源码编译时，在安装 Xcode Command Line Tools 的 Mac 上运行 `zsh 源码/打包.sh`。
- 在 Chrome 选中直播标签页并勾选分享标签页音频，回到监控台点开始录制。录像、CSV、弹幕 JSONL 和元数据保存到「影片/直播录制」。
- 当前状态反映本机的采集连接和录制进度。直播页上的指标由可见画面 OCR 识别，无法识别会留空。
