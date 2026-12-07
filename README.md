# 文档上传器（ycwb-doc-uploader）

一个**纯前端、单文件、零依赖**的网页应用：把本地文档拖进浏览器，即可直接上传到 GitHub 仓库指定文件夹，并生成可复制的文件链接。

默认上传目标：`CodingGeoff/ycwb-word-formatter` 仓库的 `raw (source text)` 文件夹（可在页面中随时修改）。

![status](https://img.shields.io/badge/size-%3C20MB-brightgreen) ![status](https://img.shields.io/badge/cost-%E5%85%8D%E8%B4%B9-blue) ![status](https://img.shields.io/badge/deps-0-orange)

## 功能特点

- **任意格式**：docx / doc / pdf / srt / txt / zip / 图片……不校验扩展名，任何文件都能传。
- **大小限制**：单个文件 ≤ 20MB（超出会提示并从队列剔除）。
- **不限次数**：文件直接通过 GitHub Contents API 写入仓库，没有中转服务器，不经过任何第三方服务，没有次数/流量限制。
- **多文件与进度**：支持拖拽、多选、并发 2 路上传、逐文件进度与错误提示。
- **自动避让重名**：目标文件夹已有同名文件时，自动追加随机后缀，绝不覆盖旧文件。
- **自动建文件夹**：目标文件夹不存在时会自动创建，无需手工在 GitHub 上新建。
- **一键复制链接**：上传完成后直接生成 raw 链接（raw.githubusercontent.com）与 GitHub 页面链接。
- **连接验证**：内置「验证连接」，检查 Token 有效性、仓库权限、写入权限、分支与文件夹是否存在。
- **配置可改**：仓库所有者 / 仓库名 / 分支 / 目标文件夹 / Token 均可在页面中修改并保存在本机浏览器。

## 使用方式

### 方式一：本地运行（最省事，自动记住 Token）

1. 下载本目录中的 `index_local.html`，双击用 Chrome / Edge / Safari 打开即可使用（此版本已预置 Token，无需再填）。
2. 该文件内嵌了 Token，**不要上传、分享或提交到任何仓库**（`.gitignore` 已将其排除）。

> 说明：普通删掉 `index.html` 中的 Token 后，浏览器会把它保存在本地 `localStorage`，下次打开免填写；换浏览器或换设备才需要重新粘贴一次。

### 方式二：GitHub Pages（在线访问）

推送本仓库后，在 **Settings → Pages** 选择 `Deploy from a branch` → 分支 `main`、目录 `/docs`（已预配置）。部署完成后访问：

```
https://codinggeoff.github.io/ycwb-doc-uploader/
```

> 公开的 Pages 版本**不包含任何 Token**（GitHub 的 secret scanning 会自动吊销泄露在公开仓库中的 Token，且公开 Token 等于把仓库写权限交给全互联网）。首次打开时粘贴一次自己的 Token，勾选「保存」后本机浏览器会记住。
>
> 为保护 Token 与操作安全，Pages 站点已加入 `<meta name="robots" content="noindex">`，不会被搜索引擎收录。

### 方式三：本机起一个静态服务

```bash
cd ycwb-doc-uploader
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 目录结构

```
.
├── index.html          # 主应用（单文件，无 Token，可直接部署或本地打开）
├── index_local.html    # 本地专用版（已内嵌 Token，被 .gitignore 排除，不会推送）
├── docs/
│   └── index.html      # GitHub Pages 站点版本（默认目标文件夹为 raw (source text)）
├── .gitignore
└── README.md
```

## 配置说明

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 所有者 | `CodingGeoff` | 目标仓库的所有者 |
| 仓库名 | `ycwb-word-formatter` | 目标仓库 |
| 分支 | `main` | 上传提交到的分支 |
| 目标文件夹 | `raw (source text)` | 支持子路径，如 `raw/sub`；不存在时自动创建 |
| Token | —— | GitHub Token，需具备目标仓库 Contents 读写权限 |

### Token 权限要求

- **Fine-grained Token（推荐）**：`Repository access` 仅勾选目标仓库 → `Contents: Read and write`。
  创建入口：<https://github.com/settings/personal-access-tokens/new>
- **Classic Token**：勾选 `repo` 权限即可。

### 关于 20MB 与「无限次」

- GitHub 单文件硬上限为 100MB（浏览器直传约 95MB 内可用），本应用保守限制在 20MB；一次提交的上传体上限约 25MB，20MB 文件经 Base64 编码后约 27MB，因此建议按 20MB 使用，接近上限时已做错误提示。
- 每次上传 = 一次独立 commit，无任何次数限制；仓库仓库建议定期清理 `raw` 历史以控制体积（GitHub 对免费账号的仓库容量没有硬性限制，但单文件 >50MB 会给出警告）。

## ⚠️ 重要：私有仓库的 raw 链接

`CodingGeoff/ycwb-word-formatter` 目前是**私有仓库**。文件上传会成功，但生成的
`https://raw.githubusercontent.com/...` 链接**只有该仓库的协作者（登录 GitHub 后）才能打开**，其他人访问会返回 404。

应用会优先使用 GitHub 返回的带临时令牌的链接（`?token=…`），对仓库所有者立即可打开、可随时点「刷新链接」重新获取；令牌过期后链接失效。若需长期稳定分享，请任选其一：

1. 将该仓库改为 Public（Settings → General → Danger Zone → Change visibility）；
2. 在本应用中把「仓库名」改成一个公开仓库，文件会传到那里。

## 安全提示

- 网页端只与 `api.github.com` 通信，不加载任何外部脚本、字体或统计代码；Token 仅保存在本机 `localStorage`。
- 请勿把含 Token 的文件提交到 GitHub。若 Token 曾出现在聊天记录、截图、公开代码中，请立即到 [Token 设置页](https://github.com/settings/tokens) 吊销并重新生成。
- 建议使用 Fine-grained Token 并设置较短有效期，权限最小化到单个仓库的 Contents。

## 开发

无构建步骤、无依赖。直接编辑 `index.html` 后刷新即可。发布 Pages 版本时同步覆盖 `docs/index.html`。

## License

MIT
