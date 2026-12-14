# Cangjie5 (Hamster / Squirrel) 配置 Wiki

本 Wiki 记录仓颉5在 **iOS 仓输入法 (Hamster)** 与 **macOS 鼠须管 (Squirrel)** 的配置方案，便于复用与恢复。

## 当前方案概览
- 词典：`cangjie5_8105`（通用规范汉字 8105 子集，按字频固定排序）
- 通配：`z` 漏码（`speller/algebra` derive，单漏码位）
- 注释：输入含 `z` 时显示 `后续字根提示〔完整字根〕`
- 反查：已关闭 `reverse_lookup_translator`（避免拼音反查混入）
- iOS 键盘：自定义“仓颉”布局（字根主显、字母下方副显）

## 页面
- [[Mac-部署与恢复|Mac-Setup]]
- [[iOS-Hamster-部署与恢复|iOS-Hamster-Setup]]
- [[排错与踩坑|Troubleshooting]]
- [[AI-快速恢复|AI-Recovery]]

## 仓库
- 配置快照与完整说明见仓库 README：<https://github.com/codewc/cangjie-hamster-setup>
