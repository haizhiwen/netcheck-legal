# NetCheck 法律文档项目

本目录是独立的静态网站项目，用于托管 NetCheck（网络测速器）的**隐私政策**与**用户协议**，可直接作为 App Store Connect 中"隐私政策 URL"的托管地址。

## 文件说明

| 文件 | 用途 |
|------|------|
| `index.html` | 部署入口页面，含中英文隐私政策与用户协议，支持标签切换与打印 |
| `privacy-policy.zh-Hans.md` | 中文隐私政策源文件 |
| `privacy-policy.en.md` | 英文隐私政策源文件 |
| `terms-of-service.zh-Hans.md` | 中文用户协议源文件 |
| `terms-of-service.en.md` | 英文用户协议源文件 |

## 当前状态

- 页面默认打开**英文隐私政策**，顶部标签可切换中英文隐私政策与用户协议。
- 开发者/公司名称：**Curvature Engine International Limited**（已写入页脚与用户协议）。
- 联系方式：邮箱 `qlyqguoji.service@gmail.com`，电话 `+852 57630643`。
- 生效日期：2026 年 12 月 3 日；更新日期：2026 年 12 月 9 日。
- 隐私政策已包含 **Our Privacy Commitments** 章节（不接入三方 SDK、不在服务端存储用户数据、不追踪、无敏感权限等），用户协议已包含独立的「数据与隐私 / Data & Privacy」条款。此处为唯一权威版本，请勿另建重复文档。

修改日期信息或公司信息时，请同步更新 `index.html` 与四个 Markdown 文件。

## 部署到 GitHub Pages（推荐）

1. 在 GitHub 新建一个仓库，例如 `netcheck-legal`（可为私有仓库，Pages 需 Public）。
2. 将本目录所有文件上传到仓库根目录。
3. 进入仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
4. 等待部署完成，地址为：`https://haizhiwen.github.io/netcheck-legal/`。
5. 将该地址填入 App Store Connect → App 信息 → **隐私政策 URL**。

其他静态托管服务（Vercel、Cloudflare Pages、Netlify 等）同样可直接托管本目录，无需构建步骤。

## 本地预览

```bash
cd LegalSite
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000` 即可预览，点击页面顶部标签切换四种文档。

## 重要提示

- 隐私政策 URL 必须**公开可访问且无需登录**，审核员会实际打开验证。
- 本文档内容与 App 内置功能保持一致：无账号、无后端、不收集数据、测速使用 Cloudflare 公开端点、端口检测仅固定 4 个端口。
- 若 App 功能或数据处理方式发生变化，请同步更新本文档。
