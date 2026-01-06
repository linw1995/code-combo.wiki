# 示例 Combos 说明

- commit.sh 提前执行 pre commit hooks ，总结当前暂存的代码变更，生成 git commit message 并提交。
- reset-dev.sh 根据开发任务，总结出新的 branch name 和 tmux session 名，并应用。且把分支重置至最新的主分支

## commit.sh

```bash
#!/usr/bin/env bash

set -e

coco metadata name=commit description="Git Commit with Proper Message" || exit 0

if [ -f .pre-commit-config.yaml ]; then
	if command -v prek &>/dev/null; then
		coco record prek run
	elif command -v pre-commit &>/dev/null; then
		coco record pre-commit run
	fi
fi

coco record git status

coco record git log -n 5

coco record git diff --staged --stat

coco record git diff --staged

resp=$(
	coco ask --reply --schemas 'message:git commit message' <<-EOF
		# Apply Git Commit with Proper Message

		Check the output of the commands provided before and
		create a well-structured commit message adhering to the established format.
		Summarize the staged changes concisely and clearly, ensuring the message is formatted professionally.
		Commit these changes as a single commit. Keep the commit message clean and tidy.
	EOF
)

message=$(jq -r '.message' <<<"$resp")
escaped=$(printf '%q' "$message")
coco record "git commit -F - <<< $escaped"
```

## reset-dev.sh

```bash
#!/usr/bin/env bash

set -e

coco metadata name=reset-dev description="Reset the development environment for specific task" || exit 0

fail() {
	coco ask "$1"
	exit 1
}

is_blank() {
	[ -z "${1//[[:space:]]/}" ]
}

require_non_empty() {
	local value="$1"
	local name="$2"
	if is_blank "$value" || [ "$value" = "null" ]; then
		fail "Error: Missing required field: ${name}."
	fi
}

task_desc="$*"
require_non_empty "$task_desc" "task description"

in_tmux=false
if [ -n "${TMUX:-}" ]; then
	in_tmux=true
fi

# Check if git tracked files are dirty
if ! git diff --quiet || ! git diff --cached --quiet; then
	# Shows your changes
	git diff -U0
	fail "Error: Git tracked files are dirty. It is not safe to rebuild the environment."
fi

if ! git rev-parse --abbrev-ref --symbolic-full-name @{u} >/dev/null 2>&1; then
	fail "Error: Current branch has commits not pushed to upstream. Upstream is not set for current branch."
fi

unpushed_count=$(git rev-list --count @{u}..HEAD)
if [ "$unpushed_count" -ne 0 ]; then
	git log --oneline @{u}..HEAD
	fail "Error: Current branch has commits not pushed to upstream."
fi

ask_args=(
	--reply
	--schemas 'branch:git branch new name'
	--schemas 'message:the reason of new name'
)
prompt=$(
	cat <<-EOF
		# Reset the environment for next specific task

		Task description: ${task_desc}

		## Git branch naming convention

		Format:
		<type>/<scope>-<short-desc>

		Rules:
		- lowercase only
		- use '-' as word separator
		- keep it short and readable (≤50 chars)
		- no spaces, underscores, or non-ASCII chars

		Common types:
		feature/   new features
		fix/       bug fixes
		hotfix/    urgent production fixes
		refactor/  refactoring (no behavior change)
		perf/      performance improvements
		docs/      documentation
		test/      tests
		chore/     tooling / CI / dependencies

		Examples:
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
		cat <<-'EOF'
			## Tmux session name convention

			Replace '/' with '-' in the Git branch name.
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
coco record "git branch --unset-upstream"
coco record "git branch -m $branch"

default_remote="origin"
if ! git remote get-url "$default_remote" >/dev/null 2>&1; then
	fail "Error: Remote '${default_remote}' is not configured."
fi

git fetch "$default_remote"

default_branch_ref=$(git symbolic-ref -q --short "refs/remotes/${default_remote}/HEAD" || true)
coco record git reset --hard "$default_branch_ref"
```

## 命令说明

### coco metadata

```bash
coco metadata name=commit description="Git Commit with Proper Message" || exit 0
```

提供元信息，当不予执行时，退出码非零以中断执行。

### coco record

```bash
coco record git status

coco record "git branch -m $branch"
```

记录命令执行情况，收集输出等信息，最终会发给大模型。

### coco ask

```bash
fail() {
        coco ask "$1"
        exit 1
}

resp=$(
        coco ask --reply --schemas 'message:git commit message' <<-EOF
                # Apply Git Commit with Proper Message

                Check the output of the commands provided before and
                create a well-structured commit message adhering to the established format.
                Summarize the staged changes concisely and clearly, ensuring the message is formatted professionally.
                Commit these changes as a single commit. Keep the commit message clean and tidy.
        EOF
)

message=$(jq -r '.message' <<<"$resp")
escaped=$(printf '%q' "$message")
coco record "git commit -F - <<< $escaped"
```

分两种场景

- 普通的 `ask`，相当于一次 prompt 最终会发给大模型。
- 等待回复的 `ask --reply --schemas`，相当于一次临时 tool call
