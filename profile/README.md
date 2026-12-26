<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/utools-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/utools-256.png"
         height="80" alt="farfarfun-utools">
  </picture>
</p>

## 🧩 farfarfun-utools

[farfarfun](https://github.com/farfarfun) 的 **uTools 插件与桌面启动器**产品线，由主组织孵化成熟后独立为子组织。现包含 **15 款本地优先 uTools 效率插件**、**Orbit 跨平台桌面启动器**与 **FunMobile Android 伴侣应用**。各插件遵循统一的设计原则：

- **本地优先** — 按需使用本地存储或 uTools `dbStorage`，无需注册账号，也无需自建服务端
- **主搜索框集成** — 可在 uTools 主输入框中直接检索并回车获取结果，无需先打开插件界面
- **统一构建前端** — 各插件由 Vite 构建；按功能选用 Vue 3 / TypeScript 或原生 JavaScript，支持 AI / MCP 工具接入

---

## 📦 uTools 插件总览（15 款）

| 插件 | 用途 | 技术栈 |
|------|------|--------|
| <img src="https://farfarfun.com/brand/png/icon/funchat-64.png" alt="" width="40"> [utools-funchat](https://github.com/farfarfun-utools/utools-funchat) | **[言来语往](https://farfarfun.github.io/packages/utools-funchat/)** — 多角色 AI 对话、图片生成、角色市场、话题回溯与一键导出 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/fundoc-64.png" alt="" width="40"> [utools-fundoc](https://github.com/farfarfun-utools/utools-fundoc) | **[落笔成章](https://farfarfun.github.io/packages/utools-fundoc/)** — 本地 Markdown 文档管理，支持离线 LaTeX 公式、多级目录与跨设备同步 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funlink-64.png" alt="" width="40"> [utools-funlink](https://github.com/farfarfun-utools/utools-funlink) | **[一链即达](https://farfarfun.github.io/packages/utools-funlink/)** — 网址收藏与导航，支持二级分类与拖拽排序、收集箱、废纸篓、站内搜索占位符与指定浏览器打开 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![JS](https://img.shields.io/badge/JavaScript-d97706?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funotp-64.png" alt="" width="40"> [utools-funotp](https://github.com/farfarfun-utools/utools-funotp) | **[密钥随行](https://farfarfun.github.io/packages/utools-funotp/)** — 两步验证码，本地离线生成 TOTP / HOTP，兼容 Google Authenticator，支持扫码导入与 WebDAV 备份 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funsecret-64.png" alt="" width="40"> [utools-funsecret](https://github.com/farfarfun-utools/utools-funsecret) | **[密藏随行](https://farfarfun.github.io/packages/utools-funsecret/)** — 基于原生 `funsecret` 命令行的本地多级分类加密密钥管理，支持分类树、主框快捷复制、剪贴板自动清空与 SQLite/MySQL/PG 同步 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) ![Rust](https://img.shields.io/badge/funsecret-Rust_CLI-dea584?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funcalendar-64.png" alt="" width="40"> [utools-funcalendar](https://github.com/farfarfun-utools/utools-funcalendar) | **[时光常伴](https://farfarfun.github.io/packages/utools-funcalendar/)** — 离线阳历、农历、节气与每日黄历宜忌，支持按嫁娶、搬家、开市等事项择吉 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funtime-64.png" alt="" width="40"> [utools-funtime](https://github.com/farfarfun-utools/utools-funtime) | **[分秒必争](https://farfarfun.github.io/packages/utools-funtime/)** — 离线时间助手，支持多任务倒计时与番茄钟、毫秒秒表、置顶桌面悬浮小窗、28 城世界时钟与跨时区会议推演 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funcalc-64.png" alt="" width="40"> [utools-funcalc](https://github.com/farfarfun-utools/utools-funcalc) | **[算有所得](https://farfarfun.github.io/packages/utools-funcalc/)** — 主搜索框即时计算，支持变量、矩阵、LaTeX 排版与持久化历史的离线笔记本 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funqr-64.png" alt="" width="40"> [utools-funqr](https://github.com/farfarfun-utools/utools-funqr) | **[码上生花](https://farfarfun.github.io/packages/utools-funqr/)** — 离线二维码与文本互转，配色、渐变、码点与 Logo 美化，导出 PNG / SVG | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funimage-64.png" alt="" width="40"> [utools-funimage](https://github.com/farfarfun-utools/utools-funimage) | **[图片工坊](https://farfarfun.github.io/packages/utools-funimage/)** — 本地批量压缩、编辑、预览图片，可调整队列顺序后拼图或合并为 PDF、GIF | ![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square) ![JS](https://img.shields.io/badge/JavaScript-d97706?style=flat-square) ![Canvas](https://img.shields.io/badge/Canvas-0f766e?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funvideo-64.png" alt="" width="40"> [utools-funvideo](https://github.com/farfarfun-utools/utools-funvideo) | **[视频工坊](https://farfarfun.github.io/packages/utools-funvideo/)** — 基于 uTools FFmpeg 扩展的本地批量视频压缩、裁剪、抽帧、缩略图拼图与音频处理 | ![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square) ![JS](https://img.shields.io/badge/JavaScript-d97706?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funmeme-64.png" alt="" width="40"> [utools-funmeme](https://github.com/farfarfun-utools/utools-funmeme) | **[趣图生花](https://farfarfun.github.io/packages/utools-funmeme/)** — 表情包检索与梗图制作工坊，支持公开接口斗图、手绘梗图加字、文字大字报表情与 Emoji / 颜文字贴纸库 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funjson-64.png" alt="" width="40"> [utools-funjson](https://github.com/farfarfun-utools/utools-funjson) | **[JSON工坊](https://farfarfun.github.io/packages/utools-funjson/)** — 离线 JSON 五视图工作台，支持编辑 / 树形 / 递归嵌套表格 / 栏列 / 语义对比、JSONPath 查询、智能修复与多语言类型生成 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/fundata-64.png" alt="" width="40"> [utools-fundata](https://github.com/farfarfun-utools/utools-fundata) | **[数形万变](https://farfarfun.github.io/packages/utools-fundata/)** — 离线 15 合 1 开发者数据工具箱，支持 10 格式互转、SQL、Protobuf、编解码、JWT、哈希/HMAC、UUID、时间戳、Cron、正则、色值、进制、字节、文本对比与批处理 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |
| <img src="https://farfarfun.com/brand/png/icon/funcolor-64.png" alt="" width="40"> [utools-funcolor](https://github.com/farfarfun-utools/utools-funcolor) | **[拾色生花](https://farfarfun.github.io/packages/utools-funcolor/)** — 离线颜色助手与配色工作室，支持屏幕/图片吸管取色与主色板提取、13 格式转换、OKLCH 色阶、配色方案、CSS 渐变、WCAG 对比度、色盲模拟与传统色库 | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) |

> 各插件均提供对应的 AI / MCP 工具；工具清单、调用行为和数据边界见各插件 README。第三方 Agent 需由用户开启 uTools MCP 服务。

---

## 🖥️ 桌面宿主、移动端与工程工具链

| 仓库 | 类别 | 说明 |
|------|------|------|
| [orbit-launcher](https://github.com/farfarfun-utools/orbit-launcher) | 桌面启动器 | 基于 Electron + Rust（`napi-rs`）的跨平台桌面启动器与本地 uTools 插件宿主（Linux / macOS / Windows），内置中文拼音检索引擎与原生输入模拟 |
| [utools-mobile](https://github.com/farfarfun-utools/utools-mobile) | 移动端伴侣 | **FunMobile** Android 应用，内置 FunOTP 与 FunLink 视图并复用其备份格式与核心逻辑 |
| [utools-plugins](https://github.com/farfarfun-utools/utools-plugins) | 插件总索引 | 汇总本组织全部插件的用途、唤起方式与数据位置，仅作导航不含插件代码 |
| [utools-dev](https://github.com/farfarfun-utools/utools-dev) | 聚合工作区 | 通过 `repos.json` 与 `scripts/ws.mjs` 管理全组织子仓库的本地联合开发工作区 |
| [utools-agents](https://github.com/farfarfun-utools/utools-agents) | Agent 规范 | 面向 AI Agent 的 `.agents` 配置与 `utools-plugin-development` 插件开发 Skill |
| [utools-shots](https://github.com/farfarfun-utools/utools-shots) | 截图工具链 | 统一生成与维护各插件可重复截图脚本的骨架工具链 |
| [.github](https://github.com/farfarfun-utools/.github) | 组织配置 | 本组织主页（`profile/README.md`）与各插件共用的可复用工作流（如 `screenshots.yml`） |

> 共享的 `.upxs` 打包与校验工具 [`utools-devtools`](https://github.com/farfarfun-action/utools-devtools) 位于 [`farfarfun-action`](https://github.com/farfarfun-action) 组织。

---

## 🚀 安装

从各插件的 GitHub Release 下载 `.upxs` 导入 uTools（或配合 `orbit-launcher` 本地载入）。开发版先运行仓库根目录的 `sh build.sh`，再在开发者工具中载入 `utools/plugin.json`；具体构建方式和环境要求以各仓库说明为准。

## 🔐 关于隐私

- `utools-funchat`：对话请求发往所选服务商。会话和明文 API Key 可随 uTools 账号同步，当前源码支持密码加密整库备份，v1.0.9 及更早版本导出明文。
- `utools-fundoc`：文档保存在 uTools 数据库中，开启 uTools 数据同步后可随账号跨设备同步；LaTeX 公式渲染完全离线完成。
- `utools-funlink`：书签保存在 uTools 数据库中，开启 uTools 数据同步后可随账号同步；抓取图标、检查链接与手动 WebDAV 备份会访问对应目标地址。
- `utools-funotp`：在本机离线计算验证码。开启 uTools 数据同步时明文密钥可随账号同步。当前源码支持本地和 WebDAV 备份加密，v1.0.5 及更早版本导出明文。
- `utools-funsecret`：所有密钥仅保存在本机 `funsecret` 数据库（默认 `~/.secret/.funsecret.db`，权限 `0600`），绝不写入 uTools 云同步数据库；仅在手动触发外部数据库 `save` / `load` 时连接指定目标库。
- `utools-funcalc`：计算历史与命名变量仅保存在本机 IndexedDB，完全离线运行，无服务器、遥测或云同步。
- `utools-funcalendar`：历法、节气与宜忌查询完全离线，不请求外部资源，仅在本机保存主题偏好（黄历宜忌仅作民俗参考）。
- `utools-funtime`：倒计时、番茄钟、秒表、桌面悬浮小窗与世界时钟完全在本机离线完成，不联网也不上传数据。
- `utools-funqr`：二维码生成与识别完全在本机完成，不上传图片或文本、不保存内容历史，仅保存主题偏好。
- `utools-funimage` / `utools-funvideo`：均在本机处理媒体文件，不上传视频或图片，也不保存文件历史。
- `utools-funmeme`：梗图加字、文字表情生成与内置模板完全离线完成；仅在手动触发「联网拉取」时访问所选公开接口（Imgflip / GIPHY / Tenor / 自定义 HTTPS），可选 API Key 仅存本机。
- `utools-funjson`：默认完全离线在本地解析、编辑、对比与生成类型；仅在手动触发外部 AI 修复时向所配置服务商发送请求。
- `utools-fundata` / `utools-funcolor`：所有数据转换、编解码、验签、取色与色彩计算均完全在本机离线完成，不联网也不上传数据。

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘与云存储：`fundrive` 统一接口框架、5 个独立网盘驱动与蓝奏云客户端 |
| <img src="https://farfarfun.com/brand/png/icon/read-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | 自研 AI Agent Skill 源头：项目治理、服务工程与多语言开发规范 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)

---

<div align="center">

**🎯 让桌面效率更顺手 🎯**

</div>
