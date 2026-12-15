# NOTICE / 上游溯源与改动说明

## 上游信息

- **上游仓库**：<https://github.com/ac-custom-shaders-patch/app-csp-defaults>
- **上游目录**：`Flashlight/`（<https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/Flashlight>）
- **固定提交**：`7b9a279919ecc44cf0903dbb30547c53d03a2561`（2026-09-09）
- **上游作者**：x4fab / AC Modders Team
- **上游许可证**：MIT License（`Copyright (c) 2023 AC Modders Team`，完整原文保留于仓库根目录 `LICENSE`）

## 本仓库改动清单

1. **主脚本重命名**：将上游 `Flashlight.lua` 重命名为 `csp-flashlight.lua`，以满足 CSP 要求主 Lua 文件名与所在 app 目录名一致的规范。
2. **独立目录与显示名**：将安装目录名定为 `csp-flashlight`、应用及窗口显示名改为 `手电筒`，避免与 CSP 内置 `Flashlight` 发生路径覆盖。
3. **`manifest.ini` 更新**：
   - `[ABOUT] NAME`：`Flashlight` → `手电筒`
   - `[ABOUT] AUTHOR`：`x4fab` → `x4fab / AssettoCN 汉化`
   - `[ABOUT] VERSION`：`1.2.3` → `1.2.3-cn.1`
   - `[ABOUT] DESCRIPTION`：`A tiny tool adding a light source in front of a camera, might help in configuring track.` → `一个在镜头前添加光源的小工具，可能有助于布置和配置赛道。`
   - `[ABOUT] URL`：`https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/Flashlight` → `https://github.com/AssettoCN/app-csp-flashlight`
   - `[WINDOW_...] NAME`：`Flashlight` → `手电筒`
   - 完整保留 `[CORE]`（含 `LAZY = FULL` 与全部上游注释）及 `[WINDOW_...]` 其余字段。
4. **`csp-flashlight.lua` 用户可见 UI 文案汉化**（保留所有格式占位符、符号、ImGui ID 与 `storage` 键）：

| 原文 | 中文 |
| --- | --- |
| `Color` | `颜色` |
| `Brightness: %.2f` | `亮度: %.2f` |
| `Spot: %.1f°` | `聚光角度: %.1f°` |
| `Sharpness: %.1f%` | `锐度: %.1f%` |
| `Range: %.1f m` | `范围: %.1f m` |
| `Move with camera` | `随视角移动` |

5. **未改动项**：
   - 未修改任何脚本逻辑、默认参数、数值范围、`ac.storage` 键名、函数名及 ImGui ID（`##brightness`、`##spot`、`##sharpness`、`##range`）。
   - `icon.png` 与上游提交 `7b9a279919ecc44cf0903dbb30547c53d03a2561` 中的 `Flashlight/icon.png` 逐字节一致。
   - `LICENSE` 与上游根目录 `LICENSE` 逐字节一致。
