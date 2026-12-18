---
name: vinyl-music-player-ui
description: >-
  Design tokens, de-AI-ified editorial layout rules, Figma icon/motion/prototype
  pitfalls, and interactive HTML turntable patterns derived from the Suiting
  (随听) Vinylist music player icon system. Use when designing music player UIs,
  cohesive functional icon sets, specimen boards, or interactive vinyl HTML demos.
---

# 随听 Suiting · 黑胶风音乐播放器设计参考

基于 **随听 / Musical** 项目沉淀的成套图标设计、Figma 动效原型与可交互 HTML 复刻经验。适合在制作音乐播放器 UI、功能图标看板、去 AI 味展板以及网页端互动演示时作为范本查阅。

## 快速导航

- **视觉规范与去 AI 味**：[references/design-tokens.md](./references/design-tokens.md)
- **Figma 组件、原型与动效踩坑**：[references/figma-pitfalls.md](./references/figma-pitfalls.md)
- **HTML 交互复刻要点**：[references/html-pitfalls.md](./references/html-pitfalls.md)
- **GitHub Pages 开源与小红书分享**：[references/share-checklist.md](./references/share-checklist.md)
- **可运行范本**：[index.html](./index.html)（含 [icons/](./icons/) 21 个 SVG 与 [assets/](./assets/) 黑胶唱臂透明 PNG）
- **终稿视觉对照**：[previews/icon-components.png](./previews/icon-components.png) · [previews/showcase-board.png](./previews/showcase-board.png) · [previews/player-expanded.png](./previews/player-expanded.png) · [previews/player-collapsed.png](./previews/player-collapsed.png)

## 推荐工作流

1. **定核心功能与视觉调性**：按真实使用频率选 10 枚功能图标，将「顺序 / 循环 / 随机」合并为单个三态模式组件，补齐歌词/列表抽屉、分享与更多。
2. **先立色板与组件变量**：建立 `Light` / `Dark` 双模式色彩变量（炭黑 `#14181B`、羊皮纸 `#E4D9C7`、米白 `#F6EFE2`、黑胶红 `#D62828`），统一 `24×24` 网格与 `2px` 圆端圆角。
3. **搭交互原型与克制动效**：遵循 [figma-pitfalls.md](./references/figma-pitfalls.md) 分离交互点击层与动画包裹层，做唱片旋转/唱臂静止、动态情绪波形、歌词/列表展开隐藏双态切换。
4. **排版去 AI 味并保住质感**：组件看板保留深炭黑报头 + 独立悬浮米白卡片 + 暗色底栏坞条，去掉 `24×24 px`、`2 px rounded stroke` 等冗余规格字样。
5. **（可选）导出交互 HTML 展示**：提取纯净 SVG（剥离透明热区节点）与分层黑胶素材，按 [html-pitfalls.md](./references/html-pitfalls.md) 还原斜切布局和贴边投影。

## 必须遵守的禁忌

- **禁止**在看板海报或组件展示页堆砌 `px` 标注（如 `24 × 24 PX`、`2 PX`）或长段 AI 自夸文案。
- **禁止**给图标加多余的脉冲外圈圆环，也不要在「循环 / 随机」图标内部塞红点。
- **禁止**让「随机 / 循环」图标乱晃或无意义旋转；切换态保持平稳淡入淡出（`DISSOLVE`）。
- **必须**保持暗色底栏上的 **「顺序」图标与文字为纯白 `#FFFFFF`**，「循环 / 随机」为黑胶红 `#D62828`。
- **禁止**将含实名或历史缓存视频的原始 `.fig` 工作文件直接推到公开仓库。
