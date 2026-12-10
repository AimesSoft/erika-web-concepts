# liberika 文档站 交接说明

写给接手维护正文的人。本文件只陈述事实与已核实的数据（最近一次核实：
2026-11-26），不含风格建议。

## 1. 这是什么

`~/Desktop/erika-web-concepts/` 是 liberika 播放内核的**文档站**，与 liberika 仓库
（`~/Desktop/Erika/`）分离。

**它是 git 仓库**（2026-08-11 初始化），远端
`https://github.com/AimesSoft/erika-web-concepts.git`，工作流为直接提交
`main` 并 push，无 PR 环节。改完正文后必须 commit + push，只改磁盘文件
不算发布。

| 路径 | 内容 |
|---|---|
| `index.html`（根） | 独立 landing 页，用自己的 `assets/styles/main.css`，提供进入 `docs/` 的入口；文档品牌与面包屑返回此页 |
| `docs/index.html` | 文档区入口，侧栏导航进全部 24 个正文页 |
| `docs/guide/` | 接入指南 8 页：quickstart / flutter / swift / c / rust / openharmony / linux / web |
| `docs/kernel/` | 内核设计 8 页：architecture / decode / render / hdr / clock / upscale / zero-copy / subtitle-danmaku |
| `docs/reference/` | C ABI 参考 4 页：capi / capi-presenter / capi-handle / capi-json |
| `docs/project/` | 项目文档 4 页：building / releasing / contributing / changelog |
| `docs/docs.css` | 唯一样式表（1135 行） |
| `docs/docs.js` | 代码块一键复制等增强（46 行） |
| `demo/` | Web 在线演示：`index.html` 直接引用根目录的 `assets/styles/main.css`，页眉、页脚、`.code-case`、`.doc-card`、`.feature-card`、`.button` 都沿用主页的组件，只在页内 `<style>` 里补播放器相关的样式；修改主页样式或页眉结构时要同步检查本页。脚本从 jsDelivr（失败时 unpkg）加载 npm 包 `@aimessoft/liberika-web`，不自带 WASM；`sample.mkv` 是示例片段，由 `sample.ass` 和 ffmpeg 的 lavfi 源生成。升级版本时改 `index.html` 里的两个 CDN 地址和页面上的代码示例 |
| `06-washi-home.html` | 旧版原型主页残留：不在现行导航中，文档统一返回根 `index.html` |

## 2. 生成器已删除（旧警告作废）

最早版本曾有 21 个 `_build_*.py` 页面生成器与 `_check_links.py`，因内容
过期且未回写，在初始提交前已全部删除，git 历史中无痕迹。**现行维护方式：
直接手改 HTML，commit 后 push。** 没有任何"跑脚本会覆盖正文"的风险。

链接校验脚本也没有了。需要校验时临时写一段解析器：遍历 `href`，检查
同页锚点与相对路径目标是否存在即可（2026-11-26 全站 75 个三语文档页、主页与演示页进行链接校验）。

## 3. 设计系统

`docs/docs.css` 是唯一需要保留的资产，正文只使用它已有的类名，不要新增
CSS。交互增强统一走 `docs/docs.js`（代码块复制按钮等）。

首页 `features.lead` 是版本无关的产品介绍，保留：
「liberika 在内核里统一处理解码、渲染、字幕和弹幕，不同平台接入后保持一致的播放行为。」
同步版本时更新安装、下载与更新日志，不把这段替换成版本摘要。更新接入说明时保留
实验性状态、透明区域、合成模式和依赖许可等适用条件。

## 4. 内容基线

- 版本号、安装与下载按 liberika v0.3.9 更新（2026-12-10），更新日志保留旧版历史；接口与功能正文仍以 v0.3.8 核对。
- C ABI 共 125 个导出函数、50 个类型；82 个 Presenter 函数、23 个
  Handle 函数，另有 20 个通用/独立入口。0.3.8 新增的 5 个函数是实验性的可取消打开。
- 截至 2026-12-10，Flutter（pub.dev）和 SwiftPM 的 0.3.9 已公开；OHPM 的 0.3.9 已上传、正在审核（公开最新为 0.3.8）；npm 的 0.3.9 已发布（Trusted Publisher 需勾选 Allow npm publish）。
- JSON bridge 共 56 个方法，支持 listMethods 发现、日志、章节和帧导出。
- Web 通过 npm 的 @aimessoft/liberika-web 与 @aimessoft/liberika-web-nofont（0.3.8，2026-11-26 首次发布），以及
  liberika-web-0.3.8.zip 与 liberika-web-nofont-0.3.8.zip 分发；ZIP 另含演示页。npm 的自动发布要等 liberika
  仓库的 PR #279 合并后才随发版运行，在那之前不把它写成已有流程；
  需要 WebCodecs、OffscreenCanvas、WebGL2、Web Audio 和 HTTPS/localhost。
- 字幕/弹幕超采样默认开启；原生软件视频解码默认多线程。
- 0.3.6 使用系统字体优先回退并支持彩色 Emoji；0.3.7 增加 mode 7 高级弹幕与 Rust
  dma-buf 输出。公开发布内容与尚未合入的 issue 修复分别说明，不把本轮修复写进已发布版本。
- Linux 提供 x64 / ARM64 × bundled / system 四种发布包，以 Ubuntu 22.04 / glibc 2.35 为基线；
  HDR 与 VA-API 直接导入仍属实验性。Flutter 手动配置 ERIKA_LIBRARY_DIR；Rust 外部
  workspace 显式添加同版本 HAL patch 和 PIC 配置。源码构建仍受支持。
- 发布流程按当前 main 的 workflow 核对，涵盖独立 slice 构建、目标缓存
  及原生发布后的生态包发布。
- 更新内容时以 liberika 仓库的 `CHANGELOG.md`、`docs/*.md`、
  `crates/erika_capi/include/erika.h`、SDK 实现和发布 workflow 为来源。

## 5. 线上部署

- 生产地址为 `https://liberika.aimes-soft.com/`，服务器使用本机 SSH 配置的
  `nipaplay-prod`（43.128.47.234）。
- `erika-deploy-watch.service` 每 60 秒检查 `main`，从
  `/www/deploy/erika.aimes-soft.com/repository` 同步到
  `/www/wwwroot/erika.aimes-soft.com`；部署提交记录在同级 `DEPLOYED_COMMIT`。
- liberika 与旧 erika 域名共用上述自动部署目录。2026-10-25 修复新域名仍指向
  改名前静态副本的问题；新域名 nginx 配置为
  `/www/server/panel/vhost/nginx/liberika.aimes-soft.com.conf`。
- 同步保留 `.well-known`、`.user.ini`、`.htaccess` 和 `404.html`，不发布 `.git`
  与本维护文档。部署前自动备份到 `/www/backups/erika.aimes-soft.com/auto`。
- nginx 对 JS/CSS 设置 12 小时缓存。首页内容脚本在 `index.html` 中使用版本查询参数；
  首页及文档页面的脚本、样式统一使用版本查询参数。修改相互依赖的脚本或样式后，
  同时更新全部引用版本，避免浏览器混用新旧资源。
- push 后仍需检查线上首页和修改的文档，确认服务器已同步。

## 6. 本文件

HANDOFF.md 不在站点导航内，属于仓库维护说明。事实变化（文件清单、
工作流、内容基线）时随手更新本文件——上一版"未纳入 git、删除不可逆"
的描述曾因未更新而误导他人，引以为戒。

## 6. 文档区语言版本

`docs/` 的中文原页保留原路径；英文与日文分别使用同目录的 `.en.html`、
`.ja.html` 文件，例如 `guide/flutter.en.html`。页面语言切换会保留当前锚点，
页内链接指向相同语言的版本；偏好保存在 `localStorage` 的 `liberika-language`。
英文正文已人工重译；日文正文仍含机器翻译并有页面提示，关键术语和代码示例已抽查；
后续需要逐页人工校订。代码、命令及接口标识以中文页和源码为准，更新中文
内容时应同步维护译文并检查链接，不能只改一个语言版本。
