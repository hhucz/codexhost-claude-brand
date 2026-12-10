# Claude Logo for CodexHost

一个独立的 CH Web 外观扩展：把左上角和新对话区域的 CodexHost 品牌替换为 Claude 星芒与字标，不修改宿主程序，也不依赖 Claude Style。

## 效果

- 左上角：展开和收起侧栏都使用 Claude 星芒；Claude 字标旁不再单独显示图标。
- 新对话：Claude 橙色星芒。
- 前端重新渲染后自动恢复替换效果。
- 禁用扩展时恢复 CodexHost 原始元素。

## 安装

1. 打开 CodexHost 的插件中心。
2. 选择“导入插件”→“本地文件夹”。
3. 选择本目录 `codexhost-claude-brand` 并启用 **Claude 图标**。
4. 打开或刷新 CH Web 页面。

## 范围

仅支持 **CH Web**。不修改浏览器/PWA 标题、系统通知、关于页面、Desktop 或 Windows 图标。

纯前端、无后台、无网络请求、无设置项。素材均位于 `assets/`。

这是非官方社区外观扩展，与 Anthropic 无隶属关系，也未获得其背书。

## 插件市场发布前

- 星芒与字标的来源可追溯到 [`ppt-master` 的 Anthropic 模板](https://github.com/hugohe3/ppt-master/tree/4f7419ecbfbdac71f7d65317543aba8101a08a5a/skills/ppt-master/templates/brands/anthropic)。来源可查不等于获得 Anthropic 品牌或图形再分发许可。发布前确认星芒、字标、插件图标及代码的再分发权限；未确认的素材不要放入公开源码或发布包。
- 权限确认后，在独立公开 GitHub 仓库发布正式 Release，附一个以 `manifest.json` 为根的 `claude-brand-<version>.zip`，并将 ZIP 内 `assets/icon.png` 的同字节原图另附为 `icon.png`。由仓库所有者通过 [CodexHost 扩展投稿表单](https://github.com/BytePioneer-AI/codexhost-extensions-registry/issues/new?template=submit-extension.yml) 提交仓库 URL；对应来源 ID 为 `claude-brand`。
- 用户只想替换品牌时可单开本扩展；**Claude Style -- 已整合 Logo，不要同时启用**。
