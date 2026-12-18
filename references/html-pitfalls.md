# HTML 黑胶播放台复刻要点

对照可运行范本 [examples/index.html](../examples/index.html)，用纯 HTML/CSS/JS 还原 Figma 设计时最容易翻车的 5 个点：

## 1. 斜切分栏与双色品牌字
- **踩坑**：用 `linear-gradient(104deg, ...)` 画炭黑/羊皮纸斜切线时，不同宽高比下分界线位置会漂移；若右侧文字 `cal` 用炭黑 `#14181B` 又恰好压在暗底上，会出现中间字母 `ca` “隐身” 只剩 `Musi   l`。
- **解法**：使用绝对定位背景层 `.deck-bg-dark` 配精确百分比 `clip-path: polygon(0 0, 54.6% 0, 46.8% 100%, 0 100%)`；品牌字固定在暗底侧（`left: 48.5%`），`Musi` 用 `#F6EFE2`、`cal` 用浅灰 `#8F969E`。窄屏 `@media (max-width: 1080px)` 改为上下分栏时同样清晰。

## 2. 透明 PNG 黑胶唱片的边缘投影
- **踩坑**：`vinyl-disc.png` 四周带约 3% 透明边距，如果在底部垫一个圆形 `div` 加 `box-shadow`，圆框比唱片实体大一圈，边缘会露出一圈米色间隙和假外环。
- **解法**：移除圆形背景阴影 `div`，给**不旋转的外层容器 `.vinyl-disc-wrap`** 设置 `filter: drop-shadow(0 18px 34px rgba(0, 0, 0, 0.44))`，内层 `<img>` 单独 `animation: spinVinyl 7s linear infinite` 旋转。这样阴影严格贴合唱片真实 alpha 边缘，且投影方向不会跟着转。

## 3. 唱臂落针与抬臂动画
- 唱臂图按与唱片 1:1 的同心尺寸比例叠加在 `.turntable-stage` 上，用 `transform-origin: 82.8% 18.8%`（转轴云台中心）在播放态（`0deg`）与暂停态（`-13deg`）之间平滑过渡。

## 4. 三栏宽度别挤爆中间黑胶
- 容器宽 `1144px` 时，左右歌词/列表抽屉列用 `minmax(270px, 326px)` + 中间 `1fr` + 唱机舞台 `386px`，保证左右卡片和黑胶唱片之间留出呼吸间隙不重叠。

## 5. 矢量图标复用与导出
- 内联 `24×24` SVG 统一来自 Figma 导出的纯净路径（已剔除热区 `<rect>`）。界面渲染可用 `currentColor` 随米白/深黑预览底色自动反白，复制/下载按钮导出时则写回 `#14181B` / `#D62828` / `#F6EFE3` 实体色值。
