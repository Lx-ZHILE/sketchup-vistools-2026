# VisTools 2026

SketchUp 2021–2026 显隐工具：按标签或图元快速孤立、隐藏、冻结与解冻。

基于 [Dana Woodman / Daniel A. Rathbun 的 VisTools](https://github.com/DanRathbun/sketchup-vistools)（MIT License）更新适配，保留全部 7 个命令与原作者版权声明。独立命名空间 `IntrepidBear::VisTools2026`，可与旧版 VisTools 并存不冲突。

## 安装（单文件版，最简单）

1. 下载本仓库的 `VisTools2026.rb`
2. 复制到 SketchUp 的 Plugins 目录：
   - Windows：`%AppData%\SketchUp\SketchUp 2026\SketchUp\Plugins\`
   - macOS：`~/Library/Application Support/SketchUp 2026/SketchUp/Plugins/`
3. 重启 SketchUp

图标与简/繁中文语言词条已全部内嵌在单个 `.rb` 文件中，首次加载时自动把图标生成到系统临时目录，无需额外文件夹或图片资源。

安装后入口：**扩展程序 → 显隐工具 2026**（工具栏与右键菜单中也有入口）。

## 功能

| 命令 | 作用 |
|---|---|
| 孤立标签 | 选中一个或多个物体 → 只显示它们所在标签，隐藏其他标签；支持标签文件夹 |
| 隐藏标签 | 隐藏所选物体所在的标签 |
| 孤立图元 | 隐藏未选中的其他图元（线/面/组/组件） |
| 隐藏图元 | 隐藏选中的图元 |
| 冻结组/组件 | 锁定并隐藏所选组/组件，编辑其他物体时不会被误碰 |
| 解冻全部 | 解锁并显示所有被冻结的组/组件（含嵌套） |
| 显示全部 | 显示所有标签、标签文件夹和图元，保留已冻结对象 |

所有操作均为一次 `Ctrl+Z` 可撤销的模型操作。

## v2.0.0 更新内容

- 修复 `active_path` 为 `nil` 时的崩溃（顶层未进入组编辑时）
- 改用 `active_entities`，在组/组件编辑上下文内正确工作
- 适配 SketchUp 2020+ 标签（Tag）与 2021+ 标签文件夹（LayerFolder）
- 隔离前自动切到默认标签，去除原版「当前标签除外」的限制
- 递归处理嵌套组/组件的冻结与显示，带循环引用去重；冻结对象内部不误显
- 简繁中文术语更新为「标签 / 孤立 / 冻结」，菜单改用 `Extensions`
- 单实体可见性设置失败时跳过，避免整批操作回滚
- 单文件自包含打包：内嵌全部语言词条与 14 个工具栏图标

## 使用前提

按 SketchUp 规范，标签应分配给**组/组件**，线和面保持在「未标记 / Untagged」。若模型中的物体未分标签，「孤立标签」无法按标签区分。

## 许可与致谢

MIT License，见 `LICENCE.txt`。

- 原始作者：Dana Woodman（v1.0–v1.1.0）
- 后续维护：Daniel A. Rathbun（v1.2.0+）
- 简体中文初版翻译：Xiao Long (guanjin)
- 图标：Wireframe Mono Icons by Gentleface.com

2026 适配版为社区再分发版本，未改动原作者的许可证与版权声明。
