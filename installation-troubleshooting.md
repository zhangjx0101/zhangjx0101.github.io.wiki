# 安装常见问题

> 记录在 macOS 上安装 Claude Code 和 Quarto 时遇到的问题及解决办法。

---

## Q1：Claude Code 登录失败显示 403

**问题描述**：执行 `claude /login` 时报错：

```
Failed to fetch user roles: Request failed with status code 403
```

**原因分析**：

Claude Code 是 Node.js 命令行程序，**不走系统代理**。即使浏览器能正常访问，终端里的 Claude Code 并不知道代理的存在，请求直接发到 Anthropic 服务器，被拦截返回 403。

**解决方案**：

**第一步：创建配置目录**

```bash
mkdir -p ~/.claude
```

**第二步：创建配置文件**

```bash
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "HTTP_PROXY": "http://127.0.0.1:10808",
    "HTTPS_PROXY": "http://127.0.0.1:10808"
  }
}
EOF
```

> 注意：`10808` 是 v2rayN 默认的 HTTP 代理端口，请根据你自己的代理软件和端口进行调整。

**第三步：验证配置**

```bash
cat ~/.claude/settings.json
```

**第四步：重新登录**

```bash
claude /login
```

选择 Claude App 方式登录，浏览器弹出授权页面，授权后即可成功。

**原理说明**：

`~/.claude/settings.json` 中的 `env` 字段是 Claude Code 专门读取的环境变量配置。启动时会把 `HTTP_PROXY` 和 `HTTPS_PROXY` 注入运行环境，使所有请求通过本地代理转发：

```
Claude Code 发请求
    → 读到 HTTP_PROXY=127.0.0.1:10808
    → 请求发给本地代理（如 v2rayN）
    → 代理通过节点转发到海外
    → 到达 Anthropic 服务器
    → 认证成功
```

---

## Q2：Quarto 安装后终端找不到命令

**问题描述**：安装 Quarto `.pkg` 后，终端输入 `quarto --version` 报错：

```
zsh: command not found: quarto
```

但使用完整路径可以运行：

```bash
/Applications/quarto/bin/quarto --version
# 输出：1.8.27
```

**原因分析**：

Quarto 安装到了 `/Applications/quarto/bin/`，但这个路径不在 shell 的 `PATH` 环境变量中，所以终端找不到 `quarto` 命令。

**解决方案**：

将 Quarto 路径添加到 `~/.zshrc`：

```bash
echo 'export PATH="/Applications/quarto/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

验证：

```bash
quarto --version
# 输出：1.8.27
```

> 如果你使用的是 bash 而非 zsh，把 `~/.zshrc` 替换为 `~/.bashrc`。
