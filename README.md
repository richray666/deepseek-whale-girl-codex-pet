# DeepSeek 鲸鱼娘 · Codex Pet v2

一个为 Codex 桌面端制作的非官方 DeepSeek 鲸鱼娘动态宠物。她采用深海蓝配色、鲸鱼耳鳍与尾巴、女仆装和围裙鲸鱼标记，并提供完整的 Codex v2 动画图集。

> Unofficial fan-made project. This repository is not affiliated with or endorsed by DeepSeek or OpenAI.

![DeepSeek 鲸鱼娘完整动画表](assets/contact-sheet.png)

## 特性

- Codex v2 `8 × 11` 精灵图：`1536 × 2288`，单帧 `192 × 208`。
- 9 类标准状态：待机、向右奔跑、向左奔跑、挥手、跳跃、失败、等待、运行和审查。
- 16 个顺时针视角方向：从 `000°` 向上到 `337.5°` 向左上。
- 跳跃首尾帧与待机状态保持同一比例和基线，避免起跳前先缩小。
- RGBA 透明背景，无残留色键像素。
- 已通过图集结构验证、方向盲测和最终视觉检查。

## 动画预览

| 待机 | 向右奔跑 | 向左奔跑 |
| --- | --- | --- |
| ![待机](previews/idle.gif) | ![向右奔跑](previews/running-right.gif) | ![向左奔跑](previews/running-left.gif) |
| 跳跃 | 挥手 | 等待 |
| ![跳跃](previews/jumping.gif) | ![挥手](previews/waving.gif) | ![等待](previews/waiting.gif) |
| 运行 | 审查 | 失败 |
| ![运行](previews/running.gif) | ![审查](previews/review.gif) | ![失败](previews/failed.gif) |

## 安装

在 PowerShell 中从仓库根目录执行：

```powershell
$sourceDir = Resolve-Path ".\pet\deepseek-whale-girl"
$petTarget = Join-Path $env:USERPROFILE ".codex\pets\deepseek-whale-girl"

New-Item -ItemType Directory -Path $petTarget -Force | Out-Null
Copy-Item -LiteralPath (Join-Path $sourceDir "pet.json") -Destination $petTarget -Force
Copy-Item -LiteralPath (Join-Path $sourceDir "spritesheet.webp") -Destination $petTarget -Force
```

随后彻底退出并重新打开 Codex，在宠物设置中选择 **DeepSeek鲸鱼娘**。

## 视角交互说明

![16 个视角方向](assets/look-directions.png)

`pet.json` 使用 `spriteVersionNumber: 2`，因此图集第 9、10 行可提供 16 个视角方向。

在已验证的 Codex 桌面版 `26.803.10989.0` 中，这些方向由以下位置触发：

- Codex **Computer Use** 的活动光标；
- 宠物通知回复框中的文字插入光标。

当前版本不会仅因普通 Windows 物理鼠标移动而切换视角。普通鼠标仍可用于宠物拖动、悬停和点击交互。

## 图集布局

| 行 | 状态 | 使用帧数 |
| ---: | --- | ---: |
| 0 | idle | 6 个动画帧 + 1 个中性参考帧 |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed | 8 |
| 6 | waiting | 6 |
| 7 | running | 6 |
| 8 | review | 6 |
| 9 | look `000°–157.5°` | 8 |
| 10 | look `180°–337.5°` | 8 |

## 质量验证

- 图集尺寸与 v2 行列契约：通过。
- 验证错误：`0`。
- 验证警告：`0`。
- 透明像素 RGB 残留：`0`。
- 水平方向盲测硬门槛：连续 `3/3` 通过。
- 垂直方向盲测硬门槛：连续 `3/3` 通过。
- 跳跃比例修复：通过。
- `spritesheet.webp` SHA-256：

```text
CE4935DD8F029F34A81610FD13D095662F07E8CBC8E8E1C3CB876DEDAB6FCA15
```

机器可读的脱敏结果见 [`qa/validation-summary.json`](qa/validation-summary.json)。

## 项目结构

```text
.
├── assets/                       # 完整动画表与视角检查图
├── pet/deepseek-whale-girl/     # 可直接安装的 Codex 宠物包
│   ├── pet.json
│   └── spritesheet.webp
├── previews/                     # 各状态 GIF 预览
├── qa/validation-summary.json    # 不含本机路径的 QA 摘要
├── CHANGELOG.md
└── README.md
```

## 说明

DeepSeek、Codex 及相关名称和标识归各自权利人所有。本项目是独立制作的非官方同人宠物，仅用于展示和个人桌面定制。仓库暂未附带开源许可证；除 GitHub 浏览和个人安装外，不自动授予再分发或商业使用许可。
