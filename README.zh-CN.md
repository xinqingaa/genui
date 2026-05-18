# Flutter 生成式 UI SDK（genui）

> 中文学习版翻译。英文原文见 [README.md](README.md)。

`genui` 是一个 Flutter 库，帮助开发者把交互式的生成式 UI 轻松加入应用。

你可以先观看官方的 [Getting started with GenUI](https://www.youtube.com/watch?v=nWr6eZKM6no) 视频，快速了解这个包的整体思路。

[<img src="docs/assets/genui_intro_video_still.png" alt="GenUI Intro video still" height="500">](https://www.youtube.com/watch?v=nWr6eZKM6no)

## 状态：高度实验性

这是一个高度实验性的包，API 可能会变化，而且有时会大幅变化。官方欢迎通过 [issue](https://github.com/flutter/genui/issues/new/choose) 提供反馈。

## 摘要

Flutter GenUI SDK 的目标是帮助你把 LLM 输出的静态“文字墙”，替换成动态、可交互、图形化的 UI。

它使用基于 JSON 的格式，从你已有的 widget catalog 中组合 UI。这样一来，对话或 agent 交互可以变成更丰富、更直观的体验。UI 中的状态变化会更新客户端侧的数据模型，并反馈给 agent，从而形成高带宽的人机交互循环。

换句话说，GenUI 想解决的问题不是“让 AI 写 Flutter 代码”，而是“让 AI 在受控协议内选择和组合你允许它使用的组件”。

## 高层目标

- **提高用户交互带宽**：让用户直接操作数据和控件，而不是只阅读大段文本，从而更快、更直观地完成任务。
- **对开发者简单易用**：能够接入现有 Flutter 工作流、设计系统和 widget catalog。
- **推动 agent-human UX 前进**：减少 agent 和 UI 层之间的自定义中间件，让基于 UI 的 agent 交互更容易落地。

## 功能

- 支持多种 agent 和 LLM provider
- 支持 A2UI
- 标准 UI catalog
- 自定义 widgets
- 数据绑定
- Chat UX
- Canvas UX

## 使用场景

- **给聊天机器人加入图形化 UI**：例如 LLM 不再用文字描述产品列表，而是渲染一个可交互的产品轮播；不再要求用户手动输入所有答案，而是渲染 slider、checkbox 等控件。
- **动态组合 UI**：agent 可以根据用户请求即时生成完整表单，比如用户说“帮我订一张机票”，agent 可以组合出 slider、date picker、text field 等控件。

## 观感

<img src="docs/assets/genui_example_demo.gif" alt="GenUI Demo" height="500">

上面的 GIF 展示了 GenUI 如何启用动态、可交互的 UI 生成，而不是传统 AI coding agent 那种输出文本描述或代码。

### 核心区别

这个 UI 不是以代码形式生成的，而是在运行时基于开发者项目中的 widget catalog 生成。

<img src="docs/assets/genui_features_breakdown.png" alt="GenUI Features Breakdown" height="600">

## 实现目标

- **接入你的 LLM**：结合你选择的 LLM 和后端，在传统文本之外加入图形化 UI 响应。
- **利用你的 Widget Catalog**：用你已有且精心设计的 widgets 渲染 UI，保持品牌和设计一致性。
- **交互式状态反馈**：widget 状态变化会发回给 LLM，让 UI 真正影响 agent 的下一步行为。
- **框架无关**：可以接入你选择的 agent library 或 LLM framework。
- **基于 JSON**：使用简单开放的 UI 定义标准，不依赖专有格式。
- **跨平台 Flutter**：运行在 Flutter 支持的平台上，包括 mobile、iOS、Android、Web 等。
- **Widget 组合**：支持嵌套 layout 和组件组合，用于复杂 UI。
- **基础布局**：支持由 LLM 驱动的基础 layout 生成。
- **任意模型**：只要模型能生成结构化 JSON，就可以接入。

## 连接 AI agent

`genui` 框架设计上是后端无关的。你可以使用任意 AI SDK 生成内容，例如 `google_generative_ai`、`dartantic_ai` 或 `firebase_vertexai`。框架提供了类似 `A2uiTransportAdapter` 的 adapter，用来接收 AI 响应并渲染。

如果你的自定义 agent server 实现了 A2UI 协议，可以使用 `genui_a2a` 包。

## 包结构

| Package | 说明 | Version |
| :--- | :--- | :--- |
| [genui](packages/genui/) | 使用 Generative UI 的核心框架。 | [![pub package](https://img.shields.io/pub/v/genui.svg)](https://pub.dev/packages/genui) |
| [genui_a2a](packages/genui_a2a/) | 提供 **`A2uiAgentConnector`**，用于连接实现 [A2UI protocol](https://a2ui.org) 的 server。适合接入自定义 agent 后端。 | [![pub package](https://img.shields.io/pub/v/genui_a2a.svg)](https://pub.dev/packages/genui_a2a) |
| [genai_primitives](packages/genai_primitives/) | 一组技术无关的生成式 AI 原始类型和数据结构。 | [![pub package](https://img.shields.io/pub/v/genai_primitives.svg)](https://pub.dev/packages/genai_primitives) |
| [json_schema_builder](packages/json_schema_builder/) | 完整的 Dart JSON Schema 包，支持校验；核心框架用它定义 widget 数据结构。 | [![pub package](https://img.shields.io/pub/v/json_schema_builder.svg)](https://pub.dev/packages/json_schema_builder) |

### 依赖关系

这个图展示了包之间的依赖，以及 examples 如何使用它们。

```mermaid
graph TD
  dev_tools/catalog_gallery --> genui
  examples/simple_chat --> genui
  dev_tools/composer --> genui
  examples/verdure --> genui_a2a
  genui_a2a --> genui
  genui --> genai_primitives
  genai_primitives --> json_schema_builder
```

## A2UI 支持

Flutter Gen UI SDK 内部使用 [A2UI protocol](https://a2ui.org) 表示 UI 内容。[genui_a2a](packages/genui_a2a/) 包让 Flutter GenUI SDK 可以作为 A2UI 后端 agent 生成 UI 的 renderer，类似 A2UI 仓库中维护的其他 renderer。

当前 Flutter Gen UI SDK 支持 A2UI v0.9。

## 入门

请阅读 [genui getting started guide](packages/genui/README.md#getting-started-with-genui)。

## Skills

这个仓库包含给 agentic coding tools 使用的 [skill files](packages/genui/skills/)。它们可以复制到 agent 偏好的位置，也可以通过 [`skills`](https://www.npmjs.com/package/skills) 包安装：

```bash
npx skills add https://github.com/flutter/genui/tree/main/packages/genui/skills
```

## 约束

这个仓库要求 Flutter 版本 `>=3.35.7`。

学习本仓库时，建议使用较新的 stable 版本，例如 `3.41.9`。

## 官方正在思考的方向

- **Genkit Integration**：集成 Genkit。
- **ADK Plugin**：提供开箱即用的 ADK 集成。
- **Expanded LLM Framework Support**：官方支持更多 LLM framework。
- **Streaming UI**：支持随着 LLM 流式输出逐步渲染 UI 组件。
- **Full-Screen Composition**：支持 LLM 驱动整个 app screen 的组合和导航。
- **A2A Agent Support**：支持 A2A agent 交互。
- **Dart Bytecode**：未来可能支持 Dart Bytecode，以获得更强的动态能力。

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

