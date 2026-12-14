# AI 快速恢复

## 一句话指令
“恢复仓颉5这套配置：8105 子集词典 + z 漏码 derive 通配 + 固定字频排序 + 含 z 显示完整字根 Lua 注释 + 关闭 reverse_lookup 反查；同步到 Mac ~/Library/Rime 和 iOS Rime，并清理 build 后重新部署。”

## 检查清单
- `cangjie5.custom.yaml`
  - `translator/dictionary: cangjie5_8105`
  - 6 条 z `derive` 规则
  - `engine/translators` 只有 `punct_translator` / `table_translator`
  - `engine/filters/+` 含 `lua_filter@*cangjie5_comment`
- `lua/cangjie5_comment.lua`
  - 模块式 `M.init / M.func`
  - 仅含 `z` 时改写注释
- `cangjie5_8105.dict.yaml`
  - `name: cangjie5_8105`
  - `sort: by_weight`
- 部署
  - 清理旧 `cangjie5*` build 产物后重新部署
