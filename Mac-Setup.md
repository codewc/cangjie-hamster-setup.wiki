# Mac (Squirrel) 部署与恢复

## 目标文件
复制到 `~/Library/Rime/`：
- `files/rime/cangjie5.custom.yaml`
- `files/rime/cangjie5_8105.dict.yaml`
- `files/rime/lua/cangjie5_comment.lua` -> `~/Library/Rime/lua/cangjie5_comment.lua`

## 命令
```bash
cp files/rime/cangjie5.custom.yaml ~/Library/Rime/
cp files/rime/cangjie5_8105.dict.yaml ~/Library/Rime/
mkdir -p ~/Library/Rime/lua
cp files/rime/lua/cangjie5_comment.lua ~/Library/Rime/lua/

cd ~/Library/Rime/build
rm -f cangjie5.prism.bin cangjie5.reverse.bin cangjie5.schema.yaml cangjie5.table.bin \
      cangjie5_8105.prism.bin cangjie5_8105.reverse.bin cangjie5_8105.table.bin cangjie5_8105.schema.yaml

"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
```

## 验证
- 输入 `a z`：候选注释显示完整字根（含 z 时）
- 输入 `k`：首选应为 `大`，不应出现 `開` 等反查混入
