# ry-qd-sync

私有同步仓库：每天用 GitHub Actions 自动把 **所有 fork 仓库** 与各自上游同步。

## 工作方式

`.github/workflows/sync-all-forks.yml` 每天 UTC 03:00（北京时间 11:00）运行，也可在 Actions 页手动触发（Run workflow）。

每次运行会：

1. 通过 GitHub API 列出 `Adamcssy19` 名下所有仓库（含私有）中的 fork
2. 对每个 fork 调用 `POST /repos/{owner}/{repo}/merge-upstream`，将其默认分支合并到上游同名分支
3. 逐个输出结果；任一失败时工作流标记失败，但会先处理完其余仓库

每次运行自动发现 fork，当前包括：`ablesciSign`、`RY-QD`、`wxread`；以后新 fork 的仓库也会自动纳入。

## 依赖

- 仓库 Secret：`SYNC_TOKEN`，一个对目标 fork 仓库有写权限的 GitHub PAT（classic `repo` + `workflow` scope）
- 更新或轮换 PAT 后，到 Settings → Secrets and variables → Actions 更新 `SYNC_TOKEN`

## 注意

- 如果某个 fork 有与上游冲突的本地提交，该仓库同步会失败（conflict），日志会指出是哪一个，需手动解决冲突
- 本仓库只做同步，不存放项目代码
