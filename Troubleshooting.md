# 排错与踩坑

## 1. `speller/wildcard` 无效
- 现象：配置了 `wildcard` 后可部署但无候选
- 处理：改用 `speller/algebra` derive 规则实现 `z` 通配

## 2. Lua 注释不生效（只显示 TEST/不生效）
- 原因：Lua 写法与挂载方式不匹配
- 处理：使用 `lua_filter@*cangjie5_comment` + 模块式 `M.init / M.func`

## 3. 候选混入繁体/字序异常（Mac）
- 现象：如 `k` 出现 `開`
- 原因：`reverse_lookup_translator`（拼音反查）混入候选
- 处理：在 `cangjie5.custom.yaml` 中仅保留：
  - `punct_translator`
  - `table_translator`

## 4. 修完又坏（误回滚）
- 原因：回滚测试时误恢复旧备份，重新打开了反查
- 处理：关闭反查后重新部署，并更新备份

## 5. Hamster 自定义键盘高度不生效
- 现象：`rowHeight` 修改后无明显变化
- 结论：该版本对自定义键盘 `rowHeight` 支持不稳定
