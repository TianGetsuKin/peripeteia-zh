# Peripeteia · 简体中文补丁 R1（测试版）

适用 Windows Steam 版 [Metanoia 20261218.16429](https://store.steampowered.com/news/app/1437760/view/1852363463738170)（Build 27509147）。游戏版本号在主菜单左下角。

**[下载中文覆盖包 · ZIP · 232.6 MiB](https://github.com/TianGetsuKin/peripeteia-zh/releases/download/r1-beta/Peripeteia-ZH-R1-beta-B27509147.zip)**　·　[发布页](https://github.com/TianGetsuKin/peripeteia-zh/releases)

只需下载上面的 ZIP，页面底部的 Source code 可以忽略。

## 安装

1. 退出游戏。在 Steam 库右键游戏，选「管理 → 浏览本地文件」。
2. 备份存档和 `Peripeteia_Data` 文件夹。解压补丁，把「覆盖到游戏目录」里的 `Peripeteia_Data` 复制到 `Peripeteia.exe` 旁边，合并并替换同名文件。
3. 从 Steam 启动。主菜单出现「新游戏」「读取存档」就装好了。

## 这版改了什么

- 适配 12 月 18 日的 Metanoia 热修，校订了对话、任务选项、物品说明和教学提示。
- 同步了任务奖励与拾取提示，补译机关状态、身体部位和快速存读档提示。
- 沿用原汉化的终端、地图和告示等 107 张中文贴图，补齐了 349 个字形。

## 实测范围

Windows 实测了开局教学、背包、植入体、日志和笔记。重开游戏后能读回教学关存档，F10 快存和 F11 快读可用。之后补改的教学和界面提示已核对写入结果。

读档日志里有敌人持枪状态等字段的读取警告，教学关能继续操作。建议多留一份存档。中后期存档、通关和 Steam Deck 尚未验证。

## 常见问题

**为什么键位设置还有英文？**  游戏用这些名称识别按键。包里有《键位速查》，默认左 Ctrl 蹲下，C 打开植入体轮盘。

**能接着用旧存档吗？**  补丁不改存档位置。旧档可能保留原来的角色名称。建议备份后另存一份。存档在 `%USERPROFILE%\AppData\LocalLow\Ninth Exodus\Peripeteia\EASaves`。

**没变中文或启动报错怎么办？**  先检查有没有多套一层文件夹。仍有问题时，在 Steam 的「属性 → 已安装文件」里验证游戏文件完整性，核对版本后重新覆盖。

**怎么还原？游戏更新后还能用吗？**  退出游戏，恢复备份或验证游戏文件完整性即可。游戏更新后请先核对版本，等适配对应版本的补丁再装。

[反馈问题](https://github.com/TianGetsuKin/peripeteia-zh/issues)时，附上游戏版本、所在关卡和截图，方便定位。

## 致谢

感谢 [Eakissa 的 Peripeteia-CN](https://github.com/Eakissa/Peripeteia-CN/releases)。本版基于其 v0.5.0 的中文译文和贴图，由 TianGetsuKin 使用 OpenAI Codex 辅助适配与校订。非官方补丁，需自备游戏。Noto Sans SC 字体许可随包附上。
