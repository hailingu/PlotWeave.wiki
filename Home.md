# PlotWeave

**在一张画布上，把故事编成剧本。**

PlotWeave 是面向短剧创作者的 macOS 可视化创作工具。用节奏、场景、对白、分支、分镜与图片组织故事，完善分集与设定，再将创作成果导出。

## 可以做什么

- **构建故事**：六类节点与剧情连线，在画布上浏览整体结构、分支和多结局。
- **组织创作**：分集与大纲、角色和地点设定、参考图片与素材管理。
- **整理画布**：拖动、多选、自动排布、六方向对齐和网格吸附，支持撤销与重做。
- **可选 AI**：自配 Provider 和模型，在项目内对话、预览并执行修改，或为图片节点生成参考图。
- **交付剧本**：导出 Markdown 与分镜附录，可选创作大纲；JSON 保留结构和资产引用。

## 开始使用

1. 按[[快速上手]]完成准备，创建自己的短剧或打开内置合成示例“午夜出租车”。示例用于展示创作流程。
2. 在画布中添加并连接场景、对白等节点，使用大纲组织分集。
3. 完善角色、地点、分镜和素材，检查保存状态，再预览并导出剧本。

## 当前版本

| 项目 | 状态 |
| --- | --- |
| 源码版本 | [v0.3.0](https://github.com/hailingu/PlotWeave/releases/tag/v0.3.0)，仅源码 tag 与自动归档，无二进制安装包 |
| 当前应用 | SwiftUI/AppKit 原生界面与 Swift 服务，WKWebView 中运行 React Flow 画布 |
| 保留基线 | Tauri / React / Rust，用于既有宿主与合同回归；原生应用不链接 Rust |
| 支持平台 | macOS 26.0+；Windows 不受支持，Linux 未验证 |

AI 需要自行配置服务和密钥，可能产生服务费用。JSON 不包含媒体文件或独立 AI 会话，不能当作完整备份，目前也无 JSON 导入入口。视频制作、资产收藏回库尚未实现，VoiceOver 不受支持。完整限制见 [v0.3.0 发布说明](https://github.com/hailingu/PlotWeave/blob/main/docs/releases/v0.3.0.md)。

## 页面导航

| 页面 | 内容 |
| --- | --- |
| [[快速上手]] | 创作流程、源码获取与构建入口 |
| [[架构概览]] | 当前原生应用、React 画布与保留的 Tauri/Rust 基线 |
| [[开发工作流]] | develop / main、PR、CI 与源码发布 |
| [[质量门禁]] | 提交门禁、按范围推送、ub-mode 和证据 |
| [[数据模型]] | 项目、设定、资产与导出边界 |
| [[测试策略]] | 前端、Rust、原生验证与人工验收范围 |
| [[文档地图]] | 产品、设计、开发与版本文档入口 |

## 关键链接

- [产品 README](https://github.com/hailingu/PlotWeave/blob/main/README.md) · [用户上手指南](https://github.com/hailingu/PlotWeave/blob/main/docs/guide/quick-start.md) · [源码发布](https://github.com/hailingu/PlotWeave/releases)
- [反馈问题](https://github.com/hailingu/PlotWeave/issues) · [拉取请求](https://github.com/hailingu/PlotWeave/pulls) · [CI](https://github.com/hailingu/PlotWeave/actions)

本 Wiki 是使用入口与文档导览。发布能力以版本 tag 的 README、发布说明和源码为准；开发中的变更见 [develop](https://github.com/hailingu/PlotWeave/tree/develop)。同步日期：2026-11-04。
