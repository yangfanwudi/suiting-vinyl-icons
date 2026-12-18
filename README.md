# 随听 Suiting — 黑胶风音乐播放器图标与交互原型

围绕实体黑胶唱片机质感绘制的 **10 枚播放器核心图标（共 21 个状态 SVG）** 与可直接交互的网页端黑胶播放台。

- **在线交互预览**：[`https://hub.vocabfan.online/suiting-vinyl-icons/`](https://hub.vocabfan.online/suiting-vinyl-icons/)
- **Agent Skill 工作流**：[SKILL.md](./SKILL.md)
- **主色规范**：黑胶炭黑 `#14181B` · 羊皮纸 `#E4D9C7` · 米白 `#F6EFE2` · 黑胶红 `#D62828`
- **网格规范**：统一 `24×24` 网格、`2px` 圆端圆角描边

![图标组件总览](https://cdn.jsdelivr.net/gh/yangfanwudi/suiting-vinyl-icons@3da84b263cc77ced4c28ff51520660fd5a7c2d59/previews/icon-components.png)

## 在线可玩内容（`index.html`）

打开首页即可直接在浏览器里体验全部设计动效与下载图标，无需安装任何工具：

- **黑胶播放台原型**：支持唱片启停与唱臂落针动画、**歌词 / 播放列表抽屉展开与隐藏**、76 段情绪起伏波形拖拽调进度、以及底栏 **播放模式三态切换（顺序纯白 / 循环红 / 随机红）** 与 **喜欢红心** 状态切换。
- **10 枚图标组件画廊**：支持在米白卡片与深黑反白两种底色之间实时预览，点击单枚状态即可 **复制 SVG 代码** 或 **下载 `.svg` 文件**。

## 图标清单

| 编号 | 功能 | 状态变体 | SVG 文件 |
| :--- | :--- | :--- | :--- |
| 01 | 播放模式 | 顺序 / 循环 / 随机（三态合一） | `mode-sequential` · `mode-repeat` · `mode-shuffle` |
| 02 | 我的歌单 | 默认 / 选中填充 | `playlist-off` · `playlist-on` |
| 03 | 播放列表 | 默认 / 高亮展开 | `queue-off` · `queue-on` |
| 04 | 喜欢 | 空心 / 红心填充 | `like-off` · `like-on` |
| 05 | 歌词 | 线框 / 实底反白 | `lyrics-off` · `lyrics-on` |
| 06 | 更多 | 炭黑 / 黑胶红 | `more-off` · `more-on` |
| 07 | 上一首 | 线框 / 实心激活 | `previous-off` · `previous-on` |
| 08 | 播放 / 暂停 | 播放 / 暂停双态 | `play` · `pause` |
| 09 | 下一首 | 线框 / 实心激活 | `next-off` · `next-on` |
| 10 | 分享 | 炭黑 / 黑胶红 | `share-off` · `share-on` |

所有纯净矢量图标保存在 [`./icons/`](./icons/) 目录，直接下载或通过页面按钮复制即可使用。

## 界面原型截图

![歌词与列表展开态](https://cdn.jsdelivr.net/gh/yangfanwudi/suiting-vinyl-icons@3da84b263cc77ced4c28ff51520660fd5a7c2d59/previews/player-expanded.png)
![歌词与列表隐藏态](https://cdn.jsdelivr.net/gh/yangfanwudi/suiting-vinyl-icons@3da84b263cc77ced4c28ff51520660fd5a7c2d59/previews/player-collapsed.png)

<details>
<summary>查看图标看板海报（Vinylist 终稿）</summary>

![图标看板海报](https://cdn.jsdelivr.net/gh/yangfanwudi/suiting-vinyl-icons@3da84b263cc77ced4c28ff51520660fd5a7c2d59/previews/showcase-board.png)

</details>

## 本地运行与仓库结构

```text
suiting-vinyl-icons/
├── SKILL.md        # Agent Skill：工作流、间距规范与禁忌
├── references/     # 设计规范、Figma/HTML 踩坑与开源发布清单
├── index.html      # 可交互 HTML 展示与 SVG 下载页（可直接 GitHub Pages 托管）
├── icons/          # 21 个纯净 24×24 状态 SVG
├── assets/         # 透明黑胶唱片与金属唱臂主视觉 PNG
└── previews/       # 组件总览、看板海报与展开/隐藏态 1:1 渲染图
```

## 设计参考文档（Agent Skill）

除了可交互 Demo，本仓库同时收录了从项目中沉淀的完整设计参考包：

- [SKILL.md](./SKILL.md)：适用场景、推荐工作流与必须遵守的禁忌
- [references/design-tokens.md](./references/design-tokens.md)：色板、字阶与去 AI 味排版规则
- [references/figma-pitfalls.md](./references/figma-pitfalls.md)：Figma 组件、原型与动效踩坑
- [references/html-pitfalls.md](./references/html-pitfalls.md)：HTML 交互复刻与贴边投影要点
- [references/share-checklist.md](./references/share-checklist.md)：GitHub Pages 发布与分享清单

把本仓库复制到 skills 目录并命名为 `vinyl-music-player-ui`（保留根 `SKILL.md`）即可作为 Agent Skill 使用。

## 开源协议

基于 [MIT License](./LICENSE) 开源，Author: [`@yangfanwudi`](https://yangfanwudi.github.io/)。可自由用于学习、练习与个人项目；二创或转载欢迎注明出处。
