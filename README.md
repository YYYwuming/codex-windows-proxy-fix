# Codex stuck on “Reconnecting 5/5” on Windows: WebSocket timeout with a system proxy

English · [简体中文](./README.zh-CN.md)

ChatGPT works in your browser, but the Codex desktop app cycles from `Reconnecting 1/5` to `Reconnecting 5/5` before it starts answering. If Windows already has a working system proxy and the **Responses WebSocket handshake times out**, try enabling `respect_system_proxy` in Codex.

## Quick fix

Paste `%USERPROFILE%\.codex` into the File Explorer address bar. Back up `config.toml` and open it in a text editor. If you set `CODEX_HOME`, use the configuration file in that directory.

```toml
[features]
respect_system_proxy = true
```

- If the file has no `[features]` section, append both lines. Include the section header even if the file ends with a `[windows]` section.
- If `[features]` already exists, add or update only `respect_system_proxy = true` inside that section. Avoid duplicate sections and keys.

Save the file, fully quit the desktop app running Codex, and reopen it. Keep the Windows system proxy enabled. In the test below, TUN mode stayed off and WinHTTP settings were unchanged.

> **Check the error first.** If the log says `server_overloaded` or `Selected model is at capacity`, check [OpenAI Status](https://status.openai.com/). The retry counter alone cannot identify a proxy problem.

## Verify the WebSocket connection

**Desktop app only.** Send a few messages in the same conversation after restarting the app. Wait more than five minutes, then send another message. Compare the time to the first response and note whether retries still reach 5/5.

**With the Codex CLI.** If your version supports `doctor --network-only`, run both commands in PowerShell on the same network and proxy server. Each override applies to one command, so you can also run this comparison before editing the file.

```powershell
codex -c 'features.respect_system_proxy=false' doctor --network-only
codex -c 'features.respect_system_proxy=true' doctor --network-only
```

Look for the **Responses WebSocket** used for model requests. HTTP 101 indicates a successful upgrade. A regular HTTPS request returning HTTP 200 or a successful background remote-control connection tells you little about that specific handshake.

| Diagnostic result | Next step |
| --- | --- |
| Timeout with the setting off, HTTP 101 with it on | Keep the setting enabled, restart the desktop app, and test a real conversation. |
| Both attempts time out | Check that the system proxy works and that the proxy or firewall allows WebSocket upgrades to `chatgpt.com` over TCP port 443. |
| Both return HTTP 101, but the stream still drops | Check the first error after the handshake for a connection reset, idle timeout, or server overload. |

## Observed results

On the Windows machine tested, the current user's LAN proxy (WinINET) was enabled, WinHTTP used a direct connection, and TUN mode was off.

| Test | Handshake result |
| --- | --- |
| Temporarily disabled `respect_system_proxy` | Timed out after 15 seconds |
| Temporarily enabled `respect_system_proxy` | Succeeded with HTTP 101 |
| Repeated the test three times with the saved configuration | Two successes, one failure |

Reconnects became noticeably less frequent in everyday use. One follow-up test still failed. This small sample from one machine cannot establish a long-term success rate.

## Why retries can return after a few minutes

Under the earlier behavior documented in [PR #58989](https://github.com/openai/codex/pull/58989), Codex kept using HTTP for the rest of the session after exhausting WebSocket retries. [PR #67023](https://github.com/openai/codex/pull/67023), included in [Codex 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0), changed how Codex recovers from temporary failures.

After falling back to HTTP for a recoverable failure, Codex waits five minutes by default. The server can request a longer delay. Codex then tries WebSocket again on the next foreground request.

For example, if fallback starts at 15:00, a follow-up at 15:02 can succeed over HTTP. If the first request after the cooldown arrives at 15:08, Codex retries WebSocket at 15:08. **The cooldown expiring at 15:05 does not trigger a connection by itself.**

This behavior can explain why several messages work before the next retry loop. The bundled Codex versions before and after the desktop update were not recorded, so the test cannot tie the issue to a particular update or model change.

## Undo the change

Restore the previous value of `respect_system_proxy`. If you added the key, remove that line. Leave other settings intact, save the file, and restart the app.

## References

- [OpenAI network recommendations and WebSocket requirements for ChatGPT and Codex](https://help.openai.com/en/articles/9247338)
- [Windows comparison of Responses WebSocket handshakes with a system proxy · openai/codex #58627](https://github.com/openai/codex/issues/58627)
