# DesignFlow

**从个人抽卡，到团队视觉流。**

DesignFlow 是一款桌面端多引擎 AI 视觉工作台——把 **即梦、LibTV、Flowith 与云端模型** 收进同一块本地无限画布，一次多选模型同题盲测、内置 Skills 自动改词出片，并支持 **Antigravity / Codex / Claude Code / Cursor** 等主流 AI 助手直接操作画布。

🌐 **交互式功能介绍页**：[https://df-cn.vercel.app](https://df-cn.vercel.app)  
📦 **下载最新版本**：[GitHub Releases Latest](https://github.com/Hill2048/DesignFlow-Releases/releases/latest)

![DesignFlow · 从个人抽卡到团队视觉流](./assets/01-hero.webp)

---

## 下载与安装

前往 [**最新版本发布页**](https://github.com/Hill2048/DesignFlow-Releases/releases/latest)，按系统下载对应安装包（免配 Node / Git / 终端命令，双击即装）：

| 系统平台 | 安装包文件 | 说明 |
| --- | --- | --- |
| **Windows x64** | `DesignFlow_<版本>_Windows_x64.msi` | 中文安装向导，支持原地平滑升级 |
| **macOS Apple Silicon (M 系列)** | `DesignFlow_<版本>_macOS_arm64.dmg` | 拖入「应用程序」即可使用 |
| **macOS Intel (x64)** | `DesignFlow_<版本>_macOS_x64.dmg` | 适用于 Intel 芯片 Mac（自 `v0.7.24` 起提供） |

- **自动更新**：安装完成后，应用启动时会自动检查签名更新并在应用内完成下载与升级，无需手动卸载重装，升级过程自动保留全部画布、本地原图与配置。
- **首次打开安全提示**：
  - Windows 若弹出 SmartScreen 提示，点击「更多信息 → 仍要运行」；
  - macOS 若提示无法验证开发者，在「系统设置 → 隐私与安全性」中点击「仍要打开」。

---

## 核心亮点

### 1. 四平台合流，告别多标签页来回切

以前做一套图要在即梦、LibTV、Flowith 和云端 API 之间反复传参考图、切网页、找文件；现在四家引擎收进同一块本地画布，所有参考图、提示词与高清原图统一归档。

![四平台合流至同一块画布](./assets/02-four-platforms.webp)

---

### 2. 多选模型，一次出图同题盲测

在画布底部编辑器里直接勾选多个模型（即梦 5.5、Banana 2、LibTV、Flowith 等），同一条提示词、同一张产品白底并发出图，成片并排对比，一眼定稿。

![多选模型同题并发盲测](./assets/03-multimodel.webp)

---

### 3. 内置 Skills，选中即优化提示词并直出成片

不用手写长串英文咒语。点开编辑器里的 **Skills**，勾选「提示词优化 / 图片提示词 / 创意方向 / 高清重绘 / 局部修复 / 视频分镜」，开启「优化后自动生图」，口语需求自动改写成高可控提示词并直接落图到画布。

![内置 Skills 三栏选择器](./assets/04-skills-picker.webp)

---

### 4. 在 AI 助手对话里跑完视觉全案

内置免配 MCP，**Antigravity、Codex、Claude Code、Cursor** 等助手可直接读取画布图片短编号（如 `IMG-01`），从需求拆屏、锁定白底与人物卡、批量出 2K 图到验货交接，一套真源让平面、视频、运营三岗无缝接力。

![在 Agent 对话里跑完视觉全案](./assets/05-agent-workflow.webp)

---

### 5. 为高频出图打磨的 5 个顺手细节

- **CLI 一键装登**：首次打开进入 4 步引导，点「安装并登录」自动装好即梦 / LibTV / Flowith 并每 3 秒静默检测登录态，免敲终端。
- **RunningHub 批跑与限流队列**：支持多任务串行排队与 1–6 档并发上限控制，保护 Flowith 无限模式额度不误扣积分。
- **200+ 连线智能收纳**：大画布一键隐藏杂乱连线，悬停任意图片只点亮它的上下游链路。
- **跨批次大图连翻**：双击任意成片进入大图模式，直接用键盘 `←` / `→` 跨批次连续挑图。
- **本地原图归档**：所有生图结果自动落盘为本地高清原图，随时拖进 PS 或发给下游，不怕网页过期失效。

👉 想亲自点一点这些交互演示，可以直接打开在线介绍页：**[https://df-cn.vercel.app](https://df-cn.vercel.app)**

---

## 数据与隐私说明

- 安装包**不包含**任何预置 API Key、第三方平台账号、个人项目或额度；生图消耗均使用你自行登录的引擎账号或配置的 API 额度。
- 用户画布、原图资产、应用配置与缓存分目录隔离，敏感密钥交由系统钥匙串安全托管，升级或重装均不覆盖个人数据。
- 本公开仓库仅用于桌面端安装包分发与版本公告，不存放开发源码或源码仓库历史。
