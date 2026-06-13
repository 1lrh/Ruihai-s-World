# ruihai的小世界

面向 Android 的个人内容收集、整理、备忘与回顾应用。目标是把跨平台收藏转化为可回看、可实践、可复盘的个人知识记录。

## 当前里程碑

`Day 001 / 2026-05-27` 已提供可运行的高保真交互原型：

- `主页 / 整理`：内容时间轴、关键词搜索、分类筛选、实践状态操作。
- `收集`：快速保存卡、分类/标签/备注/重要程度录入、系统文本分享预填。
- `备忘录`：清晨规划、今日待办、夜间复盘录入与本地保存。
- `回顾`：历史回顾卡、实践确认、遗忘曲线节点和周报信息面板。
- `数据层`：Room 本地持久化的收藏、待办与每日记录表。

尚未完成的真实服务能力包括 Claude API 分类、相机/录像媒体文件保存、WorkManager 通知调度和报告图片导出；界面中的对应区块是后续实现入口。

## 技术栈

- Java + Android 原生 View
- MVVM 风格状态层 + Repository
- Room + WorkManager 依赖基础
- `minSdk 26` / `targetSdk 34`
- 包名：`com.ruihai.world`

## 构建

本机配置使用 JDK 17 与 Android SDK 34：

```powershell
$env:JAVA_HOME='D:\Android\androidstudio\android-studio\jbr'
.\gradlew.bat :app:assembleDebug
```

截图与开发记录见 [`docs`](docs) 目录。`Day 001` 已按原子界面增量补录 `001` 至 `028` 的真实模拟器截图，索引见 [`docs/screenshots/2026-05-27-sequential-reconstruction/README.md`](docs/screenshots/2026-05-27-sequential-reconstruction/README.md)。

