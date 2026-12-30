# Hugh · 个人空间

纯静态个人主页（零外部依赖，国内直连友好），基于 GitHub 托管 + Cloudflare Pages 自动部署。

## 文件说明

- `index.html`：网站主入口（源自 `Hugh_综合版_细修.html`）
- `404.html`：访问无效路径时自动回跳首页
- `_headers`：Cloudflare Pages 缓存与安全响应头

## 日常更新方式

直接替换本仓库中的 `index.html` 并提交到 `main` 分支，Cloudflare Pages 会在 1 分钟内自动重新部署。

## 更换域名方式

在 Cloudflare Pages 项目 → **Custom domains（自定义域）** 中新增新域名并移除旧域名，无需修改任何网页代码。
