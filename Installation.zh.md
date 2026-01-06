# 安装

## 从源码安装

```bash
cargo install --path ./crates/coco-tui --locked
```

## Nix Flake 安装

```bash
# 安装
nix profile add github:linw1995/code-combo#code-combo

# 临时执行
## Agent
nix run github:linw1995/code-combo#code-combo
## Run combo
nix run github:linw1995/code-combo#code-combo -- combo run commit
```
