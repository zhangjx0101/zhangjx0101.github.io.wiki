# Windows 安装 Claude Code 常见问题

> 记录在 Windows 上安装和配置 Claude Code 时遇到的问题及解决办法。

---

## Q1：npm 命令找不到

**问题描述**：在 PowerShell 中执行 `npm install -g @anthropic-ai/claude-code` 时报错：

```
npm : 无法将"npm"项识别为 cmdlet、函数、脚本文件或可运行程序的名称。
```

**原因分析**：

`npm` 是 Node.js 的包管理器，需要先安装 Node.js 才能使用。

**解决方案**：

1. 打开 [nodejs.org](https://nodejs.org/)，下载 **LTS（长期支持）版本**
2. 双击安装包，一路默认即可
3. **关闭并重新打开 PowerShell**（重要！安装后需要刷新环境变量）
4. 验证安装：

```powershell
node --version
# 应输出：v20.x.x 或更高

npm --version
# 应输出：10.x.x 或更高
```

5. 然后重新执行安装命令：

```powershell
npm install -g @anthropic-ai/claude-code
```

---

## Q2：Claude Code 登录报 403（代理问题）

**问题描述**：执行 `claude /login` 时报错：

```
Failed to fetch user roles: Request failed with status code 403
```

**原因分析**：

和 macOS 一样，Claude Code 是 Node.js 程序，**不走系统代理**。即使浏览器能正常翻墙，终端里的 Claude Code 请求直接发到 Anthropic 服务器会被拦截。

**解决方案**：

**第一步：创建配置目录**

```powershell
mkdir C:\Users\Admin\.claude
```

> 如果提示目录已存在，可以忽略。

**第二步：创建代理配置文件**

用记事本创建 `C:\Users\Admin\.claude\settings.json`，内容如下：

```json
{
  "env": {
    "HTTP_PROXY": "http://127.0.0.1:10808",
    "HTTPS_PROXY": "http://127.0.0.1:10808"
  }
}
```

> **端口号说明**：`10808` 是 v2rayN 的默认 HTTP 代理端口。请根据你的代理软件查看实际端口：
>
> | 代理软件 | 常见 HTTP 端口 |
> |---------|--------------|
> | v2rayN  | 10808 |
> | Clash for Windows | 7890 |
> | Shadowsocks | 1080 |

也可以在 PowerShell 中一步完成：

```powershell
@'
{
  "env": {
    "HTTP_PROXY": "http://127.0.0.1:10808",
    "HTTPS_PROXY": "http://127.0.0.1:10808"
  }
}
'@ | Out-File -Encoding utf8 "$env:USERPROFILE\.claude\settings.json"
```

**第三步：重新登录**

```powershell
claude /login
```

选择 Claude App 方式登录，浏览器弹出授权页面，授权即可成功。

---

## Q3：不知道怎么打开 PowerShell

**问题描述**：需要在终端执行命令，但不知道如何打开 PowerShell。

**解决方案**：

三种方式（任选其一）：

1. **快捷键**：按 `Win + R`，输入 `powershell`，回车
2. **右键开始菜单**：右键桌面左下角的 **开始按钮**，选择 **Windows PowerShell**
3. **搜索**：按 `Win` 键，直接输入 `PowerShell`，点击打开

> **推荐安装 Windows Terminal**：体验更好，支持多标签。安装方法：
>
> ```powershell
> winget install --id Microsoft.WindowsTerminal
> ```
>
> Windows 11 用户系统自带，无需安装。

---

## Q4：npm install 报权限错误

**问题描述**：执行 `npm install -g @anthropic-ai/claude-code` 时报错 `EPERM` 或 `Access denied`。

**解决方案**：

**以管理员身份运行 PowerShell**：

1. 按 `Win` 键，搜索 `PowerShell`
2. 右键点击 **Windows PowerShell**，选择 **以管理员身份运行**
3. 重新执行安装命令：

```powershell
npm install -g @anthropic-ai/claude-code
```

---

## Q5：安装后 claude 命令找不到

**问题描述**：`npm install -g` 成功完成，但执行 `claude` 时报错找不到命令。

**解决方案**：

1. **关闭并重新打开 PowerShell**
2. 如果仍然找不到，检查 npm 全局安装路径是否在 PATH 中：

```powershell
npm config get prefix
```

将输出的路径添加到系统 PATH：

- 打开 **设置 → 系统 → 关于 → 高级系统设置 → 环境变量**
- 在 **用户变量** 的 `Path` 中添加 npm 输出的路径

3. 重新打开 PowerShell 验证：

```powershell
claude --version
```

---

## Q6：Node.js 版本过低

**问题描述**：安装 Claude Code 时报错不兼容或运行时崩溃。

**解决方案**：

Claude Code 要求 Node.js >= 18。检查当前版本：

```powershell
node --version
```

如果版本低于 v18，去 [nodejs.org](https://nodejs.org/) 重新下载最新 LTS 版本安装（会自动覆盖旧版本）。
