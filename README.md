<img src="src/main/resources/static/slogan.jpg" alt="b"/>

# thief-book-idea

一款 IntelliJ IDEA 插件，让你在 IDE 里悄悄看小说——"摸鱼神器" Thief-Book 的 IDEA 版。灵感来自 [Thief-Book](https://github.com/cteams/Thief-Book)（PC 端 / VS Code 版）。

## 效果图

### 设置页

<img src="src/main/resources/static/setting.png" alt="setting" width="400" />

### 阅读窗口

<img src="src/main/resources/static/main.png" alt="main" width="800" />


## 💰 赞助 / 推荐
#### ☁️ [雨云 — 国内便宜稳定的云服务器，首月 5 折](https://www.rainyun.com/MjY0MzY1_)
500M 带宽，高仿物理机，云服务器**15 元起**，通过此链接注册首月 5 折。

## 功能特性

- **IDE 内阅读**：底部工具窗口展示小说内容，无需切出 IDE
- **自定义阅读体验**：字体、字号、每页行数、行间距均可配置
- **热键翻页**：默认 `Ctrl+1` 上一页 / `Ctrl+2` 下一页，可在设置中修改
- **老板键**：默认 `Ctrl+3`，一键隐藏阅读窗口，随时摸鱼
- **进度记忆**：阅读进度实时保存，下次打开自动续读
- **跳页**：在进度栏输入行号回车即可跳转
- **EPUB 支持**：自动解包 epub 正文，左侧目录可点击跳转章节，正文插图等比缩放显示
- **上下滚动**：正文溢出时阅读区自动出现滚动条，随窗口大小自适应
- **编码自动识别**：支持 UTF-8（含 BOM）/ GBK / ANSI，切书自动重新检测
- **后台读取**：翻页、跳页、刷新均不阻塞 IDE
- **离线朗读**：一键朗读小说，读完自动翻下一页续读；可选系统语音、实时调整语速，全程离线（Windows SAPI / macOS `say` / Linux `espeak-ng`）

## 安装

### 方式一：JetBrains 插件市场（推荐）

`File | Settings | Plugins | Marketplace`，搜索 **thief-book** 安装，重启 IDE。

市场地址：[thief-book-idea](https://plugins.jetbrains.com/plugin/15442-thief-book-idea)

### 方式二：本地安装

1. 从 [GitHub Releases](https://github.com/yisier/thief-book-idea/releases) 下载 `thief-book-idea-<version>.zip`
2. `File | Settings | Plugins`，点击齿轮按钮 → `Install Plugin from Disk...`，选择下载的 zip
3. 重启 IDE

## 使用方式

1. 打开设置：`File | Settings | Other Settings | Thief-Book Config`
2. 在设置页选择一本 **txt / epub** 小说文件，按需调整字体、字号、每页行数、行间距与热键
3. 点击 `OK` 保存设置
4. 点击 IDE 底部工具窗口 `thief-book` 标签打开阅读窗口
5. 点击窗口左上角的 **刷新按钮** 加载书本，开始阅读

> 切换书本或修改设置后，只需再点一次刷新按钮即可生效，**无需重启 IDE**。

### 阅读窗口操作

| 操作 | 方式 |
| --- | --- |
| 上一页 / 下一页 | 点击 `PREV` / `NEXT` 按钮，或按 `Ctrl+1` / `Ctrl+2`（可自定义） |
| 跳页 | 在进度栏输入行号后回车 |
| 播放 / 停止朗读 | 点击 `Play` / `Stop` 按钮，或按 `Ctrl+4`（可自定义） |
| 老板键 | 按 `Ctrl+3`（可自定义）隐藏窗口，再按一次恢复 |
| 恢复窗口 | 误关窗口后，`Window` 菜单 → `Show Thief` |

### 设置项说明

| 设置项 | 说明 | 默认值 |
| --- | --- | --- |
| 书本路径 | 选择要阅读的 txt / epub 文件 | 无 |
| 字体 | 阅读区字体，可选"系统默认"跟随 IDE | 系统默认 |
| 字号 | 阅读区字体大小 | 14 |
| 每页行数 | 每页显示的行数 | 1 |
| 行间距 | 行与行之间的间隔 | 0 |
| 上一页热键 | 上一页快捷键 | Ctrl+1 |
| 下一页热键 | 下一页快捷键 | Ctrl+2 |
| 老板键 | 隐藏/显示阅读窗口 | Ctrl+3 |
| 朗读热键 | 播放 / 停止朗读 | Ctrl+4 |

> 朗读语音与语速在阅读窗口顶部的下拉框中直接选择，无需重启，实时生效。

> 说明：旧版设置页曾提供"精简模式"（隐藏翻页按钮），当前版本未实现，仅为历史遗留字段。

## 常见问题

**1. 小说出现乱码？**
插件会自动识别 UTF-8（含 BOM）/ GBK / ANSI 编码；若仍乱码，可新建一个 UTF-8 编码的空白 txt 文件，把书本内容复制进去再重新选择。

**2. 字体显示异常？**
阅读区字体请选择系统中真实存在的字体，Windows 推荐微软雅黑。

**3. 热键可以自定义吗？**
可以。进入 `Thief-Book Config` 设置页，点击热键输入框后直接按下想要的组合键即可（按 Backspace 清除）。

## 从源码构建

要求 JDK 17（路径见 `gradle.properties`）：

```
./gradlew buildPlugin   # 打包插件，产物在 build/distributions/thief-book-idea-<version>.zip
./gradlew runIde        # 启动本地沙箱 IDEA 调试插件
```

最低兼容 IntelliJ Platform 2023.3（build 233）。

## 更新记录

### V0.1.9（2026-12-30）

- 修复 EPUB 目录点击总是跳到书前目录页、到不了实际章节的问题
- 新增项目启动时默认启用老板键选项（感谢 [@lfceky](https://github.com/lfceky) 的 PR #48）

### V0.1.8（2026-11-23）

- 修复同时打开多个项目时，各项目阅读器状态互相覆盖、旧项目老板键失灵的问题（每个项目独立实例，感谢 [@lfceky](https://github.com/lfceky) 的 PR #46）
- 老板键仅在当前聚焦的项目窗口生效，项目关闭时自动注销全局键盘监听
- 取不到项目主窗口时不做焦点过滤，避免老板键失效

### V0.1.7（2026-11-23）

- 修复书库有多本书、且当前书不是列表第一本时，应用设置后翻页/老板键全部失效的问题
- 修复老板键隐藏期间后台刷新会把小说正文刷回阅读区、看起来像老板键没生效的问题
- 修复 EPUB 目录高亮总是跳到末尾：目录项不带片段时按标题在全书内顺序定位，目录与章节文件对应错误也能逐条命中
- 翻页/刷新后台任务异常时不再让 busy 卡住，避免后续翻页、跳页无响应

### V0.1.6（2026-09-10）

- 新增**离线朗读（TTS）**功能：一键 Play/Stop，一页读完自动翻下一页续读
- 朗读热键默认 `Ctrl+4`，可在设置页自定义；老板键隐藏窗口时一并停止朗读
- 阅读窗口可选系统语音、实时调整语速（朗读中即时生效）
- Windows 走 SAPI 语音，macOS 走系统 `say`，Linux 走 `espeak-ng`，全程离线

### V0.1.5（2026-08-14）

- EPUB 正文支持图片显示：自动解包图片并等比缩放渲染
- 阅读区支持上下滚动：正文溢出时自动出现滚动条，随窗口大小自适应

### V0.1.4（2026-08-11）

- 新增 EPUB 电子书支持：自动解包正文并复用现有翻页/进度逻辑
- EPUB 阅读界面左侧显示目录，点击可跳转到对应章节
- 支持多本 txt 书本切换，在设置页管理书库并快速切书
- 重构设置界面布局并优化字体配置功能

### V0.1.3（2026-08-10）

- 修复未选择书本时保存设置导致 IDE 报错的问题

### V0.1.2（2026-08-10）

- 翻页/跳页/刷新的文件读取改为后台线程执行，不再阻塞 UI
- 替换已废弃 API（ServiceManager、ContentFactory.SERVICE）
- 缓存系统字体列表，避免每次打开设置页重复枚举
- 刷新时仅在切书或未统计时全量扫描行数，避免大文件重复扫描
- 改用 Gradle 构建（org.jetbrains.intellij），最低兼容 IntelliJ Platform 2023.3 (build 233)

## License

[MIT](LICENSE)
