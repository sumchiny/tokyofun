# Japan life · 静态相册（Decap CMS）

**功能**
- 首页瀑布流/网格相册；点击大图预览；
- `/admin` 后台可直接上传图片、编辑标题/日期/说明；
- 免费部署到 Netlify，支持登录（Identity + Git Gateway）。

## 快速部署（Netlify）
1. 在 GitHub 新建仓库，把本项目文件上传，默认分支为 `main`。
2. 登录 Netlify → New site from Git → 选择该仓库；Build 命令留空，Publish directory 填 `/`。
3. 部署完成后：Site settings → **Identity** → Enable；Registration 选 *Invite only*；
4. Identity → **Services** → Enable **Git Gateway**（授权 GitHub）。
5. Identity → **Invite users** 给你自己的邮箱，接受邀请并设置密码。
6. 打开 `https://你的域名/admin` 登录后台，开始上传。

## 结构
- `index.html`：读取 `data/gallery.json` 渲染相册；
- `data/gallery.json`：相册数据源；
- `images/`：上传图片目录（CMS 会把图放这里）；
- `admin/`：Decap CMS 后台入口与配置；

## Cloudflare Pages
如需 Cloudflare，请把 `admin/config.yml` 的 `backend` 切到 `github`，并配置 OAuth。流程较长，建议先用 Netlify；若确需 Cloudflare，我可以提供替换配置与步骤。

© 2025 Japan life
