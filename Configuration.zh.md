# 配置

- config.toml 配置
  - 项目 `.coco/config.toml`
  - 全局 `~/.config/coco/config.toml`
- combos 脚本目录位置
  - 项目 `.coco/combos/`
  - 全局 `~/.config/coco/combos/`

## config.toml 配置

```toml
deny_tools = ["list"]

[mcp]

[[mcp.servers]]
name = "nvim-mcp"
command = "nvim-mcp"
args = ["--connect", "auto"]

[[mcp.servers]]
name = "context7"
url = "https://mcp.context7.com/mcp"

[ui]
theme = "catppuccin_macho"

[ui.markdown_render_engine]
type = "native"

#type = "external_command"
#executable = "zsh"
#args = ["-c", "CLICOLOR_FORCE=1 glow -w 0 --style=dark"]

#type = "external_command"
#executable = "bat"
#args = ["-lmarkdown", "-p", "--color=always"]

[[providers]]
name = "deepseek-chat"
#name = "deepseek-reasoner"
kind = "anthropic"
api_key = "$COCO_DEEPSEEK_KEY"
base_url = "https://api.deepseek.com/anthropic"
```

### 部分字段说明

- `ui.markdown_render_engine.type` 支持配置外部命令，来渲染 Markdown 展示。
- `providers[*].api_key` 字段支持环境变量获取配置，字符串以 `'$'` 开头即可。
- `providers[*].kind` 字段目前只支持 `"anthropic"`
