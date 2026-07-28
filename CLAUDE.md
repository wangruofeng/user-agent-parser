# user-agent-parser — 项目约定（给 AI 协作时参考）

纯前端、单文件的 User-Agent 解析工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解析与渲染在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。主题 localStorage key 固定为 `ua-theme`。
- `favicon.svg` 为独立文件，保持蓝紫渐变（`#2563eb` → `#7c3aed`）圆角方块 + 白色 `UA` 标识。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 站点图标。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。
- `CLAUDE.md` — 本文件，项目红线与约定。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短。
- 工具栏按钮：清空、复制结果（JSON）。
- 输入区提供「使用当前浏览器 UA」按钮。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/user-agent-parser`，新标签页打开）、深浅色主题切换。

## 解析约定

- 解析核心（`parseUA` 及相关辅助函数）与 UI 代码分离，便于 Node 端冒烟测试。
- 浏览器识别按优先级：Edge → Samsung Internet → Opera → 微信 → QQ → UC → IE → Firefox → Chrome → Safari，避免 Chromium 变体互相误认。
- 引擎识别：Trident / Gecko 优先；Blink 与 WebKit 均含 `AppleWebKit/`，通过 Chromium 浏览器特征区分。
- 操作系统：iOS / Android / HarmonyOS / Windows / macOS / Linux 顺序判断。
- 设备类型：机器人优先，其次平板 / 手机 / 桌面。
- 无法识别的字段统一显示为「未识别」或「未知」，且不得抛错。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/user-agent-parser/
