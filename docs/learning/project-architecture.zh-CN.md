# 当前项目架构总览

本文用于学习 `flutter/genui` 当前仓库的结构和源码入口。

## 顶层目录

```text
genui/
  packages/       可发布或可复用的 Dart/Flutter packages
  examples/       示例应用
  dev_tools/      开发期工具和可视化工具
  tool/           仓库维护工具、发布工具、测试工具
  docs/           官方文档、设计文档、学习笔记
```

## 核心包

### `packages/genui`

核心 Flutter GenUI 框架。

它负责：

- 定义 `Catalog` / `CatalogItem`
- 解析 A2UI message
- 管理 `SurfaceController`
- 管理 `DataModel`
- 渲染 `Surface`
- 提供基础 catalog widgets

优先阅读文件：

- `packages/genui/lib/genui.dart`
- `packages/genui/lib/src/model/catalog_item.dart`
- `packages/genui/lib/src/model/catalog.dart`
- `packages/genui/lib/src/catalog/basic_catalog.dart`
- `packages/genui/lib/src/model/a2ui_message.dart`
- `packages/genui/lib/src/engine/surface_controller.dart`
- `packages/genui/lib/src/widgets/surface.dart`

### `packages/a2ui_core`

A2UI 协议核心模型和处理逻辑。

它更偏协议层和模型层，适合理解：

- A2UI message envelope
- catalog abstraction
- surface model
- data model
- message processor

优先阅读文件：

- `packages/a2ui_core/lib/src/core/messages.dart`
- `packages/a2ui_core/lib/src/core/catalog.dart`
- `packages/a2ui_core/lib/src/processing/processor.dart`

### `packages/genui_a2a`

把 `genui` 接到 A2A/A2UI server 的 integration package。

它适合理解：

- agent server 如何把 UI message stream 发给 Flutter
- `A2uiAgentConnector` 如何桥接 server 与 `SurfaceController`
- A2A client、HTTP/SSE transport、stream parser 的分工

优先阅读文件：

- `packages/genui_a2a/lib/src/a2ui_agent_connector.dart`
- `packages/genui_a2a/lib/src/a2a/client/a2a_client.dart`
- `packages/genui_a2a/lib/src/a2a/client/sse_transport.dart`
- `packages/genui_a2a/lib/src/a2a/client/http_transport.dart`

### `packages/json_schema_builder`

Dart JSON Schema builder 和 validator。

GenUI 用它给每个 `CatalogItem` 描述可接受的数据结构。这个包是“AI 可安全调用组件”的关键之一，因为 schema 是协议边界的重要部分。

优先阅读文件：

- `packages/json_schema_builder/lib/json_schema_builder.dart`
- `packages/json_schema_builder/lib/src/schema/schema.dart`
- `packages/json_schema_builder/lib/src/schema/object_schema.dart`
- `packages/json_schema_builder/lib/src/schema_validation.dart`

### `packages/genai_primitives`

生成式 AI 应用的通用 primitive types。

当前根 `pubspec.yaml` 备注里提到它没有纳入 workspace，以避免 circular dependencies 和不相关更新。学习时可以把它理解为消息、parts、tool definition 等通用模型层。

优先阅读文件：

- `packages/genai_primitives/lib/src/chat_message.dart`
- `packages/genai_primitives/lib/src/tool_definition.dart`
- `packages/genai_primitives/lib/src/parts/parts.dart`

## 示例和工具

### `dev_tools/catalog_gallery`

catalog 可视化工具。适合第一阶段运行，因为它不要求你先理解完整 agent 流程。

学习目标：

- 一个 catalog item 如何通过 example data 被渲染
- `Surface` 如何递归构建组件树
- 标准组件长什么样

### `dev_tools/composer`

用于编写、预览 sample 的开发工具。适合理解 A2UI JSON 与渲染结果之间的对应关系。

### `examples/simple_chat`

最适合理解 `Conversation`、`A2uiTransportAdapter`、`SurfaceController` 三者如何串联。

学习目标：

- 用户消息如何进入 `Conversation`
- LLM stream 如何变成 A2UI messages
- 用户 UI 交互如何回到 AI

### `examples/verdure`

更完整的 A2A 示例，包含 Flutter client 与 server。适合在理解 `genui` 核心后再看。

## 一张心智图

```mermaid
graph TD
  LLM["LLM / Agent Server"] --> Transport["A2uiTransportAdapter / A2uiAgentConnector"]
  Transport --> Message["A2uiMessage"]
  Message --> Controller["SurfaceController"]
  Controller --> Registry["Surface Registry"]
  Controller --> DataModel["DataModel"]
  Registry --> Surface["Surface Widget"]
  Surface --> Catalog["Catalog"]
  Catalog --> Item["CatalogItem"]
  Item --> FlutterWidget["Flutter Widget"]
  FlutterWidget --> Event["UiEvent"]
  Event --> Controller
```

## 学习时最重要的边界

### 协议边界

AI 输出的不是 Dart 代码，而是 A2UI JSON message。

### 能力边界

AI 只能使用 catalog 中注册的组件和函数。

### 数据边界

组件状态存放在 `DataModel`，并通过 `DataPath` / `DataContext` 访问。

### 渲染边界

真正执行 Flutter 代码的是你本地写好的 `CatalogItem.widgetBuilder`，不是 AI 生成代码。

