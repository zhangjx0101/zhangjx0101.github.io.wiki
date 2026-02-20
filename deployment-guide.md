# GitHub Pages 部署与自定义域名配置

> 记录将 Quarto 网站部署到 GitHub Pages 并绑定自定义域名（腾讯云 DNS）的完整过程及踩坑记录。

---

## 第一部分：部署到 GitHub Pages

### Q1：Git push 失败，无法认证

**问题描述**：执行 `git push origin main` 时报错：

```
fatal: could not read Username for 'https://github.com': Device not configured
```

**原因分析**：本地 Git 没有配置 GitHub 认证凭据，HTTPS 方式推送需要用户名和密码（或 Token）。

**解决方案**：使用 GitHub CLI 进行认证。

**第一步：安装 GitHub CLI**

```bash
brew install gh
```

**第二步：登录认证**

打开一个新的终端窗口（不是在 Claude Code 里），执行：

```bash
gh auth login
```

按提示选择：
- **GitHub.com** → 回车
- **HTTPS** → 回车
- **Authenticate Git with your GitHub credentials?** → Yes
- **Login with a web browser** → 回车

屏幕会显示一个一次性验证码（如 `XXXX-XXXX`），按回车后浏览器自动打开，输入验证码并授权。

> 注意：`gh auth login` 是交互式命令，必须在普通终端中运行，不能在 Claude Code 内执行。

**第三步：推送代码**

```bash
git push origin main
```

---

### Q2：Quarto publish gh-pages 报错分支不存在

**问题描述**：执行 `quarto publish gh-pages` 时报错：

```
ERROR: Unable to publish to GitHub Pages (the remote origin does not have a branch named "gh-pages")
```

**原因分析**：`gh-pages` 分支尚未创建，Quarto 需要该分支已存在才能推送。

**解决方案**：手动创建空的 `gh-pages` 分支：

```bash
git checkout --orphan gh-pages
git reset --hard
git commit --allow-empty -m "Initialize gh-pages branch"
git push origin gh-pages
git checkout main
```

然后重新发布：

```bash
quarto publish gh-pages --no-prompt
```

---

### Q3：网站显示 404

**问题描述**：推送成功后访问 `https://<username>.github.io` 显示 404 页面。

**原因分析**：GitHub Pages 的部署源默认可能指向 `main` 分支，而 Quarto 构建的网站内容在 `gh-pages` 分支。

**解决方案**：

1. 打开仓库页面 → **Settings** → 左侧 **Pages**
2. **Source** 选择 **Deploy from a branch**
3. **Branch** 选择 **gh-pages**，目录选 **/ (root)**
4. 点 **Save**

等待 1-2 分钟后刷新页面即可。

---

## 第二部分：自定义域名配置

### 整体流程

```
腾讯云 DNS 添加记录 → GitHub 验证域名所有权 → 绑定自定义域名 → 启用 HTTPS
```

### Q4：腾讯云 DNS 解析配置

在 [腾讯云 DNSPod 控制台](https://console.dnspod.cn/) 找到你的域名，添加以下记录：

| 记录类型 | 主机记录 | 记录值 |
|----------|----------|--------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<username>.github.io` |

> **注意**：腾讯云免费版 DNS 可能限制 A 记录数量（如只允许 2 条）。2 条 A 记录已经足够正常使用，GitHub 会自动负载均衡。CNAME 记录不受 A 记录数量限制，可以正常添加。

---

### Q5：GitHub 自定义域名提示"已被占用"

**问题描述**：在仓库 Settings → Pages → Custom domain 填入域名后，GitHub 提示该域名已被占用或无法使用。

**原因分析**：GitHub 要求先验证域名所有权，防止域名被冒用。

**解决方案**：

**第一步：添加域名验证**

1. 点击 GitHub 右上角头像 → **Settings**（注意是**账号设置**，不是仓库设置）
2. 左侧找到 **Pages**
3. 点 **Add a domain**
4. 输入你的域名，点 **Add domain**
5. GitHub 会给出一条 TXT 记录，格式类似：
   - 主机记录：`_github-pages-challenge-<username>`
   - 记录值：一串随机字符串

**第二步：在腾讯云添加 TXT 记录**

| 记录类型 | 主机记录 | 记录值 |
|----------|----------|--------|
| TXT | `_github-pages-challenge-<username>` | GitHub 提供的字符串 |

添加后等待 DNS 生效（通常几秒到几分钟）。

**第三步：回 GitHub 验证**

回到 `https://github.com/settings/pages`，点域名旁边的 **...** → **Verify**。

验证成功后，再去仓库 Settings → Pages → Custom domain 填入域名即可。

---

### Q6：Enforce HTTPS 无法勾选

**问题描述**：绑定自定义域名后，Enforce HTTPS 选项显示灰色不可勾选，提示证书尚未准备好。

**原因分析**：GitHub 需要为你的自定义域名申请 Let's Encrypt SSL 证书，这个过程需要时间。

**解决方案**：

- 等待 10-30 分钟后刷新页面，Enforce HTTPS 即可勾选
- 在此期间，`http://` 访问已经可用
- 证书签发成功后勾选 Enforce HTTPS，网站即可通过 `https://` 访问

---

## 部署检查清单

- [ ] `git push origin main` 成功
- [ ] `quarto publish gh-pages --no-prompt` 成功
- [ ] GitHub Settings → Pages → Source 设为 `gh-pages` 分支
- [ ] DNS A 记录指向 GitHub Pages IP（至少 2 条）
- [ ] DNS CNAME 记录 `www` 指向 `<username>.github.io`
- [ ] GitHub 账号设置中域名验证通过（TXT 记录）
- [ ] 仓库 Settings → Pages → Custom domain 已填写
- [ ] Enforce HTTPS 已勾选
- [ ] `https://your-domain.com` 可正常访问

---

## 后续更新网站

每次修改内容后，只需执行：

```bash
quarto publish gh-pages --no-prompt
```

Quarto 会自动渲染并推送到 `gh-pages` 分支，GitHub Pages 会在几分钟内自动更新。

如果只是修改了源文件想保存到 `main` 分支：

```bash
git add <修改的文件>
git commit -m "描述修改内容"
git push origin main
```

> 注意：`main` 分支存放源码，`gh-pages` 分支存放构建后的网站文件。两者需要分别推送。
