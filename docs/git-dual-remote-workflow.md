# 双远端 Git 工作流说明

本文档说明当前本地仓库同时使用 GitHub 与 GitLab 两个远端时的推荐工作流。

当前远端约定：

```bash
origin  git@github.com:ABromide/verl.git
gitlab  git@gitlab.chehejia.com:lizewei/verl.git
```

## 基本原则

- `origin` 作为主要同步源，用于拉取最新 `main` 代码。
- `gitlab` 作为内部镜像或二次开发提交目标。
- 本地开发分支建议只绑定一个 upstream，优先绑定到 `origin/<branch>`。
- 推送到 GitLab 时显式执行 `git push gitlab <branch>`，不要依赖默认 upstream。
- 不建议直接在 `main` 分支上开发；先从最新 `origin/main` 创建功能分支。

## 第一次推送到 GitLab

如果 GitLab 仓库是空仓库，可以先把当前 `main` 推过去：

```bash
git push -u gitlab main
```

如果后续 `main` 仍以 GitHub 为主同步源，可以把本地 `main` 的 upstream 保持为 `origin/main`：

```bash
git branch --set-upstream-to=origin/main main
```

## 开发前同步最新 main

每次开始开发前，先确认工作区没有未提交改动：

```bash
git status
```

切回 `main` 并从 GitHub 拉取最新代码：

```bash
git checkout main
git fetch origin
git pull --ff-only origin main
```

这里使用 `--ff-only`，可以避免无意中生成 merge commit。如果本地 `main` 已经有额外提交导致不能快进，需要先判断这些提交是否应该保留、rebase 或移到其他分支。

## 创建开发分支

从最新 `main` 创建分支：

```bash
git checkout -b <branch-name>
```

建议分支名在 GitHub 和 GitLab 保持一致，例如：

```bash
git checkout -b lizewei/vexact-dev
```

## 提交本地改动

开发完成后检查改动：

```bash
git status
git diff
```

提交：

```bash
git add <files>
git commit -m "<commit message>"
```

提交前要确认没有把临时脚本、日志、缓存文件或无关测试文件放进 commit。

## 推送到 GitHub 的功能分支

首次推送到 GitHub：

```bash
git push -u origin <branch-name>
```

之后同一分支继续推送到 GitHub：

```bash
git push origin <branch-name>
```

## 推送到 GitLab 的对应分支

把同一个本地分支推到 GitLab 的同名分支：

```bash
git push gitlab <branch-name>
```

如果 GitLab 分支名需要不同，可以显式指定：

```bash
git push gitlab <local-branch-name>:<gitlab-branch-name>
```

例如：

```bash
git push gitlab lizewei/vexact-dev:lizewei/vexact-dev
```

## 日常完整流程

```bash
git status
git checkout main
git fetch origin
git pull --ff-only origin main
git checkout -b <branch-name>

# 修改代码

git status
git diff
git add <files>
git commit -m "<commit message>"

git push -u origin <branch-name>
git push gitlab <branch-name>
```

## 后续继续开发同一个分支

如果远端 `origin/main` 更新了，可以把当前分支 rebase 到最新 `main`：

```bash
git checkout main
git fetch origin
git pull --ff-only origin main
git checkout <branch-name>
git rebase main
```

rebase 后如果该分支已经推送过远端，需要使用带保护的强推：

```bash
git push --force-with-lease origin <branch-name>
git push --force-with-lease gitlab <branch-name>
```

`--force-with-lease` 会在远端分支已经被别人更新时拒绝覆盖，比普通 `--force` 更安全。

## 检查远端与分支状态

查看远端：

```bash
git remote -v
```

查看本地分支及 upstream：

```bash
git branch -vv
```

查看本地分支与远端分支差异：

```bash
git log --oneline --decorate --graph --all -20
```

## 常见注意事项

- 从 `origin/main` 拉最新代码，不从 `gitlab/main` 拉，除非明确要同步 GitLab 独有提交。
- 同一开发分支可以同时推到 `origin` 和 `gitlab`，但默认 upstream 建议只绑定 `origin`。
- 如果 GitLab 上有人独立提交了同名分支，推送前先 `git fetch gitlab` 并检查差异，避免覆盖。
- 如果 GitHub 与 GitLab 的同名分支已经分叉，不要直接强推，先确认哪一边是权威版本。
