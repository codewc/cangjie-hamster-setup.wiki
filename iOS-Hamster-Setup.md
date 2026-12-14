# iOS (Hamster) 部署与恢复

## 目标文件（手机 `Rime/`）
必需（方案）：
- `files/rime/cangjie5.custom.yaml` -> `Rime/cangjie5.custom.yaml`
- `files/rime/cangjie5_8105.dict.yaml` -> `Rime/cangjie5_8105.dict.yaml`
- `files/rime/lua/cangjie5_comment.lua` -> `Rime/lua/cangjie5_comment.lua`

可选（键盘/配色）：
- `files/hamster/hamster_keyboards.yaml` -> `Rime/hamster_keyboards.yaml`
- `files/hamster/hamster_color_schemas.yaml` -> `Rime/hamster_color_schemas.yaml`
- `files/hamster/hamster.custom.yaml` -> `Rime/hamster.custom.yaml`

## 部署步骤
1. 打开仓输入法 Wi‑Fi 上传方案
2. 上传/覆盖上述文件
3. 删除 `Rime/build/` 中旧的 `cangjie5*` / `cangjie5_8105*` 构建产物（建议）
4. 在仓输入法内执行 **RIME 重新部署**
5. 若使用自定义键盘，确认键盘方案为 **“仓颉”**

## 验证
- `a z` 可触发 z 通配并显示完整字根注释
- 不含 z 时仍保留后续字根提示
- 键盘为字根主显、字母下方副显
