# Suzaku Creative — Vercel Deploy Package

这是一个已清理并整理好的纯静态可部署版本（无需构建步骤 / No build step required），可直接部署到 **Vercel**。

## 目录结构
- `index.html`：主页面（已移除 ChatGPT Sites 编辑器悬浮组件、Cloudflare 验证脚本及浏览器扩展残留，所有链接与资源路径均已修复为根目录相对路径）
- `vercel.json`：SPA 路由重写配置，确保直接访问或刷新 `/about`、`/work`、`/work/project-01`、`/contact`、`/mobius-model-studio` 时不会出现 404
- `hero.png`、`logo_white.webp`：首页主视觉与 Logo
- `work/project-01` ~ `project-10`：各项目预览图及 `project-01` 的占位图（可直接用你的实际作品图片替换）

## 部署到 Vercel 的两种方法

### 方法 1：Vercel CLI 一键部署（最快）
1. 解压本压缩包，进入文件夹。
2. 终端运行：
   ```bash
   npx vercel --prod
   ```
3. 按提示登录并一路回车确认即可上线。

### 方法 2：GitHub + Vercel 自动部署（推荐，方便后续改图改文案）
1. 在 GitHub 新建一个仓库，把解压后的所有文件上传到仓库根目录。
2. 登录 [vercel.com](https://vercel.com)，点击 **Add New → Project**，导入该 GitHub 仓库。
3. **Framework Preset** 选择 `Other`（Build Command 和 Output Directory 全部留空）。
4. 点击 **Deploy** 即可完成部署；之后在 Vercel 项目设置中可随时绑定自定义域名。
