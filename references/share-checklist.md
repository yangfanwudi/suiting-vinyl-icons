# 开源发布与小红书分发清单

## GitHub Pages 发布（纯静态零依赖）

1. **只保留干净资源**：`index.html`、`icons/`（21 个 SVG）、`assets/`（透明唱片与唱臂 PNG）、`previews/`（展示图）、`README.md`、`LICENSE`（MIT）、`.gitignore`，整包控制在 `3 MB` 左右。
2. **不要带进去的文件**：原始大体积 `.mp4` 录屏、第三方参考截图、带个人实名或缓存视频的 `.fig` 副本。
3. **建仓推送**：
   - 首次提交前先设置真实 `git config user.name` 和 `git config user.email`（否则 commit 会失败或无法关联 GitHub 头像）。
   - 用 `gh repo create <repo-name> --public --source=. --remote=origin --push` 一键推上 `main`。
4. **开启 Pages**：
   - 仓库 `Settings -> Pages`（中文翻译页「设置 -> 页面」）→ Branch 选 `main` / `/ (root)` → Save（不要点底下的企业版试用）。
   - 如果主站 `username.github.io` 绑过自定义域名（例如 `hub.vocabfan.online`），新项目会自动挂在 `自定义域名/<repo-name>/` 下，等待 1 分钟以页面顶部 `Visit site` 显示的最终地址为准；支持的话勾选 `Enforce HTTPS`。

## 小红书文案与发链技巧

### 去 AI 味文案原则
- 不用「沉浸式 / 赋能 / 极致体验 / 视觉盛宴 / 高级感拉满」等堆词。
- 不贴冗长参数表或满屏 emoji；用自然口语说清楚「做了什么、为什么合并成三态开关、加了什么小动效」。

### 防吞链接回复（无 `https://` 协议头）
- **推荐纯文本搜仓库名 / 去协议域名**：
  > 整理放到 GitHub 开源啦，直接搜 **`用户名/仓库名`** 就能看到全套 21 个 SVG 图标；也可以进 **`域名/仓库名`** 在线点开黑胶交互版试玩和自取～
- 避免在评论或私信连续高频发完整 URL 或「加微 / 领链接」敏感词。
