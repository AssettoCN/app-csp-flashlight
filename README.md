# 手电筒（Flashlight）

一个用于 Assetto Corsa（Custom Shaders Patch）的轻量级 Lua 小工具，可在镜头前添加一个可实时调节的聚光灯光源，方便在暗处观察细节、辅助布置和配置赛道。

本仓库是基于 CSP 官方开源默认应用合集 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults) 中的 [`Flashlight/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/Flashlight) 拆出的独立中文汉化版。

- **上游提交**：`7b9a279919ecc44cf0903dbb30547c53d03a2561`（2026-09-09）
- **原作者**：x4fab / AC Modders Team
- **当前版本**：`1.2.3-cn.1`（对应上游 `1.2.3`）
- **开源许可**：[MIT License](./LICENSE)

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-flashlight)）。也可选择下方两种手动安装方式之一。

本独立版采用独立目录名 `csp-flashlight`（对应主脚本 `csp-flashlight.lua`），以避免覆盖 CSP 自带的原生 `Flashlight` 应用。

### 方式一：通过 Release 压缩包安装（推荐）

1. 在本仓库 [Releases](https://github.com/AssettoCN/app-csp-flashlight/releases) 页面下载最新版本的 `.zip` 压缩包（例如 `app-csp-flashlight-v1.2.3-cn.1.zip`）。
2. 将压缩包直接解压到 Assetto Corsa 游戏根目录，确保最终目录结构为：
   - `assettocorsa/apps/lua/csp-flashlight/manifest.ini`
   - `assettocorsa/apps/lua/csp-flashlight/csp-flashlight.lua`
   - `assettocorsa/apps/lua/csp-flashlight/icon.png`
   - `assettocorsa/apps/lua/csp-flashlight/LICENSE`

### 方式二：手动放置仓库文件

将本仓库根目录的 `manifest.ini`、`csp-flashlight.lua`、`icon.png` 和 `LICENSE` 复制到：

```text
assettocorsa/apps/lua/csp-flashlight/
```

## 使用说明与设置项

进入游戏后，在右侧应用栏中打开 **手电筒** 窗口即可在镜头前生成光源；隐藏或关闭窗口时，光源会自动释放。

窗口提供以下设置项：

- **颜色**：点击色块打开取色器，自定义光源颜色。
- **亮度**：调节光源强度（范围 `0`–`1000`）。
- **聚光角度**：调节聚光灯光锥张角（范围 `10.0°`–`160.0°`）。
- **锐度**：调节光斑边缘锐利程度（范围 `0.0%`–`100.0%`）。
- **范围**：调节光照与阴影的有效距离（范围 `0.0 m`–`100.0 m`）。
- **随视角移动**：点击右侧链接图标按钮，开启后光源实时跟随当前镜头位置与朝向；关闭后光源固定在当前空间位置。

## 改动与溯源

本中文独立版仅做拆仓命名调整与界面文案汉化，不改动任何上游功能逻辑、默认数值与图标。完整的上游来源与变更明细请参阅 [NOTICE.md](./NOTICE.md)。

## 许可与上游链接

- 上游仓库：<https://github.com/ac-custom-shaders-patch/app-csp-defaults>
- 上游目录：<https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/Flashlight>
- 许可证：MIT License（Copyright (c) 2023 AC Modders Team），完整条款见 [LICENSE](./LICENSE)
