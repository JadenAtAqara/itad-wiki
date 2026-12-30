# Aqara itad-wiki

Aqara 文档中心的预览仓库。正式对外文档在 [aqara-developer-docs](https://github.com/aqara/aqara-developer-docs)，发布到 https://docs.aqara.com 。

本仓库用于先写、先看、先改尚未对外的内容。预览站和正式站大部分文档相同，但这里会多一些草稿页和暂不公开的页面，两边不是完全对齐的。

- 预览站：https://docs-preview.aqara.com
- 正式站：https://docs.aqara.com
- 本仓库：https://github.com/lumigit/itad-wiki
- 正式文档仓库：https://github.com/aqara/aqara-developer-docs
- 技术栈：Docusaurus 3.9.2
- 语言：英文默认，另有简体中文
- 当前版本：仅维护 `Beta`

中文站点路径带 `/zh/`，例如：https://docs-preview.aqara.com/zh/docs/aqara-studio/overview/introduction

`docusaurus.config.ts` 里的 `url` 目前写成 `https://docs.aqara.com`。预览环境实际访问地址是 `https://docs-preview.aqara.com`。`llms.txt` 使用站内相对路径，复制时再补当前站点域名。

## 环境

- Node.js >= 20
- npm

仓库使用 `package-lock.json`。请用 npm 安装依赖，不要按旧模板使用 yarn。

## 安装与本地预览

```bash
npm install
npm start
```

本地一般打开 http://localhost:3000 。中文在 `/zh/`。

## 构建

```bash
npm run build
```

构建产物在 `build/`。站点配置了 `onBrokenLinks: 'throw'`，死链会导致构建失败。

如需预览构建后的站点，并验证 AIOT 在线调试代理：

```bash
npm run build
npm run serve
```

`npm start` 使用开发代理；`npm run serve` 使用构建产物代理。线上由 `nginx.conf` 转发 `/aiot-proxy/...`。

## 协作与发布

1. Fork [lumigit/itad-wiki](https://github.com/lumigit/itad-wiki)
2. 在自己的 fork 上改文档
3. 向 `lumigit/itad-wiki` 提 Pull Request
4. 合并到 `main` 后更新预览站 https://docs-preview.aqara.com

不要直接向上游 `main` 推 commit。仓库内目前没有 CI，提 PR 前请先在本地跑通 `npm run build`。

可以对外的内容，需要再同步到正式仓库 `aqara-developer-docs`，不要把本仓库整库覆盖过去。草稿页、未公开页面，以及预览站专用实现，都应留在本仓库。

## 文档位置

| 用途 | 路径 |
| --- | --- |
| 英文正文 | `versioned_docs/version-Beta/` |
| 中文正文 | `i18n/zh/docusaurus-plugin-content-docs/version-Beta/` |
| 侧边栏 | `versioned_sidebars/version-Beta-sidebars.json` |
| 中文侧边栏分类名 | `i18n/zh/docusaurus-plugin-content-docs/version-Beta.json` |
| 站点配置 | `docusaurus.config.ts` |

根目录 `docs/` 和空的 `sidebars.ts` 不是当前正文入口。新增页面时，必须同时补中英文文件，并把页面 id 写进 `version-Beta-sidebars.json`。

源文本是中文。英文由翻译后放入英文目录。中英文相对路径和文件名保持一致。

尚未对外的页面可以在 front matter 里标记 `draft: true`。这类页面可以留在侧边栏里供预览，但不会进入 `llms.txt`。

## 图片

正文截图主要放在腾讯云 COS，用 COSBrowser 上传：

`https://itad-aqara-docs-1300889962.aqara.com/dev/img/...`

先上传，再在文档里写完整 URL。站点 Logo、favicon、首页图在 `static/img/`。

## 生成内容，不要手改产物

这些文件由脚本生成，改源文件后重新生成：

```bash
# OpenAPI：AIOT API、Data Export API
npm run gen-api-docs

# WebSocket Playground
npm run gen-asyncapi-playground-specs

# WebSocket 消息结构说明页
npm run gen-websocket-message-structure
```

`llms.txt` 会在构建时自动生成，覆盖当前 Docs 下拉列表中的产品。不要手改 `static/**/llms.txt`。

相关说明：

- [LLMS_MAINTENANCE.md](./LLMS_MAINTENANCE.md)
- [WEBSOCKET_PLAYGROUND_UPDATE_FLOW.md](./WEBSOCKET_PLAYGROUND_UPDATE_FLOW.md)
- [WEBSOCKET_MESSAGE_STRUCTURE_UPDATE_FLOW.md](./WEBSOCKET_MESSAGE_STRUCTURE_UPDATE_FLOW.md)

HTTP Push 对外说明页是手写 MDX，不会根据 `asyncapi/http-push/` 里的 YAML 自动生成。

## 常用检查

```bash
npm run build
node scripts/check-doc-navigation.mjs
```

协议脚本文档有改动时，再运行：

```bash
npm run check-protocol-docs
```
