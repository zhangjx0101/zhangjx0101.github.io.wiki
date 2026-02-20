# macOS 日常使用指南

> 网站已搭建并部署完成后，日常如何修改内容、预览、发布的完整操作手册。

---

## 前置条件

确保以下工具已安装并可用：

```bash
# 检查 Quarto
quarto --version

# 检查 Git
git --version

# 检查 GitHub CLI
gh auth status
```

如果任何一项未安装，参考 [[安装常见问题|installation-troubleshooting]]。

---

## 一、项目目录说明

打开终端，进入项目目录：

```bash
cd ~/zhangjx0101.github.io
```

关键目录和文件：

```
.
├── _quarto.yml          # 全局配置（导航栏、页脚、主题等）
├── index.qmd            # 英文首页
├── zh/index.qmd         # 中文首页
├── about/index.qmd      # 英文 About
├── zh/about/index.qmd   # 中文 About
├── research/             # 研究项目
│   ├── index.qmd        # 研究列表页
│   └── <项目名>/index.qmd  # 各研究项目详情
├── blog/                 # 博客
│   ├── index.qmd        # 博客列表页
│   └── 2026/<文章名>/index.qmd  # 博客文章
├── software/index.qmd   # 软件页
├── talks/index.qmd      # 演讲页
├── static/
│   ├── html/custom.scss  # 自定义样式
│   ├── html/lang-switch.html  # 语言切换脚本
│   └── img/              # 图片资源
└── _site/                # 构建输出（不要手动修改）
```

---

## 二、本地预览

### 启动预览服务器

```bash
quarto preview
```

浏览器会自动打开 `http://localhost:5556`（端口可能不同），修改文件后页面会自动刷新。

### 如果页面没有更新

清除缓存后重新预览：

```bash
rm -rf _site .quarto _freeze
quarto preview
```

> **建议**：设置终端快捷命令，在 `~/.zshrc` 中添加：
> ```bash
> alias qclean='rm -rf _site .quarto _freeze'
> alias qpreview='qclean && quarto preview'
> ```
> 之后只需输入 `qpreview` 即可。

### 停止预览

在终端按 `Ctrl + C`。

---

## 三、常见修改操作

### 3.1 修改个人信息

**首页简介**：

```bash
# 英文版
open -a "Visual Studio Code" index.qmd
# 或用其他编辑器
nano index.qmd

# 中文版
open -a "Visual Studio Code" zh/index.qmd
```

修改 `title`、`subtitle`、正文内容等，保存后预览会自动刷新。

**About 页面**：

```bash
# 英文版
open -a "Visual Studio Code" about/index.qmd
# 中文版
open -a "Visual Studio Code" zh/about/index.qmd
```

**全局变量**（邮箱、GitHub 地址等）：

```bash
open -a "Visual Studio Code" _variables.yml
```

---

### 3.2 添加新的研究论文

**第一步**：创建论文目录

```bash
mkdir -p research/my-new-paper
```

**第二步**：创建论文页面

创建 `research/my-new-paper/index.qmd`，参考以下模板：

```yaml
---
title: "论文标题"
subtitle: "副标题（可选）"
date: 2026-03-01
image: /static/img/research/placeholder.svg
authors:
  - name: Your Name
    url: "{{< var website-url >}}"
    affiliation: Your University
  - name: "Coauthor Name"
    url: https://coauthor-website.com
categories:
  - Trade
  - Labor
status: working-papers        # 可选：published / working-papers / work-in-progress
research-abstract: >-
  这里写论文摘要。
pub-info:
  links:
    - name: PDF
      url: "https://example.com/paper.pdf"
      icon: fa-solid fa-file-pdf
    - name: Slides
      url: "https://example.com/slides.pdf"
      icon: fa-solid fa-file-powerpoint
pub-status:
  status: Writing              # 显示标签：Published / R&R / Writing / In progress
  class: wp                    # 样式类：published / wp / wip
  icon: fa-solid fa-pencil     # 图标
---

## Abstract

{{< meta research-abstract >}}

## BibTeX citation

```bibtex
@unpublished{author2026title,
  title = {论文标题},
  author = {Author, Name},
  year = {2026},
  note = {Working paper}
}
```
```

**status 字段说明**：

| 值 | 含义 | 在页面中的分组 |
|----|------|---------------|
| `published` | 已发表 | "已发表论文" 分组 |
| `working-papers` | 工作论文 | "工作论文" 分组 |
| `work-in-progress` | 进行中 | "进行中的研究" 分组 |

**pub-status 标签说明**：

| status | class | icon | 效果 |
|--------|-------|------|------|
| Published | published | fa-solid fa-check | 绿色 ✓ 已发表 |
| R&R | wp | fa-solid fa-glasses | 蓝色 👓 修改重投 |
| Writing | wp | fa-solid fa-pencil | 蓝色 ✏ 撰写中 |
| In progress | wip | fa-solid fa-seedling | 橙色 🌱 进行中 |

**第三步**：如果论文不想展示详情页，添加 `hide-detail: true`

```yaml
hide-detail: true
```

这样在研究列表中标题不会带链接。

---

### 3.3 添加博客文章

**第一步**：创建文章目录

```bash
mkdir -p blog/2026/my-first-post
```

**第二步**：创建文章文件

创建 `blog/2026/my-first-post/index.qmd`：

```yaml
---
title: "文章标题"
description: "文章简介，会显示在列表页"
date: 2026-03-01
categories:
  - Stata
  - Data Analysis
image: thumbnail.png
---

正文内容，支持 Markdown 语法。

## 代码示例

```stata
reg y x1 x2, robust
```

## 插入图片

![图片说明](image.png)
```

**第三步**：如果有图片，放在同一目录下

```
blog/2026/my-first-post/
├── index.qmd
├── thumbnail.png      # 列表缩略图
└── image.png          # 正文中引用的图片
```

---

### 3.4 修改导航栏

编辑 `_quarto.yml` 中的 `navbar` 部分：

```yaml
website:
  navbar:
    right:
      - text: About
        file: about/index.qmd
      - text: Research
        file: research/index.qmd
      # 添加新页面：
      - text: New Page
        file: new-page/index.qmd
      # 外部链接：
      - text: CV
        href: "https://example.com/cv.pdf"
```

> 注意：中文版导航栏的翻译在 `static/html/lang-switch.html` 的 `navTextMap` 中，添加新页面后记得同步更新。

---

### 3.5 修改样式

编辑 `static/html/custom.scss`：

**改主题色**：

```scss
$color-main: #516db0 !default;  // 改成你想要的颜色
```

**改字体**：

```scss
$font-family-zh: "LXGW WenKai" !default;           // 中文正文
$font-family-zh-serif: "Noto Serif SC" !default;    // 中文标题
$font-family-base: "Commissioner", $font-family-zh !default;  // 英文正文 + 中文回退
$headings-font-family: "Fraunces", $font-family-zh-serif !default;  // 标题
```

修改 SCSS 后必须清除缓存才能生效：

```bash
rm -rf _site .quarto _freeze
quarto preview
```

---

### 3.6 更换图片

**头像**：替换 `static/img/profile.jpg`

**About 页面 Banner**：替换 `static/img/banner.jpg`

**研究项目缩略图**：替换各项目目录下的图片，或修改 `index.qmd` 中的 `image` 字段

建议图片规格：
- 头像：正方形，至少 400×400px
- Banner：横幅，建议 1600×400px 以上
- 缩略图：建议 800×500px

---

## 四、发布更新

### 4.1 快速发布（推荐）

修改完内容并在本地预览确认后，一条命令发布：

```bash
quarto publish gh-pages --no-prompt
```

这会自动渲染网站并推送到 `gh-pages` 分支，GitHub Pages 会在几分钟内更新。

### 4.2 同时保存源码到 main 分支

如果你想把修改记录也保存到 Git：

```bash
# 1. 查看修改了哪些文件
git status

# 2. 添加修改的文件
git add research/my-new-paper/index.qmd
git add blog/2026/my-first-post/index.qmd
# 或者添加所有修改（注意不要提交敏感文件）
git add -A

# 3. 提交
git commit -m "Add new research paper and blog post"

# 4. 推送源码
git push origin main

# 5. 发布网站
quarto publish gh-pages --no-prompt
```

### 4.3 完整的日常工作流

```
1. 打开终端，cd 到项目目录
2. quarto preview            # 启动本地预览
3. 在编辑器中修改文件        # VS Code / 任何文本编辑器
4. 浏览器中检查效果          # 自动刷新
5. Ctrl+C 停止预览
6. git add → git commit → git push origin main   # 保存源码
7. quarto publish gh-pages --no-prompt            # 发布网站
```

---

## 五、中英文同步维护

### 页面对应关系

| 英文页面 | 中文页面 |
|----------|----------|
| `index.qmd` | `zh/index.qmd` |
| `about/index.qmd` | `zh/about/index.qmd` |
| `research/index.qmd` | `zh/research/index.qmd` |
| `blog/index.qmd` | `zh/blog/index.qmd` |
| `software/index.qmd` | `zh/software/index.qmd` |
| `talks/index.qmd` | `zh/talks/index.qmd` |

### 需要同步的内容

修改英文页面后，记得同步修改中文页面。以下是常见需要同步的场景：

1. **添加研究论文**：研究数据在 `research/` 下统一管理，中英文列表页共享数据源，但中文模板（`list-research-zh.ejs`）中的翻译映射需要更新
2. **修改导航栏**：`_quarto.yml` 中的导航栏是英文的，中文翻译在 `lang-switch.html` 的 `navTextMap` 中
3. **修改 About 页面**：英文和中文 About 是独立的 `.qmd` 文件，需要分别修改
4. **修改首页**：英文和中文首页也是独立文件

### 添加新的研究分类

如果你添加了新的研究分类（如 `Health`），需要在三个地方更新翻译：

**1. `static/html/list-research-zh.ejs`**：

```javascript
var catMap = {
  // ... 现有分类
  'Health': '健康经济学'    // 添加新分类
};
```

**2. `static/html/lang-switch.html`**：

```javascript
var catTextMap = {
  // ... 现有分类
  'Health': '健康经济学'    // 添加新分类
};
```

**3. 中文研究列表页的侧边栏**：会自动从数据中读取，无需额外配置。

---

## 六、常用终端命令速查

| 操作 | 命令 |
|------|------|
| 进入项目目录 | `cd ~/zhangjx0101.github.io` |
| 本地预览 | `quarto preview` |
| 清除缓存并预览 | `rm -rf _site .quarto _freeze && quarto preview` |
| 停止预览 | `Ctrl + C` |
| 构建网站（不预览） | `quarto render` |
| 发布到线上 | `quarto publish gh-pages --no-prompt` |
| 查看 Git 状态 | `git status` |
| 添加所有修改 | `git add -A` |
| 提交修改 | `git commit -m "描述"` |
| 推送源码 | `git push origin main` |
| 查看修改差异 | `git diff` |
| 撤销未提交的修改 | `git checkout -- <文件名>` |

---

## 七、使用 Claude Code 辅助维护

如果遇到问题或需要批量修改，可以启动 Claude Code：

```bash
cd ~/zhangjx0101.github.io
claude
```

### 高效使用建议

**适合用 Claude Code 的场景**：
- 批量修改多个文件（如更新所有论文的作者信息）
- 调试构建错误
- 修改 SCSS 样式（涉及变量链、Bootstrap 覆盖等）
- 添加新功能（如新的 EJS 模板）

**不需要用 Claude Code 的场景**：
- 改一两行文字（直接用编辑器）
- 运行 `quarto preview` / `quarto publish`（直接在终端）
- 替换图片（直接覆盖文件）

### 模型选择

```
/model sonnet    # 简单修改、部署、文案翻译
/model opus      # 复杂调试、架构变更、新功能开发
```

---

## 八、常见问题

### 预览时端口被占用

```
ERROR: Port 5556 is already in use
```

方法一：指定其他端口

```bash
quarto preview --port 5560
```

方法二：关闭占用端口的进程

```bash
lsof -i :5556 | grep LISTEN
# 找到 PID 后
kill <PID>
```

### 修改 SCSS 后样式不生效

一定要清除缓存：

```bash
rm -rf _site .quarto _freeze
quarto preview
```

### 中文字体显示不正确

检查网络是否能访问 CDN：

```bash
curl -I https://cdn.jsdelivr.net/npm/lxgw-wenkai-webfont@latest/lxgwwenkai-regular.css
```

如果返回 200 说明 CDN 可用，可能是浏览器缓存问题，按 `Cmd + Shift + R` 强制刷新。

### quarto publish 失败

```bash
# 确认 GitHub 认证有效
gh auth status

# 如果过期，重新登录
gh auth login

# 重新发布
quarto publish gh-pages --no-prompt
```

### 图片不显示

确认 `_quarto.yml` 中有：

```yaml
project:
  resources:
    - static/img/**
```

然后清除缓存重新构建。
