# Quarto 双语学术个人网站搭建笔记

> 本文档详细记录了使用 Claude Code 搭建 Quarto 双语（中英文）学术个人网站的完整过程，包括遇到的所有问题、解决方案、最终配置及 Claude Code 使用经验。

---

## 目录

1. [项目概述](#1-项目概述)
2. [遇到的问题与解决方案](#2-遇到的问题与解决方案)
3. [关键配置参考](#3-关键配置参考)
4. [Claude Code 使用优化指南](#4-claude-code-使用优化指南)
5. [Quarto 学术网站搭建清单](#5-quarto-学术网站搭建清单)

---

## 1. 项目概述

### 1.1 项目目标

搭建一个中英文双语的学术个人主页，面向经济学博士生 Zhang Jiaxing，风格简洁专业，参考 [kazuyanagimoto.com](https://kazuyanagimoto.com) 的设计。

### 1.2 技术栈

| 组件 | 技术 |
|------|------|
| 静态网站生成 | Quarto 1.8.27 |
| 样式 | SCSS (Bootstrap 5 主题定制) |
| 模板 | EJS (Quarto listing templates) |
| 前端交互 | 原生 JavaScript (语言切换、footer 翻译) |
| 字体 | LXGW WenKai (中文无衬线)、Noto Serif SC (中文衬线)、Commissioner (英文无衬线)、Fraunces (英文标题) |
| 部署 | GitHub Pages (gh-pages 分支) |
| CI/CD | GitHub Actions (quarto-dev/quarto-actions) |
| 域名 | 自定义域名 zhangjx.com |

### 1.3 网站结构

```
zhangjx0101.github.io/
├── _quarto.yml              # 全局配置
├── _variables.yml            # 全局变量（URL、邮箱等）
├── index.qmd                 # 英文首页（trestles 模板）
├── about/index.qmd           # 英文 About 页（完整版，带 banner）
├── research/index.qmd        # 英文研究列表页
├── research/*/index.qmd      # 各研究项目详情
├── blog/index.qmd            # 英文博客列表
├── blog/2026/*/index.qmd     # 博客文章
├── software/index.qmd        # 软件页
├── talks/index.qmd           # 演讲页
├── teaching/index.qmd        # 教学页
├── zh/                       # 中文镜像目录
│   ├── index.qmd
│   ├── about/index.qmd
│   ├── research/index.qmd
│   ├── blog/index.qmd
│   ├── software/index.qmd
│   ├── talks/index.qmd
│   └── teaching/index.qmd
├── static/
│   ├── html/
│   │   ├── custom.scss           # 自定义 SCSS 主题
│   │   ├── lang-switch.html      # 语言切换 JS 脚本
│   │   ├── title-block.html      # 自定义 title-block 模板
│   │   ├── list-research.ejs     # 英文研究列表模板
│   │   ├── list-research-zh.ejs  # 中文研究列表模板
│   │   ├── list-blog.ejs         # 博客列表模板
│   │   └── about/*.ejs           # About 页子模板
│   └── img/                      # 图片资源
├── _extensions/                  # Quarto 扩展
│   ├── mcanouil/iconify/
│   ├── quarto-ext/fontawesome/
│   └── schochastics/academicons/
└── .github/workflows/publish.yml # CI/CD 配置
```

### 1.4 时间线

- **开始时间**：2026-02-17 22:30（北京时间）
- **结束时间**：2026-02-18 17:22（北京时间）
- **总耗时**：约 19 小时（含间歇休息）
- **部署地址**：https://zhangjx.com

### 1.5 参考网站

主要参考 [kazuyanagimoto.com](https://kazuyanagimoto.com)（Kazuharu Yanagimoto 的学术个人主页），使用了其 SCSS 样式框架和 EJS 模板结构作为基础进行改造。

---

## 2. 遇到的问题与解决方案

### 2.1 Quarto EJS/SCSS 缓存问题

**问题描述**：修改 EJS 模板文件或 SCSS 样式后，`quarto preview` 不会自动反映变更，页面样式和模板输出保持旧版。

**原因分析**：Quarto 在多个层级维护缓存：
- `_site/` —— 输出目录，含编译后的 HTML/CSS
- `.quarto/` —— Quarto 内部缓存（包括 SCSS 编译缓存）
- `_freeze/` —— 冻结的计算结果

仅删除 `_site/` 不够，`.quarto/` 中的 SCSS 编译缓存不会更新，导致样式修改无效。

**解决方案**：每次修改 SCSS 或 EJS 后，执行完整清理：

```bash
rm -rf _site .quarto _freeze && quarto preview --port 5556
```

**经验教训**：
- 在开发阶段养成清除缓存的习惯
- 如果修改不生效，**首先怀疑缓存**，这在整个项目中反复出现
- 建议将清理命令写成 Makefile 或 shell alias：
  ```bash
  alias qclean='rm -rf _site .quarto _freeze'
  alias qpreview='qclean && quarto preview'
  ```

---

### 2.2 LXGW WenKai 字体加载失败

**问题描述**：希望使用 LXGW WenKai（霞鹜文楷）作为中文正文字体，但 Google Fonts 上只有繁体版（LXGW WenKai TC），不包含简体中文字符。

**原因分析**：Google Fonts 的 LXGW WenKai 仅收录了 TC（Traditional Chinese）版本，简体中文需要使用第三方 CDN。

**解决方案**：使用 jsDelivr CDN 加载 npm 包 `lxgw-wenkai-webfont`：

```yaml
# _quarto.yml
format:
  html:
    include-in-header:
      - text: |
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-regular.css">
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-bold.css">
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-light.css">
```

最初尝试在 SCSS 中使用 `@import url(...)` 引入字体，但不够可靠（见 2.5），最终改为 HTML `<link>` 标签方式。

**经验教训**：
- Google Fonts 对中文字体的覆盖不完整，简体中文字体优先考虑 jsDelivr / cdnjs 等 CDN
- HTML `<link>` 比 CSS `@import` 更可靠，且支持 `preconnect` 优化

---

### 2.3 Bootstrap CSS 变量链问题

**问题描述**：在 SCSS 中将 LXGW WenKai 添加到 `$font-family-sans-serif` 变量，但页面正文字体没有变化。

**原因分析**：Bootstrap 5 的 CSS 变量传递链为：

```
$font-family-base → --bs-body-font-family → body { font-family }
```

关键点在于 `--bs-body-font-family` 来自 `$font-family-base`，而 **不是** `$font-family-sans-serif`。Cosmo 主题中 `$font-family-base` 有独立定义，不直接引用 `$font-family-sans-serif`。

**解决方案**：直接设置 `$font-family-base`：

```scss
// custom.scss
$font-family-zh: "LXGW WenKai" !default;
$font-family-base: "Commissioner", $font-family-zh !default;
$font-family-sans-serif: $font-family-base !default;
```

**经验教训**：
- Bootstrap 主题定制时需要理清变量传递链，不能想当然
- Quarto 的 Cosmo 主题对 Bootstrap 变量有自己的覆盖，需查看实际编译结果
- 调试时在浏览器 DevTools 中检查 `--bs-body-font-family` 的计算值

---

### 2.4 字体只加载 Regular 字重

**问题描述**：中文字体加载后，正常文本显示正确，但加粗（`<b>` / `<strong>`）的中文文本回退到系统宋体，视觉不协调。

**原因分析**：最初只引入了 `lxgwwenkai-regular.css`，该文件仅定义了 `font-weight: normal` 的字体面。当浏览器需要 bold 字重时，因为没有对应的 `@font-face` 声明，会回退到系统默认字体。

**解决方案**：额外加载 bold 和 light 字重：

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-regular.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-bold.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-light.css">
```

**经验教训**：
- 引入 Web 字体时必须加载所有需要的字重变体
- 中文字体文件较大，如果不需要 light 字重可以省略以加速加载
- 测试时注意检查加粗、斜体等样式变体

---

### 2.5 Noto Serif SC @import 可靠性问题

**问题描述**：标题使用 Noto Serif SC（中文衬线字体），通过 SCSS 中的 `@import url(...)` 从 Google Fonts 引入，但加载不稳定。

**原因分析**：CSS `@import` 是阻塞式加载，且在 SCSS 编译过程中可能被错误处理。同时 Google Fonts 的 `@import` 无法利用 DNS 预连接优化。

**解决方案**：将字体加载移至 HTML `<link>` 标签，并添加 `preconnect`：

```yaml
# _quarto.yml
format:
  html:
    include-in-header:
      - text: |
          <link rel="preconnect" href="https://fonts.googleapis.com">
          <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
          <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&display=swap">
```

SCSS 中保留注释说明：

```scss
// LXGW WenKai and Noto Serif SC loaded via include-in-header in _quarto.yml
```

**经验教训**：
- Google Fonts 推荐使用 `<link>` 而非 `@import`
- `preconnect` 提示可显著加速字体加载
- 在 SCSS 中用 `@import url()` 加载外部资源有兼容性风险

---

### 2.6 Quarto title-block-banner 图片路径 Bug

**问题描述**：在 YAML front matter 中设置 `title-block-banner: /static/img/banner.svg`，期望页面顶部显示 banner 图片，但图片不显示。

**原因分析**：Quarto 对 `title-block-banner` 值为图片路径时生成的 CSS 为：

```css
/* Quarto 错误生成 */
background: /static/img/banner.svg;
```

而正确的 CSS 应为：

```css
/* 正确写法 */
background: url(/static/img/banner.svg);
```

这是 Quarto 的一个已知 bug，图片路径没有被包裹在 `url()` 中。

**解决方案**：放弃 `title-block-banner` 的图片路径用法。改为在 SCSS 中手动指定背景图：

```scss
// custom.scss
#title-block-header {
    .quarto-title-banner.has-banner-image {
        background-image: url("/static/img/banner.jpg");
        background-size: cover;
        background-position: center;
        min-height: 280px;
    }
}
```

对于 About 页面，则采用完全不同的方案（见 2.7）。

**经验教训**：
- Quarto 的某些功能在边缘情况下有 bug，需要查看实际生成的 HTML/CSS
- 对于复杂的 banner 需求，手动 CSS 比依赖 Quarto 内建功能更可控

---

### 2.7 空标题导致 banner div 不生成

**问题描述**：About 页面不希望显示页面标题文字（因为 banner 图片已包含视觉信息），将 `title: ""` 或 `title: " "` 设置为空字符串后，Quarto 不生成 `.quarto-title-banner` div，导致 banner 完全消失。

**原因分析**：Quarto 内部逻辑在 `title` 为空或纯空白时，认为该页面没有标题块，跳过整个 title-block 的生成。

**解决方案**：采用三步组合方案：

1. 设置 `title-block-style: none` 抑制默认标题块
2. 使用 `pagetitle` 提供 SEO 标题（仅出现在 `<title>` 标签中）
3. 用 Markdown 图片语法 + CSS 类手动创建 banner

```yaml
---
pagetitle: "About – Zhang Jiaxing"
page-layout: full
title-block-style: none
---
```

```markdown
::: {.about-banner}
![](/static/img/banner.jpg)
:::
```

对应 SCSS：

```scss
.about-banner {
    margin: -1em -1em 2em -1em;
    width: 100vw;
    margin-left: calc(-50vw + 50%);

    img {
        width: 100%;
        max-height: 350px;
        object-fit: cover;
        object-position: center;
        display: block;
    }
}
```

**经验教训**：
- Quarto 的 `pagetitle` 和 `title` 有不同用途：`pagetitle` 控制浏览器标签标题，`title` 控制页面可见标题
- 当 Quarto 内建组件不满足需求时，用 `title-block-style: none` + 自定义 HTML/CSS 是有效的替代方案

---

### 2.8 中英文页面结构不一致

**问题描述**：搭建中文版页面时，直接复制了英文页面的 `.qmd` 文件但修改不完整，导致中文版缺少部分配置（listing、toc、title-block-banner、`_metadata.yml`），页面布局和功能异常。

**原因分析**：中英文页面之间存在以下差异需要对齐：
- 中文 `zh/research/index.qmd` 缺少 `listing`、`title-block-banner`、`toc: false` 等配置
- 中文博客目录 `zh/blog/` 缺少 `_metadata.yml`
- 中文 listing 引用的模板路径需要使用 `../../` 前缀（因为多了一层 `zh/` 目录）
- 中文 listing 的 `contents` 路径需要指向英文目录的实际文件（如 `../../research/*/index.qmd`）

**解决方案**：系统性逐页对比英文与中文页面的 YAML 配置，确保每个配置项都被正确翻译或调整：

```yaml
# zh/research/index.qmd
---
title: 研究
description: "我的学术研究"
home: true
listing:
  - id: projects
    contents: ../../research/*/index.qmd  # 指向英文实际数据
    sort:
      - "status"
      - "date desc"
    template: ../../static/html/list-research-zh.ejs  # 使用中文模板
    categories: true
title-block-banner: "#fff"
page-layout: full
toc: false
lang: zh-Hans
---
```

```yaml
# zh/blog/_metadata.yml
title-block-banner: true
execute:
  warning: false
  message: false
format:
  html:
    code-tools: true
```

**经验教训**：
- 双语网站中文版不要简单复制英文版，需要建立清单逐项检查
- 特别注意相对路径的变化（`../` vs `../../`）
- 中文 listing 页面应复用英文目录的数据源，避免维护两份内容
- `lang: zh-Hans` 必须添加到每个中文页面

---

### 2.9 $primary 颜色为粉红色

**问题描述**：下拉菜单的 active 状态和某些按钮颜色显示为刺眼的粉红色/红色，与网站整体蓝色调不协调。

**原因分析**：Quarto 的 Cosmo 主题默认设置 `$primary: $pink`（#A52C60），这是 Cosmo 主题的设计选择。Bootstrap 的下拉菜单 active 状态、按钮等组件颜色都依赖 `$primary` 变量。

**解决方案**：在 SCSS 中显式覆盖 `$primary`：

```scss
// custom.scss - scss:defaults 区域
$color-main: #516db0 !default;
$primary: $color-main !default;
```

同时也设置链接颜色和 TOC 颜色以保持一致：

```scss
$link-color: $color-main !default;
$toc-color: $color-main;
$navbar-hl: $color-main !default;
```

**经验教训**：
- 使用第三方 Bootstrap 主题（如 Cosmo）时，务必检查其颜色变量的默认值
- 建议定义一个全局颜色变量（如 `$color-main`）统一管理品牌色
- 可在浏览器 DevTools 中搜索 `--bs-primary` 快速定位颜色问题

---

### 2.10 project.resources 缺失导致图片不复制

**问题描述**：`static/img/` 目录下的图片文件（banner、研究项目缩略图等）在本地开发时可见，但构建后不出现在 `_site/` 中。

**原因分析**：Quarto 默认只复制被页面引用的资源文件。`static/img/` 中的图片如果仅在 CSS（`background-image`）或 EJS 模板中引用，Quarto 无法自动检测这些引用，因此不会复制这些文件。

**解决方案**：在 `_quarto.yml` 的 `project` 节点添加 `resources`：

```yaml
project:
  type: website
  resources:
    - static/img/**
```

**经验教训**：
- Quarto 的资源复制是基于 `.qmd` 文件内容分析的，SCSS/EJS 中的引用不被追踪
- `resources` 配置支持 glob 模式，`**` 表示递归匹配
- 部署前应检查 `_site/` 目录结构，确认所有静态资源都在

---

### 2.11 语言切换从链接改为下拉菜单

**问题描述**：最初语言切换使用一个简单的文字链接（如 "中文"/"English"），但无法显示当前语言状态，用户体验差。

**原因分析**：简单链接无法表达二选一的切换状态。需要显示当前选中的语言，同时提供切换选项。

**解决方案**：在 `_quarto.yml` 中配置为下拉菜单，通过 JavaScript 动态设置路径和激活状态：

```yaml
# _quarto.yml navbar 配置
navbar:
  right:
    # ... 其他导航项
    - icon: globe
      text: "English"
      id: lang-switcher
      menu:
        - text: "English"
          href: /
        - text: "中文 (简体)"
          href: /zh/
```

JavaScript 处理逻辑（`lang-switch.html`）核心：

```javascript
document.addEventListener('DOMContentLoaded', function() {
  var path = window.location.pathname;
  var isZh = path.startsWith('/zh');

  if (isZh) {
    // 1. 修改 navbar 品牌链接到 /zh/
    // 2. 重写所有导航链接，前缀加 /zh
    // 3. 翻译导航文本（About→关于, Research→研究 ...）
    // 4. 更新下拉菜单显示文字为 "中文 (简体)"
    // 5. 设置 active 状态
  } else {
    // 英文页面：设置 English 为 active
    // 中文链接指向 /zh + 当前路径
  }
});
```

**经验教训**：
- Quarto 的 navbar 不支持真正的语言切换功能，需要自行实现
- 用 `include-after-body` 注入 JS 是 Quarto 中最方便的自定义交互方式
- 路径重写需要处理各种边界情况（根路径 `/`、子路径、hash 等）

---

### 2.12 Footer 翻译问题

**问题描述**：Quarto 的 footer 在 `_quarto.yml` 中定义，是全局共享的，中英文页面使用同一个 footer。中文页面的 footer 仍显示英文。

**原因分析**：`_quarto.yml` 中的 `page-footer` 配置是全局的，不支持根据页面语言切换内容。Quarto 没有内建的多语言 footer 机制。

**解决方案**：在 `lang-switch.html` 中使用 JavaScript 在运行时替换 footer 文本：

```javascript
if (isZh) {
    // 翻译 footer
    var footerRight = document.querySelector('.nav-footer-right');
    if (footerRight) {
        footerRight.innerHTML = footerRight.innerHTML
            .replace('Made with', '基于')
            .replace('</a></span>', '</a> 构建</span>')
            .replace('View the source at', '在')
            .replace('GitHub</a></span>', 'GitHub</a> 查看源码</span>');
    }
}
```

**经验教训**：
- JS 字符串替换是"粗暴但有效"的翻译方案，适合 footer 这类简单内容
- 如果翻译内容多，建议使用 JSON 翻译文件 + 遍历替换
- 注意 `innerHTML` 替换时要保留 HTML 标签结构

---

### 2.13 Git Push HTTPS 认证失败

**问题描述**：执行 `git push` 时报错：

```
fatal: could not read Username for 'https://github.com': terminal is not a terminal
```

**原因分析**：GitHub 已停止支持密码认证 HTTPS push，且本机未配置 SSH key 或 credential helper。在 Claude Code 的非交互式终端环境中，无法弹出密码输入框。

**解决方案**：安装 GitHub CLI 并使用浏览器认证：

```bash
# 安装 gh
brew install gh

# 登录（会打开浏览器）
gh auth login

# 之后 git push 自动使用 gh 的 token
git push origin main
```

**经验教训**：
- GitHub CLI (`gh`) 是目前最简便的 GitHub 认证方式
- 认证完成后 `git push` 和 `gh` 命令都可以正常工作
- 也可配置 SSH key，但 `gh auth login` 更快捷

---

### 2.14 gh-pages 分支不存在

**问题描述**：执行 `quarto publish gh-pages` 失败，因为 `gh-pages` 分支不存在。

**原因分析**：`quarto publish gh-pages` 命令需要目标仓库已有 `gh-pages` 分支。新建仓库默认只有 `main` 分支。

**解决方案**：手动创建 orphan 分支：

```bash
# 创建空的 gh-pages 分支
git checkout --orphan gh-pages
git reset --hard
git commit --allow-empty -m "Initial gh-pages"
git push origin gh-pages

# 切回 main 分支
git checkout main

# 然后 quarto publish 就可以了
quarto publish gh-pages
```

或者更简单的方式，配置 GitHub Actions 自动发布，将 `.github/workflows/publish.yml` 推上去即可：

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
```

**经验教训**：
- 使用 GitHub Actions 自动发布比本地 `quarto publish` 更可靠
- GitHub Actions 会自动创建 `gh-pages` 分支（如果不存在的话）
- 确保 GitHub Pages 设置中 Source 选择 `gh-pages` 分支

---

### 2.15 端口冲突

**问题描述**：`quarto preview` 启动时报端口被占用，默认端口或之前使用的端口仍被旧进程占用。

**原因分析**：之前的预览服务器进程没有正常退出（比如 Claude Code 的终端被关闭但进程仍在后台运行）。

**解决方案**：指定不同端口，或杀死旧进程：

```bash
# 方法 1：使用不同端口
quarto preview --port 5558

# 方法 2：查找并杀死旧进程
lsof -ti:5556 | xargs kill -9
quarto preview --port 5556
```

最终在 `_quarto.yml` 中固定端口：

```yaml
project:
  preview:
    port: 5556
    browser: true
    watch-inputs: true
    navigate: true
```

**经验教训**：
- 在 `_quarto.yml` 中固定端口可以避免每次启动时需要指定
- 开发结束后记得终止预览进程
- `lsof -ti:PORT | xargs kill -9` 是快速释放端口的通用方法

---

## 3. 关键配置参考

### 3.1 _quarto.yml 完整配置

```yaml
project:
  type: website
  resources:
    - static/img/**
  preview:
    port: 5556
    browser: true
    watch-inputs: true
    navigate: true

execute:
  freeze: auto
  warning: false

website:
  title: "Zhang Jiaxing"
  favicon: static/img/favicon.drawio.svg
  site-url: https://zhangjx.com
  repo-url: https://github.com/zhangjx0101/zhangjx0101.github.io
  open-graph: true
  navbar:
    right:
      - text: About
        file: about/index.qmd
      - text: Research
        file: research/index.qmd
      - text: CV
        href: "#"
      - text: Blog
        file: blog/index.qmd
      - text: Software
        file: software/index.qmd
      - text: Talks
        file: talks/index.qmd
      - icon: globe
        text: "English"
        id: lang-switcher
        menu:
          - text: "English"
            href: /
          - text: "中文 (简体)"
            href: /zh/
  page-footer:
    left: |
      <span class="faux-block">{{< fa copyright >}} 2025 Zhang Jiaxing</span>
    center: |
      <span class="faux-block">[{{< fa brands github >}}]({{< var github-url >}})</span>
    right: |
      <span class="faux-block">Made with [Quarto](https://quarto.org/)</span>
      <span class="faux-block">View the source at [{{< fa brands github >}} GitHub]({{< var repo-url >}})</span>

format:
  html:
    theme:
      - static/html/custom.scss
    include-in-header:
      - text: |
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-regular.css">
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-bold.css">
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-light.css">
          <link rel="preconnect" href="https://fonts.googleapis.com">
          <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
          <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&display=swap">
    include-after-body: static/html/lang-switch.html

bibliography: references.bib
```

### 3.2 custom.scss 字体与颜色配置

```scss
/*-- scss:defaults --*/

// 英文字体 @import（SCSS 编译时引入）
@import url(https://fonts.googleapis.com/css2?family=Fraunces&display=swap);
@import url(https://fonts.googleapis.com/css2?family=Commissioner&display=swap);
@import url(https://fonts.googleapis.com/css2?family=Fira+Code&display=swap);
// 中文字体通过 _quarto.yml 的 include-in-header 加载

// ======== 颜色系统 ========
$color-main: #516db0 !default;   // 品牌主色（蓝色调）

$primary:   $color-main !default;  // 覆盖 Cosmo 的粉红色默认值
$secondary: $gray-700 !default;

// ======== 字体系统 ========
$font-family-zh: "LXGW WenKai" !default;           // 中文无衬线
$font-family-zh-serif: "Noto Serif SC" !default;    // 中文衬线（标题）
$font-family-base: "Commissioner", $font-family-zh !default;  // 正文字体栈
$font-family-sans-serif: $font-family-base !default;
$font-family-monospace: "Fira Code" !default;

$headings-font-family: "Fraunces", $font-family-zh-serif !default;  // 标题字体栈
$headings-font-weight: 600 !default;

// 链接
$link-color: $color-main !default;
$link-decoration: none !default;
```

字体栈设计思路：
- **正文**：Commissioner（英文）→ LXGW WenKai（中文）→ 系统回退
- **标题**：Fraunces（英文衬线）→ Noto Serif SC（中文衬线）→ 系统回退
- **代码**：Fira Code（等宽）

### 3.3 lang-switch.html 结构说明

该文件通过 `include-after-body` 注入到每个页面的 `</body>` 前，包含一个 `<script>` 标签：

```
功能模块：
1. URL 检测 —— 通过 window.location.pathname 判断 /zh 前缀
2. 导航翻译 —— navTextMap 字典映射英文→中文导航文字
3. 分类翻译 —— catTextMap 字典映射 sidebar 分类名
4. 链接重写 —— 中文页面所有导航链接添加 /zh 前缀
5. 下拉菜单 —— 更新语言选择器的显示文本和 active 状态
6. Footer 翻译 —— 字符串替换翻译 footer 文本
```

### 3.4 About 页面 Banner 方案

最终方案摒弃了 Quarto 的 `title-block-banner`，采用纯 CSS 方案：

```yaml
# about/index.qmd
---
pagetitle: "About – Zhang Jiaxing"
page-layout: full
title-block-style: none
---
```

```markdown
::: {.about-banner}
![](/static/img/banner.jpg)
:::
```

```scss
// custom.scss
.about-banner {
    margin: -1em -1em 2em -1em;
    width: 100vw;
    margin-left: calc(-50vw + 50%);

    img {
        width: 100%;
        max-height: 350px;
        object-fit: cover;
        object-position: center;
        display: block;
    }
}
```

### 3.5 中文版研究页面 EJS 翻译模板

中文版创建了独立的 EJS 模板 `list-research-zh.ejs`，在模板顶部定义翻译映射：

```javascript
<%
var statusLabel = {
  'Published': '已发表', 'R&R': '修改重投',
  'Writing': '撰写中', 'In progress': '进行中'
};
var catMap = {
  'Trade': '贸易', 'Labor': '劳动经济学',
  'Housing': '住房', 'Consumption': '消费',
  'FinTech': '金融科技', 'Development': '发展经济学'
};
var linkNameMap = {
  'Replication': '复现代码', 'Slides': '幻灯片'
};
%>
```

模板中使用映射进行翻译：

```html
<!-- 分类翻译 -->
<%= catMap[category] || category %>

<!-- 状态翻译 -->
<%= statusLabel[item['pub-status'].status] || item['pub-status'].status %>

<!-- 合作者格式（中文用顿号分隔） -->
合作者：
<% for (let i = 0; i < coauthors.length; i++) { %>
    <%= coauthors[i].name %><% if (i < coauthors.length - 1) { %>、<% } %>
<% } %>
```

---

## 4. Claude Code 使用优化指南

### 4.1 提问技巧

#### 一次说清完整需求，减少来回

**差**：
> "帮我改一下字体"

**好**：
> "把正文字体改为 Commissioner + LXGW WenKai 的组合，标题用 Fraunces + Noto Serif SC，代码用 Fira Code。中文字体通过 jsDelivr CDN 加载。"

一次性提供所有细节可以减少 2-3 轮对话，每轮对话都会消耗输入 token（因为要重新传递整个上下文）。

#### 给约束条件而非开放式提问

**差**：
> "帮我做一个好看的网站"

**好**：
> "参考 kazuyanagimoto.com 的布局和风格，使用蓝色调（#516db0），Cosmo 主题，左侧无 sidebar"

约束越明确，Claude Code 输出越接近期望，返工越少。

#### 批量合并相关需求

把以下三个请求合并为一个：
- "帮我加中文版研究页面"
- "帮我加中文版博客页面"
- "帮我加中文版软件页面"

合并为：
> "为 zh/ 目录下创建所有页面的中文对应版本（research、blog、software、talks、teaching），配置参照英文版但路径调整，listing 数据复用英文版。"

#### 提前准备好设计决策

在开始之前确定好：
- 字体方案（中英文分别用什么字体）
- 配色方案（品牌色、文字色、背景色）
- 页面结构（哪些页面、什么布局）
- 参考网站

这些决策如果在过程中频繁变更，会导致大量返工和 token 浪费。

### 4.2 Token 节省策略

#### 善用 /model 切换

| 任务类型 | 推荐模型 | 理由 |
|----------|----------|------|
| 架构设计、技术选型 | Opus | 需要深度理解和全局规划 |
| 复杂 bug 调试 | Opus | 需要分析多文件交互 |
| CSS/SCSS 调整 | Sonnet | 模式化修改，Sonnet 足够 |
| 复制粘贴类工作 | Sonnet | 重复性高，不需要深度思考 |
| 部署配置 | Sonnet | 步骤明确，按流程执行 |
| 文案翻译 | Sonnet | 直接替换，复杂度低 |

#### 适时开新会话

当对话历史超过一定长度时，每次请求的输入 token 会线性增长。建议在以下节点开新会话：
- 完成一个大阶段后（如：架构搭完 → 新会话做细节调整）
- 上下文中有大量无关的试错记录
- 对话已进行了 50+ 轮

新会话中用一句话描述当前状态即可恢复上下文：
> "当前项目是 Quarto 双语学术网站，已部署到 zhangjx.com，现在需要调整博客页面的列表样式。"

#### 简单修改自己动手

以下操作自己做比让 Claude Code 做更高效：
- 改一个颜色值
- 修正一个拼写错误
- 调整一个数字（如 padding、margin）
- 替换一张图片

Claude Code 每次执行都需要读文件 → 分析 → 修改 → 确认，对于简单改动来说过于重量级。

#### 准备好 CLAUDE.md

在项目根目录放一个 `CLAUDE.md` 文件，Claude Code 每次启动会自动读取。写入项目关键信息可以减少重复说明：

```markdown
# 项目信息
- 这是一个 Quarto 双语学术网站
- 英文页面在根目录，中文页面在 zh/ 目录
- SCSS 主题文件在 static/html/custom.scss
- 主色调 #516db0
- 中文字体：LXGW WenKai + Noto Serif SC
```

#### 避免反复试错式调试

**差的模式**：
> "改成红色" → 不好看 → "改成蓝色" → 太深了 → "改成浅蓝" → ...

**好的模式**：
> "我想要一个柔和的蓝色作为主色调，类似 #516db0 这样的。先只改 $color-main 变量，让我预览后再确定。"

先确定方向，一次到位，避免多次迭代。

### 4.3 工作流建议

#### 分阶段工作模型

```
阶段 1：架构搭建（使用 Opus）
├── 确定技术栈和参考网站
├── 创建项目结构和核心配置
├── 实现基本布局和导航
└── 预计 Token：~100K

阶段 2：内容填充与细节（使用 Sonnet）
├── 创建各页面内容
├── SCSS 样式微调
├── 中文版页面创建
└── 预计 Token：~150K

阶段 3：功能完善（Opus/Sonnet 混用）
├── 语言切换实现（Opus）
├── EJS 模板定制（Sonnet）
├── 字体和颜色调优（Sonnet）
└── 预计 Token：~100K

阶段 4：部署与收尾（Sonnet）
├── GitHub Pages 配置
├── CI/CD 设置
├── 域名绑定
└── 预计 Token：~50K
```

#### 本次 Token 消耗分析

本次项目在单一会话中完成了从零到部署的全过程，因为是在一个连续的 19 小时会话中完成，上下文不断增长导致后期每次请求的输入 token 很高。

**建议优化**：如果重新来过，可以将工作拆分为 3-4 个独立会话，总 token 消耗预计可减少 30-40%。

#### 哪些任务适合 Opus，哪些适合 Sonnet

**必须用 Opus 的场景**：
- 从零搭建项目架构（需要全局规划能力）
- 调试跨文件的复杂问题（如 Bootstrap 变量链问题）
- 设计语言切换方案（涉及 JS/HTML/SCSS/YAML 多文件协调）

**Sonnet 足够好的场景**：
- 创建中文版页面（参照英文版模式化操作）
- 修改颜色、字号等样式参数
- 添加新的 EJS 翻译映射
- 配置 CI/CD workflow
- 修复简单 bug

---

## 5. Quarto 学术网站搭建清单

基于本次经验总结的完整清单，适用于任何人从零搭建类似网站：

### 5.1 前期准备

- [ ] 确定网站结构（哪些页面）
- [ ] 选择参考网站风格
- [ ] 确定配色方案（主色、辅色、文字色、背景色）
- [ ] 确定字体方案（英文正文、英文标题、中文正文、中文标题、代码）
- [ ] 准备头像照片和 banner 图片
- [ ] 确定域名（可选）
- [ ] 安装 Quarto CLI

### 5.2 项目初始化

- [ ] 创建 GitHub 仓库
- [ ] 创建 `_quarto.yml`（项目类型、网站标题、导航栏）
- [ ] 创建 `.gitignore`（忽略 `_site/`、`.quarto/`、`_freeze/`）
- [ ] 创建 `_variables.yml`（全局变量：URL、邮箱等）
- [ ] 安装 Quarto 扩展：
  ```bash
  quarto add quarto-ext/fontawesome
  quarto add schochastics/academicons
  quarto add mcanouil/iconify
  ```

### 5.3 样式配置

- [ ] 创建 SCSS 主题文件
- [ ] 配置颜色变量（**务必检查 $primary 的默认值**）
- [ ] 配置字体变量（**务必设置 $font-family-base**）
- [ ] 通过 `include-in-header` 加载中文 Web 字体（**不要用 @import**）
- [ ] 加载字体的所有需要的字重（regular + bold + light）
- [ ] 配置 `project.resources` 确保图片被复制

### 5.4 页面创建

- [ ] 首页（index.qmd）—— 使用 about template 或自定义
- [ ] About 详情页（about/index.qmd）—— banner + 简介
- [ ] Research 列表页 + 各项目详情页
- [ ] Blog 列表页 + 博客文章
- [ ] 其他页面（CV、Software、Talks、Teaching）

### 5.5 双语支持（如需要）

- [ ] 创建 `zh/` 目录结构，镜像英文页面
- [ ] 每个中文页面添加 `lang: zh-Hans`
- [ ] 中文 listing 的 `contents` 路径指向英文数据源
- [ ] 创建中文版 EJS 模板（翻译映射表）
- [ ] 中文页面的 `template` 路径使用 `../../` 前缀
- [ ] 中文目录复制 `_metadata.yml`
- [ ] 实现语言切换下拉菜单
- [ ] 实现 JS 导航翻译和路径重写
- [ ] 实现 JS footer 翻译

### 5.6 部署

- [ ] 创建 `.github/workflows/publish.yml`
- [ ] 推送代码到 GitHub
- [ ] 确认 GitHub Actions 运行成功
- [ ] GitHub 仓库 Settings → Pages → Source 选择 gh-pages
- [ ] 配置自定义域名（CNAME 记录）
- [ ] 在仓库根目录创建 `CNAME` 文件（或在 GitHub Settings 中设置）

### 5.7 发布前检查

- [ ] 清除缓存后完整构建：`rm -rf _site .quarto _freeze && quarto render`
- [ ] 检查 `_site/` 中的图片资源是否完整
- [ ] 检查中文页面的所有导航链接是否正确跳转
- [ ] 检查语言切换在所有页面上是否正常工作
- [ ] 检查 footer 在中英文页面上是否正确显示
- [ ] 检查字体加粗/斜体在中文内容中是否正常
- [ ] 检查移动端响应式布局
- [ ] 在浏览器 DevTools 中检查是否有 404 资源
- [ ] 确认 `<title>` 标签在各页面正确显示（`pagetitle` vs `title`）

---

## 附录：常用命令速查

```bash
# 开发预览
rm -rf _site .quarto _freeze && quarto preview --port 5556

# 完整构建
rm -rf _site .quarto _freeze && quarto render

# 本地发布到 gh-pages
quarto publish gh-pages

# 检查端口占用
lsof -ti:5556

# 杀死端口占用进程
lsof -ti:5556 | xargs kill -9

# 安装 Quarto 扩展
quarto add quarto-ext/fontawesome

# GitHub CLI 登录
gh auth login

# 查看 GitHub Pages 部署状态
gh run list --workflow=publish.yml
```

---

*本文档生成于 2026-02-18，基于使用 Claude Code (Claude Opus 4.6) 搭建 Quarto 学术网站的完整会话记录。*
