# 示例 Combos 说明

- commit.sh 提前执行 pre commit hooks ，总结当前暂存的代码变更，生成 git commit message 并提交。
- new-post.sh 根据博客的前言，总结并创建博客的新文件，及基本模板。
- reset-dev.sh 根据开发任务，总结出新的 branch name 和 tmux session 名，并应用。且把分支重置至最新的主分支

## commit.sh

```bash
#!/usr/bin/env bash

set -Ee

coco metadata name=commit description="代码提交" thinking=on thinking_budget=2048 || exit 0

if [ -f .pre-commit-config.yaml ]; then
	on_err() {
		coco tell <<EOF
如果是格式化类型 checks 失败的话，大概率已经被 checks 自动修复了
则只需要重新添加修复后的文件即可，再重新检查即可
EOF
	}
	trap on_err ERR
	if command -v prek &>/dev/null; then
		coco record prek run
	elif command -v pre-commit &>/dev/null; then
		coco record pre-commit run
	fi
	trap - ERR
fi

coco record git log -n 5

resp=$(
	coco ask --schemas 'lang:language' <<'EOF'
# 总结 `git log` 输出中主要使用的语言

示例。每行的结尾词汇为输出

- 如果中文单词占多数                    中文
- If English words are the majority     English

EOF
)
lang=$(jq -r '.lang' <<<"$resp")

coco record git status

coco record git diff --staged --stat

coco record git diff --staged

resp=$(
	coco ask --schemas 'message:git commit message' <<EOF
# 总结缓存的变更，并使用 git 提交合适的消息

- 主要使用语言: $lang
- 消息格式需要参考之前的提交
- 消息不能包含 '#' + 数字 和 '@' + 用户名 ，除非有要求
- 总结的 git commit 消息内容需简明扼要，及专业
EOF
)

message=$(jq -r '.message' <<<"$resp")
escaped=$(printf '%q' "$message")
coco record "git commit -n -F - <<< $escaped"
```

## new-post.sh

```bash
#!/usr/bin/env bash

set -Ee

coco metadata name=new-post description="新博客" thinking=on thinking_budget=2048 || exit 0

fail() {
	coco tell "$1"
	exit 1
}

require_non_empty() {
	local value="$1"
	local name="$2"
	if [ -z "${value//[[:space]]/}" ] || [ "$value" = "null" ]; then
		fail "ERROR: Combo 执行缺少必要参数 ${name}"
	fi
}

blog_desc="$*"
require_non_empty "$blog_desc" "博客的前言"

resp=$(
	coco ask --schemas 'name:filename' --schemas 'title:title' --schemas 'tags: tag names in json array' <<EOF
# 根据博客的前言，新增博客文件

博客的前言： ${blog_desc}

示例：

- 总结了一下 Rust 在 Neovim 中的开发配置

  name: neovim-rust-setup-guide
  title: Neovim 使用 Rust 语言开发配置指南
  tags: ["rust", "neovim"]

EOF
)

name=$(jq -r '.name' <<<"$resp")

# 检查目录是否存在，不存在则新建
# 检查目录是否存在，存在则报错退出
if [ -d "./content/${name}" ]; then
	fail "ERROR: 目录 ./content/${name} 已存在"
fi
mkdir -p "./content/${name}"

today=$(date '+%Y-%m-%d')
title=$(jq -r '.title' <<<"$resp")
tags=$(jq -r '.tags' <<<"$resp")

content=$(
	cat <<EOF
+++
title = "${title}"
date = "${today}"
updated = "${today}"

[taxonomies]
tags = ${tags}
+++
EOF
)
escaped=$(printf '%q' "$content")

coco record "cat >./content/${name}/index.md <<<$escaped"
```

## reset-dev.sh

```bash
#!/usr/bin/env bash

set -e

coco metadata name=reset-dev description="根据新任务重置开发环境" || exit 0

fail() {
	coco tell "$1"
	exit 1
}

is_blank() {
	[ -z "${1//[[:space:]]/}" ]
}

require_non_empty() {
	local value="$1"
	local name="$2"
	if is_blank "$value" || [ "$value" = "null" ]; then
		fail "ERROR: Combo 执行缺少必要参数 ${name}"
	fi
}

task_desc="$*"
require_non_empty "$task_desc" "任务描述"

in_tmux=false
if [ -n "${TMUX:-}" ]; then
	in_tmux=true
fi

# Check if git tracked files are dirty
if ! git diff --quiet || ! git diff --cached --quiet; then
	# Shows your changes
	git diff -U0
	fail "ERROR: Git dirty 无法重建。请手动处理。"
fi

if ! git rev-parse --abbrev-ref --symbolic-full-name @{u} >/dev/null 2>&1; then
	fail "ERROR: 远端分支未配置，无法检查提交是否上传，无法重建。请手动处理。"
fi

unpushed_count=$(git rev-list --count @{u}..HEAD)
if [ "$unpushed_count" -ne 0 ]; then
	git log --oneline @{u}..HEAD
	fail "ERROR: 有提交未上传至远端，无法重建。请手动处理。"
fi

ask_args=(
	--schemas 'branch:git branch new name'
	--schemas 'message:the reason of new name'
)
prompt=$(
	cat <<EOF
# 根据新任务重置开发环境

任务描述: ${task_desc}

## Git branch 命名规范

格式:
<type>/<scope>-<short-desc>

条件:
- 只能是小写字母
- 使用 '-' 连接符
- 简明扼要
- 不包含空格，下横线，及非 ASCII 字符

常见类型 type:
feature    new features
fix        bug fixes
hotfix     urgent production fixes
refactor   refactoring (no behavior change)
perf       performance improvements
docs       documentation
test       tests
chore      tooling / CI / dependencies

示例:
feature/ssh-agent-forward
fix/tmux-env-sync
refactor/vector-file-source
chore/nixpkgs-update
EOF
)

if [ "$in_tmux" = "true" ]; then
	ask_args+=(--schemas 'tmux-session:tmux session new name')
	prompt+=$'\n\n'
	prompt+=$(
		cat <<EOF
## Tmux session 命名规范

直接使用 Git branch 命名即可。
EOF
	)
fi

resp=$(
	coco ask "${ask_args[@]}" <<<"$prompt"
)

if [ "$in_tmux" = "true" ]; then
	session_name=$(jq -r '."tmux-session"' <<<"$resp")
	require_non_empty "$session_name" "tmux-session"
	coco record tmux rename-session "$session_name"
fi

branch=$(jq -r '.branch' <<<"$resp")
require_non_empty "$branch" "branch"
coco record git branch --unset-upstream
coco record git branch -m "$branch"

default_remote="origin"
if ! git remote get-url "$default_remote" >/dev/null 2>&1; then
	fail "ERROR: 远端 '${default_remote}' 未配置。"
fi

coco record git fetch "$default_remote"

default_branch_ref=$(git symbolic-ref -q --short "refs/remotes/${default_remote}/HEAD" || true)
coco record git reset --hard "$default_branch_ref"
```

分两种场景

- 普通的 `tell`，相当于一次 prompt 最终会发给大模型。
- 等待回复的 `ask --schemas`，相当于一次临时 tool call
