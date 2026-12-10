# DS Bot 怀旧皮肤 · 葬爱粉 / QQ 2006

给 **DS Bot 0.4.9 桌面端** 做的两套怀旧窗口主题，加上配套的原创头像素材、完整版一键构建和侧栏分组补丁：

- **葬爱粉**：QQ2008 年代的空间皮——粉纸纹、Main Bot 资料卡、金色只读曲目条，浅色 / 深色各一套；
- **QQ 2006**：2006 年那只蓝色 QQ——蓝标题条、金色选中条、方头像框、硬边输入区，浅色 / 深色各一套；
- **原创像素头像**：16 张 320×320 索引色 PNG（12 张给 Bot、4 张给群），另加葬爱粉专用的 3 张主题兜底图；
- **完整版构建**：一条命令从上游固定 commit 构建出「默认葬爱粉 + 侧栏按私聊/群聊分组 + 未读头像闪烁」的客户端；
- **侧栏分组补丁**：只想改分组、不动皮肤时用的最小源码补丁（上游 PR [Fei-Craft/DS-Bot#3616](https://github.com/Fei-Craft/DS-Bot/pull/3616)）。

主题是**纯声明式**的：没有运行时代码、不碰 DOM、不改聊天数据，一个主题 = 8 色 × 浅/深 + 一段 CSS，走 DS Bot 自己的窗口界面插件机制。

## 目录

| 目录 | 内容 |
| --- | --- |
| `theme/` | 两套窗口主题：`qq2006/`、`zangai/`，以及构建 / 校验脚本（`lib.mjs`、`build.mjs`、`verify.mjs`）与 [MAPPING.md](theme/MAPPING.md) |
| `avatars/` | 16 张原创像素头像 + 预览页 + 生成器 + `verify.mjs`；`avatars/zangai/` 是葬爱粉主题内联的 3 张兜底图 |
| `tools/` | 本地头像变体工具：把你自备的 JPG 相册换成只属于你的葬爱粉主题，产出留在 `local/`（不进 Git） |
| `sidebar-types/` | 侧栏「私聊 / 群聊」自动分组的 DS Bot 0.4.9 源码补丁与说明 |
| `complete-edition/` | 完整版构建：自带皮肤与分组的一键客户端 |

每个目录都有自己的 README，细节看那里。

## 怎么用

### 一、只想换皮肤：装主题 ZIP

1. 到 **Releases** 下载 `ds-bot-zangai.zip` 或 `ds-bot-qq2006.zip`，解压（也可以直接用仓库里的 `theme/zangai/`、`theme/qq2006/`，不需要构建）。
2. 打开 DS Bot 桌面端 → **设置 → 插件 → 引擎插件 → 窗口界面插件 → 打开文件夹**。以客户端打开的 `ui-plugins` 为准，不用终端里可能属于独立 DSH 的 `$DSH_HOME`。
3. 把解压出来的主题文件夹整个复制进去，`ui-plugins/zangai/manifest.json` 旁边就是 `theme.json`，不要再套一层目录。
4. 回到 **窗口界面插件** 点 **Reload**，列表里应出现「葬爱粉」/「QQ 2006」；再到 **设置 → 外观 → 主题** 选一套。

两套可以同时装、分别选用；移出文件夹即卸载，切回默认主题不残留。细节与回滚见 [theme/README.md](theme/README.md)。

### 二、想要开箱即用：构建完整版客户端

```sh
node complete-edition/build.mjs
```

从上游 `Fei-Craft/DS-Bot` 的 `26ea17e6f12b216b5e9c3ddc1e78042bd3cc3a70`（v0.4.9）拉源码、打两个补丁、内建葬爱粉为默认皮肤、侧栏默认按类型分组，产物在 `build tree/source/app/dist-pack/`。需要 Node 22+、git、rsync，第一次构建要联网拉依赖。参数与边界见 [complete-edition/README.md](complete-edition/README.md)。

### 三、只要分组：用源码补丁

`sidebar-types/ds-bot-v0.4.9-sidebar-types.patch` 是对 DS Bot 0.4.9 源码的预览补丁：

```sh
cd /path/to/clean/DS-Bot        # 干净的 v0.4.9 checkout
git apply --check /path/to/ds-bot-v0.4.9-sidebar-types.patch
git apply /path/to/ds-bot-v0.4.9-sidebar-types.patch
```

按 DS Bot 的[源码运行说明](https://github.com/Fei-Craft/DS-Bot/blob/main/app/README.md)构建；预览时把 `DS_BOT_HOME`、`DS_BOT_WORKSPACE`、`DS_BOT_SHELL_DATA` 指向新建的隔离目录。补丁只改侧栏显示与快捷键目标，见 [sidebar-types/README.md](sidebar-types/README.md)。

## 素材与许可

- **代码 MIT**，见 [LICENSE](LICENSE)。
- **图片 CC0 1.0**：`avatars/` 里的 16 张头像、两张预览拼图、生成器，以及 `avatars/zangai/` 的 3 张主题兜底图，都是**逐像素手画**的原创作品，公开领域，可自由使用（[avatars/LICENSE](avatars/LICENSE)、[avatars/zangai/LICENSE](avatars/zangai/LICENSE)）。
- 没有任何腾讯原图、图标、字体或截图，也没有抓取任何网站素材；「QQ」「QQ 2006」是腾讯的商标，这里只用来描述一款非官方、非商业的怀旧重制。
- 完整版权、来源与商标说明见根目录 [NOTICE.md](NOTICE.md) 与 [theme/NOTICE.md](theme/NOTICE.md)。

## 自检

```sh
node --check tools/build-local-theme.mjs      # 所有 .mjs 都能过 node --check
node avatars/verify.mjs                       # 对着真实 DS Bot 代码校验头像包
node theme/verify.mjs                         # 用 DS Bot 引擎代码发现 drop-in 插件
node theme/build.mjs --check --theme zangai   # 生成物是否最新
```

校验脚本需要一份 DS Bot v0.4.9 源码 checkout，默认找与本仓库并列的 `../DS-Bot`，不在那里时用 `DS_BOT_REPO=/path/to/DS-Bot` 指定。

## 相关项目

- [scccy/dsh-y2k-themes](https://github.com/scccy/dsh-y2k-themes)：同一套怀旧皮肤的 **DSH 窗口皮肤**（Web 端），本仓库的配色与几何来自它。
- [scccy/ds-bot-random-avatars](https://github.com/scccy/ds-bot-random-avatars)：DS Bot 的**随机头像 / 葬爱名称**插件。