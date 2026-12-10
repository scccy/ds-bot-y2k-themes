# NOTICE · 版权、来源与商标

本仓库（`ds-bot-y2k-themes`）从 [dsh-y2k-themes](https://github.com/scccy/dsh-y2k-themes) 拆出，只包含 DS Bot 桌面端这一层。

## 代码

- `theme/`、`avatars/`、`tools/`、`sidebar-types/`、`complete-edition/` 下的 `.mjs`、`.js`、`.json`、`.patch`、
  `theme.css`、HTML 预览页与文档：本项目原创，随仓库根 [LICENSE](LICENSE)（MIT，
  Copyright (c) 2026 y2k-agent-themes contributors）发布。
- 配色与几何（标题栏渐变、金色选中条、方头像框、输入区硬边框）由本项目作者在
  [dsh-y2k-themes](https://github.com/scccy/dsh-y2k-themes) 的 `src/palettes.js`（MIT）里手工改写为 DS Bot
  主题 token，没有复制任何第三方代码。
- `theme/verify.mjs`、`avatars/verify.mjs`、`tools/verify-local-theme.mjs` 在运行时 `import` 本机 DS Bot
  源码 checkout 里的模块（`app/engine/ui-plugins.js`、`ds-bot/src/host/avatar.js` 等，Apache-2.0，
  DeepSeek）用于校验，不复制、不再分发其代码。
- `sidebar-types/` 与 `complete-edition/patches/` 是对 DS Bot 0.4.9 源码的**补丁文件**（diff），
  内含少量被修改的上游代码行，按上游 Apache-2.0 使用；补丁不包含上游完整文件。
- `complete-edition/build.mjs` 在构建时从 `https://github.com/Fei-Craft/DS-Bot.git` 拉取固定 commit，
  仓库本身不附带 DS Bot、Electron 或 Office 运行时报文。

## 图片素材

- `avatars/bot/`、`avatars/group/`、`avatars/preview/` 与 `avatars/generate.mjs`、`avatars/manifest.json`：
  **CC0 1.0**，见 [avatars/LICENSE](avatars/LICENSE)。
- `avatars/zangai/`（`chief.png`、`bot.png`、`group.png`、缩略图、预览页、生成器、校验脚本）：
  **CC0 1.0**，见 [avatars/zangai/LICENSE](avatars/zangai/LICENSE)。这三张图被 `theme/zangai/theme.json`
  在构建时内联成 `data:` URI，因此主题包内也含这三张 CC0 图片。
- 全部为自己的原创像素画：没有腾讯的位图头像、等级图标、表情、界面截图或字体，没有从任何网站抓取素材。
- 字体只写系统字体栈（`Tahoma → PingFang SC → Microsoft YaHei → Hiragino Sans GB`），不附带字体文件。
- 葬爱粉里的签名 `[寫完 Skill 就忘記妳]` 与曲目条文字 `许嵩 - 玫瑰花的葬礼` 是**静态装饰文字**，
  不含歌词、不含音频、不会播放任何东西；歌名与歌手名仅作年代氛围的描述性引用，权利归其各自权利人。

更细的逐目录说明：[theme/NOTICE.md](theme/NOTICE.md)。

## 商标

- 「QQ」「QQ 2006」是腾讯控股有限公司的商标。这里仅用于**描述**一款非官方、非商业的怀旧重制主题，
  不代表腾讯，也未获腾讯背书或授权。
- 「DeepSeek」「DeepSeek Harness」「DS Bot」归其各自权利人所有。本仓库是第三方插件与补丁，
  不是 DS Bot 官方组件。
- 再分发本仓库内容时，请保留本 NOTICE 与上述商标说明。

## 免责

主题只改颜色、边框、圆角与字体等外观，不改 DS Bot 的行为、权限、数据或安全界面；补丁与完整版构建
按源码运行说明自行构建、自行承担风险。全部内容按 MIT / CC0「as is」提供，不附带任何担保。