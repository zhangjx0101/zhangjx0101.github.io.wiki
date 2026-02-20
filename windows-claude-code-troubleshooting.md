# Windows 安装 Claude Code 常见问题

> 记录在 Windows 上安装和配置 Claude Code 时遇到的问题及解决办法。

---

## Q1：完整安装步骤

Windows 上从零安装 Claude Code 的正确顺序：

1. **安装 Claude 桌面应用** — 需要在 TUN 模式（全局代理）下从 [claude.ai](https://claude.ai) 下载
2. **安装 Node.js** — 从 [nodejs.org](https://nodejs.org/) 下载 LTS 版本，双击安装
3. **安装 Git** — 从 [git-scm.com](https://git-scm.com/download/win) 下载安装
4. **修改 PowerShell 执行策略** — 打开 PowerShell 执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

5. **安装 Claude Code**：

```powershell
npm install -g @anthropic-ai/claude-code
```

6. **配置代理** — 见下方 Q2

---

## Q2：代理配置 — settings.json 在 Windows 上不生效

**问题描述**：按照 macOS 的方式在 `~/.claude/settings.json` 中配置了 `HTTP_PROXY` / `HTTPS_PROXY`，但 Claude Code 登录仍然报 403。

**原因分析**：

`settings.json` 的 `env` 配置在 Windows 上不被正确读取，代理设置没有生效。

**解决方案**：

设置 **Windows 用户级环境变量**，永久生效：

```powershell
[System.Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1", "User")
```

> **端口号说明**：`10808` 是 v2rayN 的默认 HTTP 代理端口。请根据你的代理软件调整：
>
> | 代理软件 | 常见 HTTP 端口 |
> |---------|--------------|
> | v2rayN  | 10808 |
> | Clash for Windows | 7890 |

设置完后 **关闭 PowerShell，重新打开**，然后运行：

```powershell
claude /login
```

选择 Claude App 方式登录，浏览器弹出授权页面，授权即可成功。

**为什么不用 settings.json？**

| 方式 | macOS | Windows |
|------|-------|---------|
| `~/.claude/settings.json` | ✅ 正常生效 | ❌ 不被读取 |
| 系统环境变量 | ✅ 可用 | ✅ **推荐** |

Windows 用户应直接使用系统环境变量配置代理，跳过 `settings.json`。
