# 银星的博客

站点：https://blog.ailucat.top

主题是 [Shirone](https://github.com/LyraVoid/Shirone)，以 npm 包 `shirones` 安装。推送到 `main` 后，GitHub Actions 会自动构建并把静态文件发布到服务器。

第一次启用自动发布：在 GitHub 仓库网页上新建 `.github/workflows/deploy.yml`，把本仓库 `docs/github-actions-deploy.yml` 的内容完整粘贴进去，提交到 `main`。当前命令行凭证没有 `workflow` 权限，不能直接创建工作流文件。启用后，再推送到 `main` 就会自动发布。

## 发布一篇新文章

npm 包模式没有 `pnpm new-post` 命令，直接在仓库里新建 Markdown 即可。

1. 在 `shirones/content/posts/` 下新建一个 `.md` 或 `.mdx` 文件（可以参考同目录里的示例文章）。
2. 写好标题等 frontmatter 和正文。
3. 提交并推送到 `main`：

```bash
git add shirones/content/posts/
git commit -m "Add a new post"
git push origin main
```

推送后打开仓库的 Actions 页面，等 Deploy 工作流变成绿色，过一会儿访问 https://blog.ailucat.top 就能看到新文章。

本地预览（需要 Node.js 26.13 和仓库锁定的 pnpm 版本）：

```bash
pnpm install
pnpm dev          # http://localhost:4321
```

## 常用目录

| 路径 | 说明 |
| --- | --- |
| `shirones/content/posts/` | 文章 |
| `shirones/content/moments/` | 瞬间 |
| `shirones/config/` | 站点标题、语言、主题色等配置 |
| `shirones/config/profileConfig.ts` | 博主名称和社交链接 |
| `public/` | 静态资源 |

## 更新主题

```bash
pnpm add shirones@latest
npx shirones init            # 只检查差异，不改文件
npx shirones init --update   # 补齐缺失文件，不覆盖已有内容
git add -A && git commit -m "Upgrade shirones" && git push
```
