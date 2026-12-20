# serv00-ssh

基于 GitHub Actions 的 Serv00 定时 SSH 登录保活脚本。

## 功能特性

- **定时 SSH 登录**：默认每周一 `20:00 UTC` 自动通过 SSH 密钥登录 Serv00 账号并执行 `ls`。
- **防 60 天停用**：每月第一个周一自动更新 `.keepalive` 文件并提交，避免 GitHub Actions 因连续 60 天无提交而自动禁用定时任务。
- **容错执行**：单个账号登录失败时不会中断后续账号的执行。
- **手动触发**：支持随时通过 `workflow_dispatch` 手动运行测试。

## 使用说明

### 1. Fork 仓库

点击右上角 **Fork** 将本仓库复制到自己的账号下。

### 2. 开启 Actions 写入权限

进入仓库 **Settings → Actions → General → Workflow permissions**：

- 选择 **Read and write permissions**
- 点击 **Save** 保存

> [!NOTE]
> `keepalive` 任务需要写入权限来自动更新 `.keepalive` 文件。

### 3. 配置 Secrets

进入仓库 **Settings → Secrets and variables → Actions → Repository secrets**，添加以下变量：

| Secret 名称 | 说明 |
| --- | --- |
| `S13` | Serv00 服务器地址（例如 `s13.serv00.com`） |
| `USER1` | 第一个账号用户名 |
| `USER2` | 第二个账号用户名 |
| `SSH_PRIVATE_KEY` | SSH 私钥完整内容（包含 `BEGIN` 和 `END` 行） |

> [!TIP]
> 请确保对应的 **SSH 公钥** 已写入每个账号的 `~/.ssh/authorized_keys`，且权限设置正确（`.ssh` 为 `700`，`authorized_keys` 为 `600`）。

### 4. 手动测试运行

1. 进入仓库顶部的 **Actions** 标签页。
2. 在左侧选择 **SSH-CI**，点击 **Run workflow** 手动触发。
3. 运行完成后点开 **ssh-login** 查看日志，确认两个账号均输出 `Successfully executed commands to all hosts.` 且没有报错。
4. 确认仓库根目录已自动更新 `.keepalive` 文件。

## 常见问题

- **为什么顶部显示绿色 `Success`，但下方 `Annotations` 有红色报错？**
  因为工作流中启用了 `continue-on-error: true`。排查时务必点开 **ssh-login** 日志查看每个账号的实际输出。
- **出现 `attempted methods [none], no supported methods remain` 怎么办？**
  通常是因为 Secret 名称拼写不匹配或 `SSH_PRIVATE_KEY` 未正确配置导致传值为空，请核对 **Repository secrets** 中的变量名是否与 `.github/workflows/ssh.yml` 完全一致。
- **如何修改执行频率？**
  编辑 `.github/workflows/ssh.yml` 中的 `cron` 表达式即可（时间为 UTC）。

## 注意事项

- 建议定期登录 Serv00 网页控制台（DevilWEB）查看账号状态，若日志中出现 `ACCOUNT WILL BE DELETED SOON!` 提示，请及时处理并备份数据。
- 定时任务仅用于账号保活，请遵守 GitHub 与 Serv00 的服务条款。
