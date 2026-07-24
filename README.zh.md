# [UI Pro Forge](https://github.com/kterfan/ui-pro-forge)

<p align="center">
  <a href="https://github.com/kterfan/ui-pro-forge/blob/main/README.md">🇺🇸 English</a> &nbsp;·&nbsp; <b>🇨🇳 简体中文</b> &nbsp;·&nbsp; <a href="https://github.com/kterfan/ui-pro-forge/blob/main/README.md#-فارسی">🇮🇷 فارسی</a>
</p>

<p align="center">
  <a href="https://github.com/kterfan/ui-pro-forge/releases"><img src="https://img.shields.io/github/v/release/kterfan/ui-pro-forge?style=for-the-badge&color=blue" alt="GitHub Release"></a>
  <img src="https://img.shields.io/badge/UI_styles-85-purple?style=for-the-badge" alt="85 UI Styles">
  <img src="https://img.shields.io/badge/color_palettes-193-orange?style=for-the-badge" alt="193 Color Palettes">
  <img src="https://img.shields.io/badge/tech_stacks-21-teal?style=for-the-badge" alt="21 Tech Stacks">
  <a href="https://github.com/kterfan/ui-pro-forge/blob/main/LICENSE"><img src="https://img.shields.io/github/license/kterfan/ui-pro-forge?style=for-the-badge&color=green" alt="License"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/ui-pro-forge-cli"><img src="https://img.shields.io/npm/v/ui-pro-forge-cli?style=flat-square&logo=npm&label=CLI" alt="npm"></a>
  <a href="https://github.com/kterfan/ui-pro-forge/stargazers"><img src="https://img.shields.io/github/stars/kterfan/ui-pro-forge?style=flat-square&logo=github" alt="GitHub stars"></a>
</p>

> **面向 AI 编程助手的设计智能技能。** 为 **Claude Code**、**Cursor** 及其他 15+ 种 AI 助手提供一个可搜索的离线专业 UI/UX 知识库——**85 种 UI 风格、193 套配色、74 组字体搭配**，以及 **21 种框架**的栈级规范——让它们生成的代码真正“像设计过的”，而不是千篇一律的默认样式。

**为什么需要它：** AI 助手很擅长写组件，但每次都用同样呆板的 Tailwind 灰。UI Pro Forge 给你的助手一个精选的“设计大脑”，让它在写下第一行代码前就能查询——匹配你的行业、你的技术栈以及 WCAG 无障碍规范。

```bash
# 一条命令 —— 支持 Claude Code、Cursor、Windsurf 等
npx ui-pro-forge-cli init --ai claude
```

<p align="center">
  <img src="docs/demo-before-after.png" alt="使用 UI Pro Forge 前后对比" width="880">
  <br><em>左：AI 的通用默认输出　·　右：接入 UI Pro Forge 后——有设计感、贴合品牌。</em>
</p>

---

## 🌟 这个分支带来的增值

UI Pro Forge 是一个独立维护、精简优化、专注于**真实多语言产品设计**的版本。相比一个普通的设计数据库，它额外提供：

| 增值点 | 为什么重要 |
|--------|-----------|
| 🇮🇷 **一流的 RTL 支持** | 专属的 **Persian Modern / RTL-Native** 风格 + **Persian Turquoise & Terracotta** 配色——大多数设计技能只会从左到右思考。用它能构建真正的波斯语/阿拉伯语产品，而非镜像的 LTR 模板。 |
| ⚡ **SolidJS 技术栈** | 新增 SolidJS 的栈级规范（signals、stores、控制流）——原版没有的响应式框架覆盖。 |
| 🧹 **更精简的框架集** | 移除仅限 Windows 的老旧栈（WPF、UWP），让推荐聚焦于今天真正在用的框架。 |
| 🔒 **零遥测、完全离线** | 纯 Python 的 BM25 搜索，无 API 密钥、无网络请求——可安全运行于任何 Agent 沙箱内。 |
| 📦 **一条命令安装** | 以 `ui-pro-forge-cli` 发布到 npm；开箱即用支持 15+ AI 助手。 |

> ### 🇮🇷 ⭐ 为波斯语 / RTL 而生 —— 招牌特性
>
> 与只从左到右思考的设计技能不同，UI Pro Forge 把**从右到左视为一等公民**：
>
> - **🎨「Persian Modern / RTL-Native」风格** —— 完整的 RTL 布局，使用 CSS 逻辑属性、正确的方向性图标翻转，以及波斯字体（Vazirmatn / IRANSans）。
> - **🏛「Persian Turquoise & Terracotta」配色** —— 取自伊朗瓷砖与建筑的色彩（松石绿、赤陶、藏红、靛蓝），并通过 WCAG 校验。
>
> 你的 AI 助手能构建一个真正**波斯语、从右到左**的商店或仪表盘——而不是事后镜像的 LTR 版本。

<p align="center">
  <img src="docs/persian-rtl-demo.png" alt="用 UI Pro Forge 构建的波斯语 RTL 商店" width="820">
  <br><em>用波斯 RTL 风格与伊朗配色生成的商店示例 —— 完整 RTL 布局、波斯数字、Vazirmatn 字体。</em>
</p>

---

## ✨ 功能

- **85 种 UI 风格** —— 玻璃拟态、粘土拟态、极简主义、粗野主义、新拟态、便当盒网格、深色模式、AI 原生 UI，以及 **Persian Modern / RTL-Native** 等。
- **193 套配色方案** —— 行业对齐的调色板，含取自伊朗瓷砖的 **Persian Turquoise & Terracotta** 套系。
- **74 组字体搭配** —— 精选排版，附即用的 Google Fonts 导入。
- **21 种技术栈** —— React、Next.js、Vue、Svelte、**SolidJS**、Astro、Nuxt.js、Nuxt UI、Angular、Laravel、SwiftUI、React Native、Flutter、HTML+Tailwind、shadcn/ui、Jetpack Compose、Three.js、JavaFX、WinUI 3、Avalonia、Uno Platform。
- **25 种图表类型** —— 面向仪表盘与分析的建议。
- **98 条 UX 规范** —— 最佳实践、反模式与无障碍规则。
- **离线 BM25 搜索引擎** —— 纯 Python 标准库。无 API 密钥、无网络请求、无遥测。

<p align="center">
  <img src="docs/demo-style-gallery.png" alt="UI 风格画廊" width="880">
</p>

<p align="center">
  <img src="docs/demo-palettes.png" alt="配色方案" width="880">
</p>

## 🚀 安装

### 推荐 —— 无需安装

直接用 `npx` 从 npm 运行（无需安装，且始终是最新版本）：

```bash
# 为你的助手初始化（在项目目录内运行）
npx ui-pro-forge-cli init --ai claude      # Claude Code
npx ui-pro-forge-cli init --ai cursor      # Cursor
npx ui-pro-forge-cli init --ai windsurf    # Windsurf
npx ui-pro-forge-cli init --ai copilot     # GitHub Copilot
npx ui-pro-forge-cli init --ai all         # 所有受支持的助手
```

为**所有**项目安装一次（写入主目录而非当前项目）：

```bash
npx ui-pro-forge-cli init --ai claude --global   # → ~/.claude/skills/
npx ui-pro-forge-cli init --ai cursor --global   # → ~/.cursor/skills/
```

其他命令：

```bash
npx ui-pro-forge-cli update              # 刷新技能文件
npx ui-pro-forge-cli uninstall           # 移除技能
npx ui-pro-forge-cli uninstall --global  # 移除全局安装
```

> **前置要求：** Python 3.x（仅标准库——脚本不安装任何东西，也不发起网络请求）。若缺失，请自行从 [python.org](https://www.python.org/downloads/) 安装。

## 💡 使用

当你请求 UI/UX 工作时技能会自动激活——自然地对话即可：

```
为我的 SaaS 产品搭建一个落地页
为医疗数据分析设计一个仪表盘
用暖色调做一个波斯语（RTL）商店
用 Flutter 做一个电商 App 界面
```

**工作原理：**
1. 你请求任意 UI/UX 任务（构建、设计、评审、优化）。
2. 推理引擎将你的产品类型匹配到风格、配色与排版。
3. 它返回一套完整、定制的设计系统——颜色、字体、间距、效果。
4. 你的助手带着无障碍与反模式检查将其实现。

### 支持的技术栈

| 类别 | 技术栈 |
|------|--------|
| **Web (HTML)** | HTML + Tailwind（默认） |
| **React** | React、Next.js、shadcn/ui |
| **Vue** | Vue、Nuxt.js、Nuxt UI |
| **其他 Web** | Svelte、**SolidJS**、Astro、Angular、Three.js |
| **PHP** | Laravel（Blade、Livewire、Inertia.js） |
| **移动端** | SwiftUI、Jetpack Compose、React Native、Flutter |
| **桌面端** | JavaFX、WinUI 3、Avalonia、Uno Platform |

<p align="center">
  <img src="docs/demo-mobile-rtl.png" alt="移动端 RTL 示例" width="300">
</p>

## 🛠 设计系统命令（进阶）

直接在终端查询引擎：

```bash
# 生成完整的设计系统
python3 .claude/skills/ui-pro-forge/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"

# 按领域搜索
python3 .claude/skills/ui-pro-forge/scripts/search.py "rtl persian" --domain style
python3 .claude/skills/ui-pro-forge/scripts/search.py "persian turquoise" --domain color
python3 .claude/skills/ui-pro-forge/scripts/search.py "reactivity signal" --stack solidjs
```

<p align="center">
  <img src="docs/demo-terminal.png" alt="设计系统生成器终端输出" width="820">
</p>

## 🤝 贡献

唯一真相来源位于 `src/ui-pro-forge/`（CSV 数据、Python 脚本、平台模板）。CLI 会据此生成各平台的文件。

```bash
git clone https://github.com/kterfan/ui-pro-forge.git
cd ui-pro-forge/cli
npm run validate:csv && npm run smoke:stacks   # 校验数据完整性
```

详见 [CLAUDE.md](CLAUDE.md)。

## 📄 许可与致谢

基于 [MIT 许可证](LICENSE) 发布。UI Pro Forge 构建于开源项目 **UI/UX Pro Max**（MIT）之上，并按许可证要求保留其版权声明；本发行版由 [kterfan](https://github.com/kterfan) 独立维护，拥有自己的品牌、新增的 SolidJS 技术栈、一套 RTL 波斯风格与配色，以及精简后的框架集。
