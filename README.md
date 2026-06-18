# webppt

各类 Web PPT / 静态展示页面的工程集合，通过 Git 推送实现静态托管自动部署。

## 目录结构

```
webppt/
├── index.html                          # 门户首页，自动作为部署根页面，按分类列出所有 deck
├── decks/                              # 按「分类 / deck」两级组织
│   └── vibe-coding/                    # 分类（大类）
│       └── dispatch-overview/          # 一个独立展示工程
│           └── index.html              # AI 工具体系 · 调度全景
├── .gitignore
└── README.md
```

- **新增一张展示页**：在对应分类下新建 `decks/<分类>/<deck>/index.html`，
  线上路径为 `https://<域名>/decks/<分类>/<deck>/`，再到门户 `index.html` 加一张卡片。
- **新增一个分类**：在 `decks/` 下开新目录，门户里加一个 `<h2 class="cat">` + 一个 `.grid`。
- 纯静态、无构建：每个 deck 就是一个独立 HTML，互不干扰。

## 部署（Git 驱动，提交即上线）

推荐 **Cloudflare Pages**（纯静态最优雅）：

1. 把本仓库推到 GitHub
2. Cloudflare Dashboard → Pages → 连接该 GitHub 仓库
3. 构建配置：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`（仓库根目录即站点根）
4. 之后每次 `git push`，Cloudflare 自动构建 + 全球 CDN + HTTPS + 自定义域名

> 也可用 GitHub Pages：Settings → Pages → Source 选 `main` 分支 `/ (root)`。

## 本地预览

```bash
# 任意静态服务器，例如：
npx serve .
# 或
python -m http.server 8080
```
