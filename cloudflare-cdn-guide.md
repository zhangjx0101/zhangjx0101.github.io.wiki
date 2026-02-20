# Cloudflare CDN 配置指南

本文档记录了如何为 GitHub Pages 网站配置 Cloudflare CDN，实现全球加速、自动缓存清除，以及 HTTPS 保护。

---

## 一、为什么要用 Cloudflare？

### 问题背景

GitHub Pages 的服务器在海外，国内访问可能较慢。此外，每次部署后浏览器可能命中旧缓存，需要用户手动 `Cmd+Shift+R` 强制刷新才能看到最新内容。

### Cloudflare 解决了什么

| 问题 | Cloudflare 的解决方式 |
|------|----------------------|
| 国内访问慢 | 全球 300+ CDN 节点缓存并分发内容，用户访问最近的节点 |
| 部署后缓存未更新 | GitHub Actions 部署后自动调用 API 清除全站缓存 |
| HTTPS 证书管理 | 自动签发和续期 SSL 证书，免费使用 |
| DDoS 攻击 | 免费计划即包含基础 DDoS 防护 |
| 带宽 | GitHub Pages 有软性带宽限制，CDN 可减轻源站压力 |

### 原理图

```
用户请求 zhangjx.com
        │
        ▼
  ┌─────────────┐
  │  Cloudflare  │  ← DNS 解析指向 Cloudflare
  │  CDN 节点    │  ← 全球就近节点响应
  └──────┬──────┘
         │ 缓存未命中时回源
         ▼
  ┌─────────────┐
  │ GitHub Pages │  ← 实际托管网站内容
  │  源站服务器   │
  └─────────────┘
```

**关键概念：**

- **DNS 代理（Proxied）**：域名解析不直接返回 GitHub Pages 的 IP，而是返回 Cloudflare 的 IP。所有流量先经过 Cloudflare，再转发到 GitHub Pages。这就是"橙色云朵"的含义。
- **缓存清除（Cache Purge）**：Cloudflare 提供 API 接口，可以程序化地清除所有缓存。我们在 GitHub Actions 部署完成后自动调用此 API，确保新内容立即生效。
- **SSL/TLS Full 模式**：Cloudflare ↔ 用户 之间使用 HTTPS（Cloudflare 证书），Cloudflare ↔ GitHub Pages 之间也使用 HTTPS（GitHub 证书），端到端加密。

---

## 二、Cloudflare 账号注册与域名添加

### 2.1 注册 Cloudflare

1. 前往 [dash.cloudflare.com](https://dash.cloudflare.com)
2. 使用邮箱注册账号

### 2.2 添加域名

1. 登录后点击 **Add a site**
2. 输入你的域名（如 `example.com`），注意不需要带 `www`
3. 保持 **Quick scan for DNS records** 选中
4. 点击继续

### 2.3 选择套餐

选择 **Free**（免费计划），对于个人网站完全够用。免费计划包含：
- 无限带宽的 CDN
- 通用 SSL 证书
- 基础 DDoS 防护
- 每月 10,000 次 Cache Purge API 调用

---

## 三、DNS 记录配置

Cloudflare 会自动扫描你现有的 DNS 记录。确认以下记录正确：

| 类型 | 名称 | 内容 | 代理状态 |
|------|------|------|----------|
| `A` | `@` | `185.199.108.153` | 已代理（橙色云朵 ☁️） |
| `A` | `@` | `185.199.109.153` | 已代理（橙色云朵 ☁️） |
| `CNAME` | `www` | `<username>.github.io` | 已代理（橙色云朵 ☁️） |

> **说明：**
> - `185.199.108.153` 和 `185.199.109.153` 是 GitHub Pages 的服务器 IP
> - `@` 代表根域名（如 `example.com`）
> - **代理状态必须为"已代理"（橙色云朵）**，这样流量才会经过 Cloudflare CDN。如果是"仅 DNS"（灰色云朵），则只做 DNS 解析，不走 CDN
> - MX 记录的提醒可以忽略（除非你需要 @域名 的邮箱服务）

---

## 四、更换域名服务器（Nameserver）

这是最关键的一步——将域名的 DNS 解析权从原注册商转移到 Cloudflare。

### 4.1 获取 Cloudflare Nameserver

在 Cloudflare 的设置页面中，会显示两个 nameserver 地址，类似：

```
linda.ns.cloudflare.com
skip.ns.cloudflare.com
```

> 每个账号分配的 nameserver 不同，以实际显示的为准。

### 4.2 在域名注册商修改

以腾讯云为例：

1. 登录 [腾讯云域名管理控制台](https://console.cloud.tencent.com/domain)
2. 找到你的域名 → 点击 **管理**
3. 找到 **DNS 服务器** → 点击 **修改**
4. 选择 **使用非腾讯云 DNS**
5. 输入 Cloudflare 提供的两个 nameserver
6. 点击 **提交**

> **注意：** 修改 nameserver 后，DNS 传播可能需要几分钟到 48 小时，通常在 30 分钟内生效。

### 4.3 验证激活

回到 Cloudflare 面板：
1. 进入你的域名 → **Overview**
2. 点击 **Check nameservers now**（如果有的话）
3. 等待状态变为 **Active**

Cloudflare 激活后会发送邮件通知。

---

## 五、SSL/TLS 配置

### 5.1 加密模式

1. 进入域名面板 → 左侧菜单 **SSL/TLS** → **Overview**
2. 选择 **Full**

> **为什么选 Full？**
>
> | 模式 | 说明 |
> |------|------|
> | Off | 不加密，不推荐 |
> | Flexible | Cloudflare ↔ 用户 加密，Cloudflare ↔ 源站 **不**加密 |
> | **Full** | 两段都加密，源站证书可以是自签名的 |
> | Full (Strict) | 两段都加密，源站必须有受信任的证书 |
>
> GitHub Pages 自带 HTTPS 证书，所以选 **Full** 即可（不需要 Strict，因为 Cloudflare 代理后 GitHub 的证书可能域名不完全匹配）。

### 5.2 强制 HTTPS

1. 左侧菜单 **SSL/TLS** → **Edge Certificates**
2. 开启 **Always Use HTTPS** — 自动将 HTTP 请求 301 重定向到 HTTPS
3. 开启 **Automatic HTTPS Rewrites** — 自动将页面中的 HTTP 资源链接改为 HTTPS，避免混合内容警告

---

## 六、GitHub Actions 自动清除缓存

这是整套方案的核心——每次部署后自动调用 Cloudflare API 清除全站缓存。

### 6.1 创建 Cloudflare API Token

1. 登录 Cloudflare → 右上角头像 → **My Profile** → **API Tokens**
2. 点击 **Create Token** → **Create Custom Token**
3. 配置：
   - **Token name**：`GitHub Actions Cache Purge`（任意名称）
   - **Permissions**：Zone → Cache Purge → Purge
   - **Zone Resources**：Include → Specific zone → 你的域名
4. 点击 **Continue to summary** → **Create Token**
5. 复制生成的 Token（只显示一次，务必保存）

> **安全原则：** 遵循最小权限原则，此 Token 只有清除缓存的权限，即使泄露也不会影响 DNS 或其他配置。

### 6.2 获取 Zone ID

1. 进入域名面板 → **Overview**
2. 右侧栏下方 **API** 区域 → 复制 **Zone ID**

### 6.3 添加 GitHub Secrets

在 GitHub 仓库 → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**，添加：

| Name | Value |
|------|-------|
| `CLOUDFLARE_ZONE_ID` | 你的 Zone ID |
| `CLOUDFLARE_API_TOKEN` | 你的 API Token |

> **为什么用 Secrets？** Secrets 是 GitHub 提供的加密存储，值在日志中会被自动遮蔽为 `***`，不会泄露到公开仓库中。

### 6.4 修改 GitHub Actions Workflow

在 `.github/workflows/publish.yml` 中，在部署步骤之后添加缓存清除步骤：

```yaml
on:
  workflow_dispatch:
  push:
    branches: main

name: Quarto Publish

jobs:
  build-deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Quarto
        uses: quarto-dev/quarto-actions/setup@v2

      - name: Render and Publish
        uses: quarto-dev/quarto-actions/publish@v2
        with:
          target: gh-pages
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Purge Cloudflare Cache
        run: |
          curl -s -X POST \
            "https://api.cloudflare.com/client/v4/zones/${{ secrets.CLOUDFLARE_ZONE_ID }}/purge_cache" \
            -H "Authorization: Bearer ${{ secrets.CLOUDFLARE_API_TOKEN }}" \
            -H "Content-Type: application/json" \
            --data '{"purge_everything":true}'
```

### 6.5 工作原理

```
git push origin main
       │
       ▼
GitHub Actions 触发
       │
       ├── 1. Checkout 代码
       ├── 2. 安装 Quarto
       ├── 3. 渲染并发布到 gh-pages 分支
       └── 4. 调用 Cloudflare API 清除全站缓存  ← 新增
              │
              ▼
       Cloudflare 清空所有 CDN 节点的缓存
              │
              ▼
       下次用户访问时，CDN 从 GitHub Pages 拉取最新内容
```

> **`purge_everything: true`** 表示清除全站缓存。也可以按 URL 精确清除，但对于个人网站，全站清除更简单可靠。

---

## 七、验证配置

### 7.1 检查 CDN 是否生效

在终端运行：

```bash
curl -I https://your-domain.com
```

查看响应头：
- `server: cloudflare` — 确认流量经过 Cloudflare
- `cf-cache-status: HIT` — 内容从 CDN 缓存返回（首次访问可能是 `MISS`）
- `cf-ray: xxx-LAX` — Cloudflare 机房代码（如 LAX 表示洛杉矶节点）

### 7.2 检查自动缓存清除

1. 推送一次代码到 main
2. 去 GitHub 仓库 → **Actions** 标签页
3. 查看最新的 workflow run
4. 确认 "Purge Cloudflare Cache" 步骤成功（绿色 ✓）

### 7.3 检查 SSL

访问 `http://your-domain.com`（注意是 http），应自动跳转到 `https://your-domain.com`。

---

## 八、Cloudflare 免费计划功能一览

| 功能 | 说明 |
|------|------|
| CDN | 全球 300+ 节点，无限带宽 |
| SSL/TLS | 自动签发、续期 Universal SSL 证书 |
| DDoS 防护 | 无上限的 L3/L4 DDoS 防护 |
| Cache Purge API | 每月 10,000 次调用 |
| Always HTTPS | 自动重定向 HTTP → HTTPS |
| HTTP/2 & HTTP/3 | 默认开启，提升传输性能 |
| Brotli 压缩 | 比 gzip 更高效的压缩算法 |
| Web Analytics | 基于隐私的网站分析（可选开启） |

---

## 九、常见问题

### Q1：更换 Nameserver 后网站打不开了？

DNS 传播需要时间（通常 30 分钟内）。等待 DNS 生效即可。可用以下命令检查传播状态：

```bash
dig your-domain.com NS
```

如果返回的是 Cloudflare 的 nameserver，说明已生效。

### Q2：GitHub Pages 自定义域名设置需要改吗？

不需要。GitHub Pages 的 Custom domain 设置保持不变，CNAME 文件保持不变。Cloudflare 作为中间层，对 GitHub Pages 来说是透明的。

### Q3：Cloudflare 免费计划有限制吗？

对于个人网站几乎没有实际限制。免费计划的主要限制是：
- 不支持自定义缓存规则（Page Rules 限 3 条）
- 不支持 WAF 自定义规则
- 分析数据保留时间较短

这些对个人学术网站都不影响。

### Q4：如何暂时绕过 CDN 直接访问源站？

在 Cloudflare DNS 设置中，将记录的代理状态从"已代理"（橙色云朵）改为"仅 DNS"（灰色云朵）即可。排查问题后记得改回来。

### Q5：Cache Purge 失败了怎么办？

检查：
1. GitHub Secrets 中的 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ZONE_ID` 是否正确
2. API Token 是否有 Cache Purge 权限
3. Token 是否绑定了正确的 Zone

即使 Cache Purge 失败，网站部署本身不受影响，只是缓存需要自然过期（默认约 4 小时）。

### Q6：国内访问速度提升明显吗？

Cloudflare 免费计划在国内没有专属节点，但部分地区会通过亚太节点（如日本、新加坡、香港）响应，相比直连美国的 GitHub Pages 仍有一定改善。如需更好的国内速度，可考虑升级 Cloudflare 付费计划或使用国内 CDN（需备案）。
