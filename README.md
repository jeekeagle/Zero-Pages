# Zero-Pages

> 一个关于 Agent 时代的个人博客 —— 记录观察、笔记与判断。

不是一本书,不是 newsletter,也不是教程。
是一摞会被反复翻的页面。

🔗 在线访问:https://<your-username>.github.io/Zero-Pages/

## 写什么

- **观察** —— Agent 世界在发生什么,我看到的版本
- **笔记** —— 记技术细节与踩坑经验
- **判断** —— 关于"接下来会怎样"我赌什么、不赌什么

带时间戳,不装客观,定期打脸。

## 项目结构

```
Zero-Pages/
├── index.html              # 首页(Hero + 最新文章 + 主题 + 引言)
├── about.html              # 关于页
├── archive.html            # 归档页(所有文章按时间倒序)
├── feed.xml                # RSS 订阅
├── assets/
│   ├── css/style.css       # 视觉系统(浅色/暗黑)
│   └── js/main.js          # 主题切换、滚动行为
├── img/
│   ├── logo.svg
│   └── favicon.svg
├── pages/                  # 博客文章(每篇一个 HTML)
│   ├── when-models-think.html
│   ├── skill-economy.html
│   ├── prompt-as-program.html
│   ├── agent-topology.html
│   ├── from-tool-to-colleague.html
│   └── notes-on-rag.html
└── README.md
```

## 技术栈

- 纯静态 HTML + CSS + 极少量 JS,**无构建步骤**
- GitHub Pages 直接托管
- 浅色/暗黑模式(默认跟随系统,可记忆)
- 响应式(从手机到 4K)
- 零依赖、零追踪

## 本地预览

任意 HTTP 服务器即可:

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server -p 8000

# 然后访问 http://localhost:8000
```

## 部署到 GitHub Pages

### 一次性配置

1. 在 GitHub 上创建仓库 `Zero-Pages`(公开)
2. 把本目录的所有文件 push 上去

```bash
cd Zero-Pages
git init
git add .
git commit -m "init: 站点初始版本"
git branch -M main
git remote add origin https://github.com/<your-username>/Zero-Pages.git
git push -u origin main
```

3. 在 GitHub 仓库页 → **Settings** → **Pages**
4. Source 选 **Deploy from a branch**
5. Branch 选 `main`,目录 `/ (root)`,保存
6. 等待 1-2 分钟,访问 `https://<your-username>.github.io/Zero-Pages/`

### 后续写作流程

1. 在 `pages/` 下新建 HTML,复制已有文章的 `<article class="article">` 块
2. 在 `index.html` 的「最近写下的」区域加一张卡片
3. 在 `archive.html` 加一行
4. `git add . && git commit -m "new: 标题" && git push`
5. 一两分钟后自动上线

## 如何写一篇新文章

最小骨架(去掉 CSS 链接)大致这样:

```html
<article class="article">
  <header class="article__header">
    <div class="article__eyebrow">观察 · 主题</div>
    <h1 class="article__title">标题</h1>
    <div class="article__meta">
      <time>2026-06-22</time>
      <span>·</span>
      <span>约 X 分钟读完</span>
      <span>·</span>
      <span class="card__tag">标签</span>
    </div>
  </header>

  <div class="article__body">
    <!-- 在这里写正文 -->
  </div>

  <footer class="article__footer">
    <a href="上一篇.html">← 上一篇:...</a>
    <a href="下一篇.html">下一篇:... →</a>
  </footer>
</article>
```

`article__body` 里可以用 `<h2>`、`<h3>`、`<p>`、`<ul>`、`<ol>`、`<blockquote>`、`<pre><code>`。

## 设计原则

- 视觉上复刻 [Zero-Skills-Hub](https://jeekeagle.github.io/Zero-Skills-Hub/) 的现代科技感
- 主色:深蓝(`#2563eb` / `#5fa3d8`)+ 暖金(`#c89732`)
- 字体:系统字体栈(中英文皆佳)
- 暖白纸张感的浅色 / 深炭质感的暗色
- 装饰:六边形 + 网络图(都来自原站)

## 许可

内容部分采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) —— 署名即可,标不标出处都行。

代码部分采用 MIT License。

—— Zero · 2026
