# 羊蹄山之魂 · PS5 菜单简体中文补丁

[Ghozt910 原项目](https://github.com/Ghozt910/Mount-Yotei) · [英文说明](README.en.md) · [中文词表](zh-CN/strings.json) · [功能对照](FEATURE-STATUS.md)

本分支为上游 **v0.1.5b** 提供简体中文菜单源码补丁。适配目标为 **PPSA26344 / 02.002.000**。中文版本尚未在主机上验证字体和排版。

| 页面 | 内容 |
| --- | --- |
| 角色 | 生命与防护、战斗与瞄准、潜行、移动、技法、角色效果 |
| 背包 | 金钱、资源（含幽灵花）、弹药、装备解锁、商店货品 |
| 自动 | 自动战斗、Ghozt 行者（自动寻路） |
| 世界 | 时间、天气、地图 |
| 其他 | 镜头、望远镜缩放、传送 |
| 设置 | 菜单外观、屏幕显示、按键设置、画面 |

## 获取中文源码

上游将源码单独放在[发行页](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.5b)。下载其中的 `Mount-Yotei-v0.1.5b-source.zip` 并解压。上游预编译 ELF 仍是英文版。

在本分支根目录执行以下命令，把示例路径换成解压后的实际路径。输出目录必须尚不存在。

```sh
python zh-CN/translate.py "work/ghost-menu" "中文补丁"
```

将生成目录中的七个文件按文件名合并到源码副本的 `work/ghost-menu`。然后按[构建说明](BUILDING.md)重新生成界面（`bash work/ghost-menu/build.sh`，再 `bash work/ghost-menu/verify.sh`）。

## 翻译范围

- 已翻译 262 条：`menu-model.h`（菜单标签与说明）、`menu-help.h`（帮助文字）、`inventory-names.h`（资源名）、`inventory-menu.h`（状态提示）、`weapon-catalog.h`（武器名与说明）、`auto-fight-text.h`（自动战斗状态）、`ghozt-walker.h`（Ghozt 行者状态）
- 未翻译：`unlock-catalog.h` 的物品名与描述（游戏内置装备名）、后端通知、日志与图片内文字
- 词表可编辑；转换器会核对源文件版本（`zh-CN/files.json`），原始文件不会被直接覆盖

专名按社区习惯暂译（Atsu → 笃，Spirit → 灵力，Ghost Stance → 战鬼架势，Ghost Flowers → 幽灵花，Ghozt Walker → Ghozt 行者）。部分功能仍属实验性，使用物品或修改前请备份存档。

[按键及注意事项](HOW-TO-LOAD.md) · [更新记录](RELEASE-NOTES.md) · [致谢](CREDITS.md) · [第三方声明](THIRD-PARTY-NOTICES.md) · [许可证](LICENSE)

## 上游英文版预览

![原版主菜单](main-menu.png)

项目代码采用 GPL-3.0-or-later，第三方资源遵循各自条款。此项目与游戏开发商及平台方无隶属关系。
