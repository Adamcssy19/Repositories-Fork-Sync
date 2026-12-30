# Repositories-Fork-Sync

一个即开即用的 GitHub Actions 模板：每天自动把 **你名下所有 Fork 仓库** 与各自的上游同步，并支持可选的邮件通知。

> 适用场景：你 fork 了一堆仓库用来跟更新（比如自动签到脚本、开源工具），不想每天手动点 “Sync fork”。

## 它能做什么

- 每天 **北京时间 11:00**（UTC 03:00）自动运行一次，也可在 Actions 页面手动触发
- 自动发现你账号下所有 fork 仓库（`fork == true`，含私有），逐个把上游更新合并进默认分支
- 详细结果写入 Actions 运行日志；有仓库失败时工作流标红
- 可选邮件通知：有仓库被更新或同步失败时发一封汇总邮件；全部已是最新时不打扰
- 自动跳过本仓库自身，不会把自己当普通 fork 同步
- 支持用仓库变量 `EXCLUDE_REPOS` 排除不想同步的 fork

## 快速开始

1. **Fork 本仓库** 到你自己的账号。
2. **启用工作流**：fork 后 Actions 默认不会运行。打开你 fork 后的仓库 → **Actions** → 点击 *I understand my workflows, go ahead and enable them*（或进入 **Sync all forks** → 点 **Enable workflow**）。
3. **创建访问令牌**（见下一节）。
4. **添加 Secret**：仓库 **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `SYNC_TOKEN`
   - Secret: 上一步创建的 Token
5. **手动运行一次**：**Actions → Sync all forks → Run workflow**。在运行日志里可看到每个 fork 的同步结果。

之后每天北京时间 11:00 会自动执行（GitHub 的定时任务可能有几分钟到几十分钟的延迟）。

## 必需配置：SYNC_TOKEN

`SYNC_TOKEN` 是一个有权限读取你的仓库列表、并向你的 fork 写入的 GitHub PAT（个人访问令牌）。选一种方式创建：

**方式 A：Classic token**

个人头像 → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**

- 同步私有 fork：勾选 `repo`
- 只同步公开 fork：勾选 `public_repo`
- 不需要勾选 `workflow`（本工作流不修改 workflow 文件）

**方式 B：Fine-grained token**

个人头像 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**

- Resource owner：你自己的账号
- Repository access：`All repositories`（或至少选中所有要同步的 fork）
- Permissions：`Contents` → **Read and write**；`Metadata` → **Read-only**（默认）

> Token 会过期：到期后同步会失败，重新生成后回到 Settings → Secrets 更新 `SYNC_TOKEN` 即可。
>
> 令牌只放在 **Secrets** 里，不要写进仓库文件、README 或 Issue。

## 可选配置

### 排除某些 fork：变量 `EXCLUDE_REPOS`

仓库 **Settings → Secrets and variables → Actions → Variables** 新建变量：

- Name: `EXCLUDE_REPOS`
- Value: 逗号分隔的仓库名，例如 `old-fork,test-repo`（大小写不敏感）

被列出的 fork 不会参与同步；不设置则同步所有 fork。

### 邮件通知（SMTP）

配置以下 **Secrets** 后，同步结果会发到你的邮箱：

| Secret | 是否必需 | 说明 |
| --- | --- | --- |
| `SMTP_SERVER` | 是 | SMTP 服务器地址，如 `smtp.qq.com` |
| `SMTP_EMAIL` | 是 | 发件邮箱；未设置 `SMTP_TO` 时也是默认收件人 |
| `SMTP_PASSWORD` | 是 | SMTP 授权码（**不是**邮箱登录密码） |
| `SMTP_SSL` | 否 | 默认 `true`，用 465 端口 SSL；`false` 则用 587 端口 STARTTLS |
| `SMTP_FROM_NAME` | 否 | 发件人显示名，默认「Fork 同步」；与其它项目的 `SMTP_NAME` 互不影响 |
| `SMTP_TO` | 否 | 收件人，多个用英文逗号分隔；默认发给 `SMTP_EMAIL` |

发送规则：

- 定时任务：**有仓库实际被更新，或有仓库同步失败** 时发送
- 所有 fork 都已是最新且没有失败：定时任务不发信
- 手动触发（Run workflow）：总是发一封汇总邮件，方便验证邮件配置
- 未配置 SMTP 时自动跳过邮件，只保留 Actions 日志

邮件标题示例：`Fork 同步：已更新 1 个仓库`、`Fork 同步：更新 0 个，失败 1 个`。正文列出每个仓库的更新/失败情况与运行链接。

以 QQ 邮箱为例：先到邮箱设置里开启 SMTP 服务并生成「授权码」，再填入 `SMTP_SERVER=smtp.qq.com`、`SMTP_PASSWORD=授权码`。

## 工作方式

工作流文件：`.github/workflows/sync-all-forks.yml`

每次运行：

1. 用 `gh api` 列出仓库所有者名下 `fork == true` 的仓库及其默认分支
2. 跳过本仓库自身与 `EXCLUDE_REPOS` 中的仓库
3. 对每个 fork 调用 GitHub 的 `POST /repos/{owner}/{repo}/merge-upstream`，把上游更新合并到默认分支
4. 记录每个仓库的返回：
   - `fast-forward` / `merge`：已更新
   - `none`：已是最新
   - 非 0 退出：失败（如分支分叉冲突）
5. 某个仓库失败不会中断其余仓库的同步；最后工作流以失败退出（Actions 标红），并触发失败邮件通知

## 注意事项与限制

- 只同步 **默认分支**，其他分支不会处理
- 如果某个 fork 有与上游冲突的本地提交，GitHub 会返回冲突（409），该仓库同步失败，需要在 GitHub 网页手动处理（例如 Sync fork → Discard commits，或自行 rebase）
- 仅处理 `fork == true` 的仓库，普通仓库不受影响
- 同步范围是**当前仓库所有者**（`github.repository_owner`，也就是你 fork 后的账号）名下的 fork
- 本模板在你 fork 后会成为你名下的一个 fork，工作流会自动跳过它自身，无需额外配置
- 公开仓库的 Actions 通常不消耗额度；私有仓库会消耗账号的 Actions 分钟数（按 GitHub 当前计费规则）
- 定时任务由 GitHub 调度，可能延迟；仓库 60 天无活动时 GitHub 可能暂停定时工作流，收到通知后到 Actions 页面重新启用即可

## 参考

- [GitHub REST API：Sync a fork branch with the upstream repository](https://docs.github.com/en/rest/branches/branches?apiVersion=2022-11-28#sync-a-fork-branch-with-the-upstream-repository)
- [GitHub Actions 文档](https://docs.github.com/actions)

## License

MIT — 见 [LICENSE](LICENSE)
