# Windows 版 Codex 卡在“正在重新连接 5/5”：排查 WebSocket 握手超时

[English](./README.md) · 简体中文

网页版 ChatGPT 正常，Codex 桌面端却反复显示“正在重新连接 1/5”到“正在重新连接 5/5”（`Reconnecting 5/5`），等一段时间才开始回答。如果 Windows 已启用系统代理，日志又显示 **Responses WebSocket 握手超时**，建议先在 Codex 中开启 `respect_system_proxy`。

## 快速修复

在 Windows 文件资源管理器地址栏输入 `%USERPROFILE%\.codex`，备份并打开 `config.toml`。如果自定义过 `CODEX_HOME`，请使用该目录下的配置文件。

```toml
[features]
respect_system_proxy = true
```

- 搜不到 `[features]` 时，把上面两行追加到文件末尾。即使最后一个分组是 `[windows]`，也要保留新分组的标题。
- 已有 `[features]` 时，只在该分组下添加或修改 `respect_system_proxy = true`，避免重复定义。

保存后，完全退出运行 Codex 的桌面应用，再重新打开。保留现有的 Windows 系统代理设置。此次测试无需开启 TUN（虚拟网卡），也没有修改 WinHTTP。

> **先确认错误类型。** 如果日志中出现 `server_overloaded` 或 `Selected model is at capacity`，请先查看 [OpenAI 服务状态](https://status.openai.com/)。仅凭界面上的 5/5 无法判断是否为代理问题。

## 如何验证 WebSocket 是否恢复

**仅使用桌面端**　重启后，在同一会话中连续发送几条消息，再间隔 5 分钟以上发送一条。比较修改前后的首次响应时间，以及是否仍会连续重试到 5/5。

**已安装 Codex CLI**　如果当前版本支持 `doctor --network-only`，可在 PowerShell 中运行以下命令。保持网络和代理节点不变。每条命令只临时覆盖一次配置，也可在修改文件前运行。

```powershell
codex -c 'features.respect_system_proxy=false' doctor --network-only
codex -c 'features.respect_system_proxy=true' doctor --network-only
```

重点查看模型请求使用的 **Responses WebSocket**。HTTP 101 表示握手成功。普通网页返回 HTTP 200 或后台远程控制连接成功，都无法单独证明模型请求的 WebSocket 已连通。

| 诊断结果 | 建议 |
| --- | --- |
| 关闭时超时，开启后返回 101 | 保留该设置，重启桌面端后用实际对话复测。 |
| 两次都超时 | 确认系统代理可用，并检查代理或防火墙是否允许通过 TCP 443 对 `chatgpt.com` 进行 WebSocket 协议升级。 |
| 两次均返回 101，随后仍断开 | 查看握手成功之后的首条错误。重点区分连接中断、空闲超时和服务端过载。 |

## 实测结果

测试环境为 Windows 桌面端。当前用户的 LAN 代理（WinINET）已开启，WinHTTP 使用直连，TUN 已关闭。

| 测试条件 | 握手结果 |
| --- | --- |
| 临时关闭 `respect_system_proxy` | 等待 15 秒后超时 |
| 临时开启 `respect_system_proxy` | 成功，返回 HTTP 101 |
| 保存配置后复测 3 次 | 2 次成功，1 次失败 |

实际对话中的重连频率明显降低，但复测仍有一次失败。这是单台设备的排障记录，不能据此估算长期成功率。

## 为什么隔几分钟又会重连

Codex 的 HTTP 回退策略有过调整。根据 [PR #58989](https://github.com/openai/codex/pull/58989)，早期策略在 WebSocket 重试耗尽后，让同一会话继续使用 HTTP。[PR #67023](https://github.com/openai/codex/pull/67023) 引入了新的恢复机制，收录于 [Codex 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0)。

对于可恢复的连接故障，Codex 回退到 HTTP 后默认等待 5 分钟，随后在下一次前台请求时重新尝试 WebSocket。服务端指定的等待时间可能更长。

例如，15:00 发生回退，15:02 的追问可以通过 HTTP 完成。若冷却期结束后的第一条消息在 15:08 发出，Codex 会在 15:08 再试 WebSocket。**冷却期结束本身不会触发定时重连。**

这可以解释为何连续追问正常，稍后却再次卡在 5/5。由于未核实测试设备更新前后的内置版本，无法将这次故障归因于某次桌面端更新或模型切换。

## 撤销修改

将 `respect_system_proxy` 恢复为原值。如果该项是本次新增的，删除这一行即可。保留其他设置，保存后重启桌面应用。

## 参考资料

- [OpenAI 官方网络指南：ChatGPT 和 Codex 的 WebSocket 要求](https://help.openai.com/en/articles/9247338)
- [Windows 下仅启用系统代理时的 WebSocket 超时对照测试 · openai/codex #58627](https://github.com/openai/codex/issues/58627)
