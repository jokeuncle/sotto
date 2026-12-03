# Sotto

> *sotto voce* — 在下方，低声。
>
> 一句每日感悟，悬于桌面图标层，所有窗口之下。

Sotto 把一句日常观察放在桌面的磨砂面板上。安装后可直接使用内置句子。窗口在普通应用窗口下方，不进 Dock，也不出现在 `Cmd+Tab`。

## 设计要点

- **内容来源**：默认离线使用内置句子。开启 AI 后优先使用已登录的 Claude Code，其次是 Codex，服务不可用时使用内置句子。
- **定时更新**：默认在一天的几个时段生成内容，也可以切换为每日或手动。最近一句缓存在 `~/Library/Application Support/app.sotto.daily/daily.json`。
- **内容避重**：生成前会给 AI 一个可自由偏离的灵感起点、观察角度、语气和语言质地，并参考最近历史，避开常见格言句式和重复意象。
- **个性化**：支持风格包、生成节律、语气强度和个性化关键词。生成时，关键词和近期句子会随提示词交给你使用的 AI 服务。
- **分享卡片**：一键下载 1080×1440 极简 PNG，底部带 Sotto 安装入口，适合朋友圈传播。
- **历史回看**：保留最近内容，喜欢的句子可以回看、复用和分享。
- **轻量赞赏**：设置页内置赞赏入口，独立弹层展示，不打断主体验。
- **窗口姿态**：透明、无装饰、不抢焦点、所有 Spaces 可见、不随 Spaces 滑动、不参与 `Cmd+\``。
- **桌面位置**：按住面板左上角短横条拖动。Sotto 会记住窗口位置，保存的位置超出当前屏幕时会回到主屏右下角。
- **极简视觉**：宋体 / Noto Serif，半透明磨砂玻璃，1.4 秒淡入。

## 安装

1. 打开 [Sotto 下载页](https://github.com/jokeuncle/sotto-downloads/releases/latest)，下载 macOS DMG。
2. 打开 DMG，把 **Sotto.app** 拖到「应用程序」文件夹。
3. 预览版采用临时签名，尚未通过 Apple 公证。如果 macOS 阻止打开，确认安装包来源后，可以按 [Apple 的首次打开说明](https://support.apple.com/zh-cn/102445) 操作。
4. 首次打开后，窗口会出现在主屏右下角。按住左上角短横条可移动窗口。

想使用 AI 生成时，在设置中开启对应选项，并自行安装和登录 [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) 或 [Codex CLI](https://developers.openai.com/codex/cli)。

## 从源码构建

依赖：Rust 1.88+、Node 和 pnpm、macOS。

```sh
pnpm install
pnpm tauri dev      # 开发模式：1 秒内开窗，热重载
pnpm tauri build    # 打包：输出在 src-tauri/target/release/bundle/{macos,dmg}
```

首次 `cargo build` 会拉 Tauri 全家桶，需要几分钟。

## 配置

大部分偏好可以在应用右上角设置里调整。开发时也可以改这些位置：

| 想改什么 | 改哪里 |
|---|---|
| 提示词素材池、禁用句式、质量过滤 | `src-tauri/src/cli.rs` |
| 默认风格、节律、语气和私有关键词 | 应用内右上角设置按钮 |
| 历史记录数量 | `src-tauri/src/lib.rs` 的 `HISTORY_PROMPT_LIMIT` / `HISTORY_STORE_LIMIT` |
| 自动生成时段 | `src-tauri/src/lib.rs::SCHEDULE_SLOTS` |
| 窗口位置 | 拖动面板左上角的短横条，默认位置在 `src-tauri/src/lib.rs::restore_window_position` |
| 窗口尺寸 | `src-tauri/tauri.conf.json` 的 `windows[0].width/height` |
| 视觉样式 | `src/style.css` |

## 已知坑

- **CLI 找不到**：macOS 下 GUI app 启动时不继承 shell 的 PATH。`src-tauri/src/cli.rs::enriched_path` 已经把常见路径（`/opt/homebrew/bin`、`~/.local/bin`、`~/.cargo/bin` 等）都加进来，但如果你的 `claude` / `codex` 装在别处，需要在 `enriched_path` 里补一行。
- **icon 是占位图**：`src-tauri/icons/*` 是脚本生成的纯色光点。要换成真正的 logo，用 `pnpm tauri icon path/to/source.png` 重新生成。

## 目录结构

```
sotto/
├── index.html
├── src/
│   ├── main.js          # invoke get_today / 监听 aphorism 事件
│   └── style.css        # 极简磨砂面板
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json  # 窗口配置（transparent / decorations:false / focus:false）
│   ├── capabilities/
│   ├── icons/           # 占位图
│   └── src/
│       ├── main.rs
│       ├── lib.rs       # setup + 定时任务 + commands
│       ├── cli.rs       # claude / codex 调用 + PATH 兜底
│       ├── storage.rs   # 当日缓存
│       └── macos.rs     # NSApplicationActivationPolicyAccessory + NSWindow level
└── package.json
```
