# Windows 环境搭建与使用指南

> 已有 macOS 搭建好的网站仓库，如何在 Windows 台式机上同步并维护。

---

## 一、环境准备

### 1.1 安装 Git

1. 打开 [git-scm.com/download/win](https://git-scm.com/download/win)，下载安装包
2. 安装时一路默认即可，注意以下选项：
   - **Default editor**：选择你习惯的编辑器（推荐 VS Code）
   - **Adjusting your PATH**：选择 **Git from the command line and also from 3rd-party software**
   - **Line ending conversions**：选择 **Checkout as-is, commit Unix-style line endings**（推荐，避免中英文协作时换行符问题）
3. 安装完成后，打开 **PowerShell** 或 **命令提示符**，验证：

```powershell
git --version
# 应输出：git version 2.x.x
```

### 1.2 安装 Quarto

1. 打开 [quarto.org/docs/download](https://quarto.org/docs/download/)
2. 下载 **Windows** 版 `.msi` 安装包
3. 双击安装，一路默认
4. 安装完成后重新打开 PowerShell，验证：

```powershell
quarto --version
# 应输出：1.8.x 或更高
```

> 如果提示找不到命令，需要将 Quarto 添加到 PATH。打开 **设置 → 系统 → 关于 → 高级系统设置 → 环境变量**，在 `Path` 中添加 `C:\Program Files\Quarto\bin`。

### 1.3 安装 GitHub CLI

1. 打开 PowerShell，使用 winget 安装（Windows 10/11 自带）：

```powershell
winget install --id GitHub.cli
```

或者从 [cli.github.com](https://cli.github.com/) 下载安装包。

2. 重新打开 PowerShell，验证：

```powershell
gh --version
```

3. 登录 GitHub：

```powershell
gh auth login
```

按提示选择：
- **GitHub.com** → 回车
- **HTTPS** → 回车
- **Authenticate Git with your GitHub credentials?** → Yes
- **Login with a web browser** → 回车
- 复制验证码，浏览器中粘贴并授权

### 1.4 安装 Node.js（Claude Code 依赖）

1. 打开 [nodejs.org](https://nodejs.org/)，下载 **LTS 版本**
2. 双击安装，勾选 **Automatically install the necessary tools**
3. 验证：

```powershell
node --version
# 应输出：v20.x.x 或更高

npm --version
```

### 1.5 安装 Claude Code

**第一步：修改 PowerShell 执行策略**

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**第二步：安装**

```powershell
npm install -g @anthropic-ai/claude-code
```

验证：

```powershell
claude --version
```

**第三步：配置代理**

> ⚠️ **注意**：macOS 上通过 `~/.claude/settings.json` 配置代理的方式在 Windows 上**不生效**。Windows 必须使用系统环境变量。

```powershell
[System.Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1", "User")
```

> 端口号 `10808` 是 v2rayN 的默认 HTTP 代理端口，Clash for Windows 通常是 `7890`，请根据你的代理软件调整。

设置完后 **关闭 PowerShell，重新打开**。

**第四步：登录**

```powershell
claude /login
```

选择 Claude App 方式登录，浏览器弹出授权页面，授权即可成功。

### 1.6 安装代码编辑器（推荐）

推荐安装 [VS Code](https://code.visualstudio.com/)：

```powershell
winget install --id Microsoft.VisualStudioCode
```

---

## 二、克隆仓库

### 2.1 选择工作目录

建议放在用户目录下，和 macOS 保持一致的习惯：

```powershell
cd $env:USERPROFILE
```

### 2.2 克隆

```powershell
gh repo clone zhangjx0101/zhangjx0101.github.io
```

或使用 Git：

```powershell
git clone https://github.com/zhangjx0101/zhangjx0101.github.io.git
```

### 2.3 进入项目目录

```powershell
cd zhangjx0101.github.io
```

### 2.4 配置 Git 用户信息

```powershell
git config user.name "zhangjx0101"
git config user.email "your-email@example.com"
```

### 2.5 验证网站可以正常构建

```powershell
quarto preview
```

浏览器应自动打开，显示网站。按 `Ctrl + C` 停止。

---

## 三、日常使用

### 3.1 每次开始工作前：同步最新代码

如果你在 macOS 上做了修改并推送，Windows 上需要先拉取最新代码：

```powershell
cd $env:USERPROFILE\zhangjx0101.github.io
git pull origin main
```

> **重要**：每次开始修改之前都要先 `git pull`，避免两台电脑的修改产生冲突。

### 3.2 本地预览

```powershell
quarto preview
```

如果样式不更新，清除缓存：

```powershell
# PowerShell 中删除缓存目录
Remove-Item -Recurse -Force _site, .quarto, _freeze -ErrorAction SilentlyContinue
quarto preview
```

> **建议**：在 PowerShell 配置文件中添加快捷函数。编辑 `$PROFILE`：
>
> ```powershell
> # 打开配置文件（如果不存在会提示创建）
> notepad $PROFILE
> ```
>
> 添加以下内容：
>
> ```powershell
> function qclean { Remove-Item -Recurse -Force _site, .quarto, _freeze -ErrorAction SilentlyContinue }
> function qpreview { qclean; quarto preview }
> ```
>
> 保存后重新打开 PowerShell，即可使用 `qpreview` 命令。

### 3.3 修改内容

和 macOS 完全一样，所有 `.qmd` 文件的格式和语法通用。参考 [[macOS 日常使用指南|daily-usage-guide]] 中的"常见修改操作"部分。

用 VS Code 打开项目：

```powershell
code $env:USERPROFILE\zhangjx0101.github.io
```

### 3.4 发布更新

```powershell
# 保存源码
git add -A
git commit -m "描述修改内容"
git push origin main

# 发布网站
quarto publish gh-pages --no-prompt
```

---

## 四、在 Windows 上使用 Claude Code

### 4.1 启动

```powershell
cd $env:USERPROFILE\zhangjx0101.github.io
claude
```

### 4.2 Claude Code 在 Windows 上的注意事项

| 事项 | 说明 |
|------|------|
| 终端 | 推荐使用 **Windows Terminal** + **PowerShell 7**，体验最佳 |
| 路径分隔符 | Claude Code 能自动处理 `\` 和 `/` 的差异，不需要担心 |
| 代理配置 | 必须使用 **系统环境变量**（`settings.json` 在 Windows 上不生效），详见 [1.5 节](#15-安装-claude-code) |
| 交互式命令 | `gh auth login` 等交互式命令需要在 Claude Code 外的终端运行 |
| Shell 命令 | Claude Code 在 Windows 上会使用 PowerShell，语法和 macOS 的 bash/zsh 有差异 |

### 4.3 安装 Windows Terminal（推荐）

Windows 11 自带。Windows 10 用户：

```powershell
winget install --id Microsoft.WindowsTerminal
```

### 4.4 安装 PowerShell 7（推荐）

Windows 自带的是 PowerShell 5.1，建议升级到 7：

```powershell
winget install --id Microsoft.PowerShell
```

安装后在 Windows Terminal 中可以选择 PowerShell 7 作为默认 Shell。

### 4.5 模型选择

和 macOS 一样：

```
/model sonnet    # 简单修改、部署
/model opus      # 复杂调试、新功能
```

---

## 五、两台电脑协作工作流

### 5.1 黄金规则

```
开始工作 → git pull → 修改 → git push → 切换电脑 → git pull → ...
```

**永远在修改前 `git pull`，修改后 `git push`。**

### 5.2 推荐工作流

```
┌─────────────────────────────────────────┐
│            macOS (MacBook)              │
│                                         │
│  1. git pull origin main                │
│  2. 修改文件                             │
│  3. quarto preview 预览                  │
│  4. git add → commit → push             │
│  5. quarto publish gh-pages --no-prompt │
│                                         │
└──────────────────┬──────────────────────┘
                   │ push
                   ▼
          ┌────────────────┐
          │    GitHub       │
          │  (远程仓库)     │
          └────────┬───────┘
                   │ pull
                   ▼
┌─────────────────────────────────────────┐
│           Windows (台式机)               │
│                                         │
│  1. git pull origin main                │
│  2. 修改文件                             │
│  3. quarto preview 预览                  │
│  4. git add → commit → push             │
│  5. quarto publish gh-pages --no-prompt │
│                                         │
└─────────────────────────────────────────┘
```

### 5.3 如果遇到冲突

如果忘记 `git pull` 就开始修改，推送时可能报错：

```
! [rejected]        main -> main (fetch first)
```

解决方法：

```powershell
# 拉取远程修改并合并
git pull origin main

# 如果有冲突，Git 会标记冲突文件
# 用编辑器打开冲突文件，手动解决（保留需要的内容）
# 冲突标记长这样：
# <<<<<<< HEAD
# 你本地的修改
# =======
# 远程的修改
# >>>>>>> origin/main

# 解决后：
git add .
git commit -m "Resolve merge conflict"
git push origin main
```

> **避免冲突的最佳实践**：
> - 同一时间只在一台电脑上修改
> - 每次修改完立即 push
> - 每次开始前立即 pull
> - 尽量避免两台电脑同时修改同一个文件

---

## 六、Windows 常用命令速查

| 操作 | PowerShell 命令 |
|------|----------------|
| 进入项目目录 | `cd $env:USERPROFILE\zhangjx0101.github.io` |
| 本地预览 | `quarto preview` |
| 清除缓存 | `Remove-Item -Recurse -Force _site, .quarto, _freeze -ErrorAction SilentlyContinue` |
| 清除缓存并预览 | `qclean; quarto preview`（需配置 $PROFILE） |
| 停止预览 | `Ctrl + C` |
| 构建网站 | `quarto render` |
| 发布到线上 | `quarto publish gh-pages --no-prompt` |
| 同步远程代码 | `git pull origin main` |
| 查看修改状态 | `git status` |
| 添加所有修改 | `git add -A` |
| 提交修改 | `git commit -m "描述"` |
| 推送到远程 | `git push origin main` |
| 查看修改差异 | `git diff` |
| 启动 Claude Code | `claude` |

### macOS vs Windows 命令对照

| 操作 | macOS (zsh/bash) | Windows (PowerShell) |
|------|-----------------|---------------------|
| 删除缓存目录 | `rm -rf _site .quarto _freeze` | `Remove-Item -Recurse -Force _site, .quarto, _freeze` |
| 查看文件内容 | `cat file.txt` | `Get-Content file.txt` |
| 创建目录 | `mkdir -p path/to/dir` | `mkdir -p path\to\dir` 或 `New-Item -ItemType Directory -Path path\to\dir` |
| 环境变量 | `echo $HOME` | `echo $env:USERPROFILE` |
| 编辑 shell 配置 | `nano ~/.zshrc` | `notepad $PROFILE` |
| 查看端口占用 | `lsof -i :5556` | `netstat -ano \| findstr :5556` |
| 杀进程 | `kill <PID>` | `Stop-Process -Id <PID>` |

---

## 七、常见问题

### Q1：quarto preview 报错端口占用

```powershell
quarto preview --port 5560
```

或关闭占用进程：

```powershell
netstat -ano | findstr :5556
# 找到 PID（最后一列数字）
Stop-Process -Id <PID>
```

### Q2：Git push 报认证失败

```powershell
gh auth status
# 如果未登录或过期
gh auth login
```

### Q3：字体在 Windows 上显示不同

网站使用的 Web 字体（LXGW WenKai、Noto Serif SC 等）是从 CDN 加载的，不依赖本地字体，所以在所有平台上显示应该一致。如果看到差异：

- 清除浏览器缓存：`Ctrl + Shift + R`
- 检查网络是否能访问 CDN（可能需要代理）

### Q4：换行符警告

Git 可能提示：

```
warning: LF will be replaced by CRLF
```

这是 Windows 和 macOS 换行符不同导致的。如果安装 Git 时选择了推荐的换行符选项，这个警告可以忽略。也可以在项目根目录创建 `.gitattributes`：

```
* text=auto eol=lf
```

### Q5：PowerShell 脚本执行被禁止

如果 PowerShell 提示脚本执行策略限制：

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Q6：Claude Code 安装或登录失败

**安装失败**：确保 Node.js 版本 >= 18：

```powershell
node --version
```

如果版本过低，去 [nodejs.org](https://nodejs.org/) 下载最新 LTS 版本重新安装。

如果 npm 安装报权限错误，以管理员身份打开 PowerShell 再执行：

```powershell
npm install -g @anthropic-ai/claude-code
```

**登录报 403**：代理未生效。`~/.claude/settings.json` 的代理配置在 Windows 上不被读取，必须使用系统环境变量：

```powershell
[System.Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:10808", "User")
[System.Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1", "User")
```

设置完后**关闭 PowerShell，重新打开**，再运行 `claude /login`。

> 详细说明见 [[Windows 安装 Claude Code 常见问题|windows-claude-code-troubleshooting]]。
