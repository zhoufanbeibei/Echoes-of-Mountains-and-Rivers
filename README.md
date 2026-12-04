# 山川的回响 · Unity 灾害情境教育游戏

《山川的回响》是一款以灾害教育为主题的剧情交互游戏。玩家通过对话、情境选择和知识问答推进故事，在不同避险决策后看到环境、角色状态和剧情反馈的变化。

项目由团队完成，我担任第二负责人并承担主要游戏开发工作。公开仓库包含 Unity 工程，发布页提供可导入资源包、Windows 版和 Android APK。

## 核心玩法

- 通过对话节点推进灾害情境。
- 在关键节点选择行动方案。
- 在知识问答中提交答案并获得反馈。
- 根据选择更新角色状态、任务状态和剧情分支。
- 使用环境、雨幕、落叶和角色反馈呈现灾害氛围。
- 支持 Windows 和 Android 构建版本。

## 技术栈

- Unity 2022.3
- C#
- UGUI
- TextMeshPro
- Unity 场景、Prefab、Scriptable 数据和自定义脚本

## 运行方式

### 直接运行构建版本

从 [Releases](https://github.com/zhoufanbeibei/Echoes-of-Mountains-and-Rivers/releases/tag/unity-project-2026-07-13) 下载：

- Echos.zip，完整解压后运行 Windows 可执行文件。
- default.apk，安装到 Android 设备。

### 打开 Unity 工程

1. 安装 Unity 2022.3。
2. 下载并解压 ShanchuanDeHuixiang_UnityProject.zip。
3. 用 Unity Hub 添加解压后的工程目录。
4. 打开项目中的场景文件，点击 Play 运行。

发布页还提供 Echoes-Assets.unitypackage，用于把已整理的 Assets 资源导入另一个 Unity 工程。

## 工程结构

~~~text
unity-project/Assets/
├── Scenes/                 游戏场景
├── Scripts/                游戏逻辑与状态管理
├── UI/                     界面、对话和问答资源
├── Art/                    角色、场景和效果资源
└── TextMesh Pro/           字体与文本资源
~~~

## 开发关注点

- 通过状态管理连接选择、对话、问答和结果反馈。
- 用统一 UI 锚点适配 Windows 和 Android 屏幕。
- 在切换场景和重新开始游戏时重置角色状态。
- 将剧情节点和选择结果拆开，方便调整故事流程。
- 用实际构建版本检查输入、UI 和场景切换。

## 发布文件

| 文件 | 用途 |
| --- | --- |
| ShanchuanDeHuixiang_UnityProject.zip | 可用 Unity Hub 打开的工程 |
| Echoes-Assets.unitypackage | 可导入其他工程的资源包 |
| Echos.zip | Windows 构建版本 |
| default.apk | Android 构建版本 |

这是用于灾害教育的交互作品，游戏中的选择反馈服务于教学和叙事。实际灾害发生时，应以当地应急部门和官方预警信息为准。

