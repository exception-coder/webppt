# webppt

各类 Web PPT / 静态展示页面的工程集合，通过 Git 推送实现静态托管自动部署。

## 目录结构

```
webppt/
├── index.html          # 门户首页，自动作为部署根页面，列出所有 deck
├── decks/              # 每个子目录是一个独立的展示工程
│   └── hello-deck/     # 示例：纯 HTML/CSS/JS 单页
│       └── index.html
├── .gitignore
└── README.md
```

新增一个展示页：在 `decks/` 下新建目录放 `index.html` 即可，
线上访问路径为 `https://<域名>/decks/<目录名>/`。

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
