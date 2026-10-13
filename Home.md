# PlotWeave

**PlotWeave** 是一款面向短剧创作者的可视化桌面工具：它把剧本、场景、角色、道具和剧情分支放到同一张可编辑画布中，让创作者直观看见故事结构、组织多线叙事，并将成果导出为可继续加工的文档。

## 可以做什么

- 在无限画布上创建、编辑、连接和整理场景、桥段与对白节点，编排多线剧情、反转与多结局。
- 集中管理角色、场景、道具等设定，并与剧情节点关联，保证跨场景引用一致。
- 多选节点六方向对齐、22 单位网格吸附；对齐、拖动与方向键移动均支持撤销重做。
- 导出 Markdown 剧本（含分镜附录）与结构化 JSON（完整节点、分支、设定与资产引用）。
- 画布内 AI 文生图（角色垫图、场景底图、分镜关键帧），生成结果保存为项目资产；需自行配置兼容的 AI Provider。

## 当前状态

| 线索 | 状态 |
| --- | --- |
| 最新发布 | [v0.2.0](https://github.com/hailingu/PlotWeave/releases/tag/v0.2.0)（2026-10-02，仅源码归档，未提供安装包）：画布编辑、分支叙事、设定管理、Markdown/JSON 导出、对齐吸附、首版 AI 文生图 |
| 应用基线 | Tauri + React/TypeScript + React Flow 前端，Rust 后端（`src/`、`src-tauri/`、`crates/`） |
| 原生迁移（进行中） | `native/` 下的 SwiftUI/AppKit 应用：Swift 承接业务界面与存储、素材、偏好、密钥、模型服务；React Flow 保留画布，运行于 WKWebView；原生应用不链接 Rust 与历史 C ABI |

支持平台仅为 **macOS**；不支持 Windows，Linux 亦无本仓库的构建与测试覆盖。

## 页面导航

| 页面 | 内容 |
| --- | --- |
| [[快速上手]] | 平台与工具链要求、环境搭建、常用命令 |
| [[架构概览]] | 仓库布局、四个代码区、原生应用架构 |
| [[开发工作流]] | 分支与 PR 模型、持续集成、提交规范、发布流程 |
| [[质量门禁]] | 版本化 Git 钩子、完整质量门、覆盖率与 SonarQube、尺寸上限 |
| [[数据模型]] | ProjectDocument v1、主题索引、加载归一化 |
| [[测试策略]] | 前端 / Rust / 原生三端测试与架构守卫 |
| [[文档地图]] | `docs/` 全量导览与议题规范 |

## 关键链接

- [仓库](https://github.com/hailingu/PlotWeave) · [议题](https://github.com/hailingu/PlotWeave/issues) · [拉取请求](https://github.com/hailingu/PlotWeave/pulls) · [发布](https://github.com/hailingu/PlotWeave/releases) · [CI](https://github.com/hailingu/PlotWeave/actions)
- [README.md](https://github.com/hailingu/PlotWeave/blob/dev/README.md)（产品介绍与源码运行） · [AGENTS.md](https://github.com/hailingu/PlotWeave/blob/dev/AGENTS.md)（全仓库贡献政策） · [开发工作流文档](https://github.com/hailingu/PlotWeave/blob/dev/docs/development/workflow.md)

> 本 Wiki 是仓库文档的导览与概览，不是权威来源：完整内容以 [`dev` 分支](https://github.com/hailingu/PlotWeave/tree/dev)下的 [README](https://github.com/hailingu/PlotWeave/blob/dev/README.md) 与 [`docs/`](https://github.com/hailingu/PlotWeave/tree/dev/docs) 为准，Wiki 随演进同步更新。
