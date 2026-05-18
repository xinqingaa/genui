# `genui` 包实现设计

> 中文学习版翻译。英文原文见 [design.md](design.md)。

本文概述 `genui` 包的架构、目标和实现方式。

## 目的

`genui` 包为 Flutter 应用提供核心框架，用于构建由大语言模型（LLMs）驱动的动态生成式用户界面。它允许开发者创建对话式 UI：界面不是静态预定义的，而是 AI 根据用户 prompt 和对话流程实时构造出来。

这个包提供了管理动态 UI 状态、与 AI 模型交互、定义 UI widget 词汇表、渲染 UI surfaces 所需的核心组件。

## 设计目标

1. **解耦**：把 stream 的来源（LLM）和消费者（UI）分离。
2. **灵活**：任何 string stream 都可以驱动 UI，例如 WebSocket、本地模型、mock、HTTP stream。
3. **简单**：减少开始渲染 A2UI 内容所需的样板代码。
4. **双向性**：保留 client-to-server `Action`（事件）和 `ToolCall` 支持。

## 架构

`genui` 采用解耦、事件驱动的架构，把 UI 展示、transport 和状态管理层分开。这样开发者可以使用自己的 LLM 或后端服务，同时复用 GenUI 的渲染能力。

核心数据流如下：

![Architecture](../assets/architecture.svg)

## 类图

![Class Diagram](../assets/class-diagram.svg)

## 1. Transport Layer（`lib/src/transport/` 与 `lib/src/interfaces/`）

这一层处理从 LLM 原始文本输入到解析后的 UI 事件的 pipeline。

- **`Transport`**：定义发送和接收消息的接口契约。
- **`A2uiTransportAdapter`**：默认 `Transport` 实现。它管理输入 stream（`addChunk`）、解析 pipeline，并与 `Conversation` 通信。它使用 `A2uiParserTransformer` 解析 stream。
- **`A2uiParserTransformer`**：稳健的 stream transformer，可以解析混合了普通文本和 A2UI JSON 消息的 stream。它负责 buffering、validation，并把原始 string 转换成结构化 `GenerationEvent`。

## 2. UI State Management Layer（`lib/src/engine/`）

这是包的中枢神经系统，负责编排所有生成式 UI surfaces 的状态。

- **`SurfaceController`**：动态 UI 的核心状态管理器。它维护所有 active UI surfaces 的 map，每个 surface 由一个 `SurfaceDefinition` 表示。AI 通过结构化 A2UI 消息与它交互，controller 通过 `handleMessage()` 处理。它暴露 `SurfaceUpdate` stream，例如 `SurfaceAdded`、`ComponentsUpdated`、`SurfaceRemoved`，让应用能响应变化。它也拥有 `DataModel`，用于管理 widget 状态，并实现 `SurfaceHost`，为 `Surface` widgets 提供 `SurfaceContext`。

## 3. UI Model Layer（`lib/src/model/`）

这一层定义表示动态 UI 和 conversation 的数据结构。

- **`Catalog` 与 `CatalogItem`**：定义可用 UI 组件 registry。`Catalog` 保存一组 `CatalogItem`；每个 `CatalogItem` 定义 widget 名称、数据 schema 和渲染 builder。
- **`A2uiMessage`**：sealed class，表示 AI 发送给 UI 的命令。主要子类型：
  - `CreateSurface`：开始渲染一个 surface，指定 root component，并可选择要求 client 发送 data model（`sendDataModel`）。
  - `UpdateComponents`：向 surface 添加或更新 components。
  - `UpdateDataModel`：修改某个 surface 的 `DataModel`。
  - `DeleteSurface`：请求删除一个 surface。
- **`SurfaceDefinition` 与 `UiEvent`**：`SurfaceDefinition` 表示一个可渲染 UI tree，包括 root widget 和 widget definitions map。`UiEvent` 表示用户交互；`UserActionEvent` 用于触发提交给 AI 的事件，例如 button tap。
- **`ChatMessage`**：表示 conversation 中的不同消息类型，例如用户消息、AI 文本消息、tool response、AI UI 消息、internal message、用户 UI 交互消息。
- **`DataModel` 与 `DataContext`**：`DataModel` 是集中式、可观察的 key-value store，保存 UI 的动态状态。Widgets 获得的是 `DataContext`，它是 `DataModel` 的一个 scoped view，知道当前 widget 所处的数据路径。这样 widget 可以订阅 data model 变化并响应式重建。数据和 UI 结构分离是整个架构的核心原则。

## 4. Widget Catalog Layer（`lib/src/catalog/`）

这一层提供开箱即用的通用 UI widgets。

- **`SurfaceContext`**：scoped interface，提供访问特定 UI surface 状态与行为的能力。它由 `SurfaceHost` 创建，例如 `SurfaceController`。
- **`SurfaceHost`**：管理多个 surfaces，并提供 `SurfaceContext` 的接口。
- **`basic_catalog.dart`**：定义 `BasicCatalogItems`，包括 `AudioPlayer`、`Button`、`Card`、`CheckBox`、`Column`、`DateTimeInput`、`Divider`、`Icon`、`Image`、`List`、`Modal`、`ChoicePicker`、`Row`、`Slider`、`Tabs`、`Text`、`TextField`、`Video` 等基础组件。
- **Widget 实现模式**：每个核心 widget 通常遵循 `CatalogItem` 模式：schema 定义、类型安全的数据访问、`CatalogItem` 实例，以及 Flutter widget 实现。

## 5. UI Facade Layer（`lib/src/facade/`）

这一层提供更容易构建生成式 UI 应用的高层 widgets 和 controllers。

- **`Conversation`**：包的主要入口。这个 facade 封装 `SurfaceController` 和 `Transport`，管理 conversation loop，隐藏 transport 与 engine 之间事件管道的复杂性。
- **`Surface`**：负责从 `SurfaceDefinition` 递归构建 UI tree 的 Flutter widget。它监听 `SurfaceContext` 的更新，并在定义变化时重建。

## 6. Primitives Layer（`lib/src/primitives/`）

这一层包含包内通用基础工具。

- **`logging.dart`**：提供可配置 logger（`genUiLogger`）。
- **`simple_items.dart`**：定义 `JsonMap` 等简单类型别名。
- **`constants.dart`**：共享常量，例如 `basicCatalogId`。
- **`cancellation.dart`**：简单取消 token 模式。

## 7. Direct Call Integration

英文设计文档提到了 `lib/src/facade/direct_call_integration/`，用于更直接地和 AI model 交互，可能绕过部分 `Conversation` 高层抽象。

> 学习备注：当前仓库源码结构在持续演进，部分旧路径可能已调整。阅读时应以 `packages/genui/lib/src/` 下的实际文件为准。

## 详细 API 参考

### Core & Entry Points

#### `lib/genui.dart`

**目的**：包的主入口，导出所有 public API。  
**用途**：在 app 中导入该文件即可访问 GenUI 类。

```dart
import 'package:genui/genui.dart';
```

#### `lib/src/transport/a2ui_transport_adapter.dart`

**目的**：通过 **Streaming Text** 与 GenUI 交互的主要 transport 实现。  
**用途**：适合“和 LLM 聊天”的场景，模型输出的 stream 可能混合 markdown、普通文本和 JSON block。

```dart
final transport = A2uiTransportAdapter(
  onSend: (msg) => myLLMClient.sendMessage(msg),
);

llmStream.listen((chunk) => transport.addChunk(chunk));
```

`A2uiTransportAdapter` 关键 API：

- `void addChunk(String text)`：传入 LLM 文本 chunk。
- `void addMessage(A2uiMessage message)`：直接传入原始 A2UI message，例如来自 tool output。
- `Stream<String> incomingText`：剥离 UI JSON block 后的文本内容 stream。
- `Stream<A2uiMessage> incomingMessages`：解析后的 A2UI message stream。
- `void dispose()`：关闭 streams 并清理资源。

#### `lib/src/engine/surface_controller.dart`

**目的**：处理结构化 A2UI messages 的核心 engine。  
**用途**：当你已经有结构化数据，而不是原始文本时，可以直接使用它。常见场景：

1. **Tool Use / Function Calling**：LLM 返回已解析的 JSON arguments。
2. **非 LLM 后端**：server 直接发送标准 JSON payload，例如 WebSocket。
3. **静态或调试内容**：渲染硬编码 component 示例，例如 catalog gallery。

```dart
final controller = SurfaceController(catalogs: [myCatalog]);

controller.handleMessage(
  UpdateComponents(surfaceId: 'main', components: [...]),
);
```

`SurfaceController` 关键 API：

- `Stream<ChatMessage> get onSubmit`：用户交互或表单提交 stream。
- `Stream<SurfaceUpdate> get surfaceUpdates`：surface 变化事件 stream。
- `SurfaceContext contextFor(String surfaceId)`：获取某个 surface 的 scoped context。
- `void handleMessage(A2uiMessage message)`：处理 create、update、delete surface 等消息。
- `void handleUiEvent(UiEvent event)`：处理来自 surface 的 UI 事件。
- `void dispose()`：清理资源。

#### `SurfaceHost`

定义 surface manager 与后端逻辑交互的契约：

- `Stream<SurfaceUpdate> get surfaceUpdates`
- `SurfaceContext contextFor(String surfaceId)`

#### `SurfaceContext`

定义 `Surface` 如何与单个 surface 的后端状态交互：

- `String get surfaceId`
- `ValueListenable<SurfaceDefinition?> get definition`
- `DataModel get dataModel`
- `Catalog? get catalog`
- `void handleUiEvent(UiEvent event)`

#### `lib/src/widgets/surface.dart`

**目的**：渲染动态 UI surface 的 Flutter widget。  
**用途**：放在 app 中你希望显示 AI 生成 UI 的位置。

```dart
Surface(
  surfaceContext: myHost.contextFor('main-surface'),
);
```

`Surface` 会读取 `SurfaceDefinition`，找到隐式 root component（通常 id 为 `root`），并递归构建整棵 Flutter widget tree。

#### `lib/src/facade/conversation.dart`

**目的**：管理带 GenUI 支持的 chat conversation 的高层抽象。  
**用途**：构建 chat app，让 view 绑定到消息列表。

```dart
final conversation = Conversation(
  controller: myController,
  transport: myTransport,
);
```

`Conversation` 关键 API：

- `ValueListenable<ConversationState> get state`
- `Stream<ConversationEvent> get events`
- `Future<void> sendRequest(ChatMessage message)`

## Data Models & Protocol

### `lib/src/model/data_model.dart`

**目的**：GenUI surfaces 的响应式 data store。  
**用途**：管理组件之间共享的状态。

`DataModel` 关键 API：

- `void update(DataPath path, Object? contents)`：更新数据。
- `ValueNotifier<T?> subscribe<T>(DataPath path)`：订阅某个路径变化。
- `T? getValue<T>(DataPath path)`：读取一次性静态值，不订阅。
- `void Function() bindExternalState<T>(...)`：把外部 `ValueListenable` 绑定到 data model。
- `void dispose()`：释放资源。

`DataPath` 表示 `/user/name` 这样的绝对路径或相对路径。

`DataContext` 是 `DataModel` 的 scoped view，供 widgets 使用。

### `lib/src/model/ui_models.dart`

**目的**：UI definition 与事件的核心模型。

- `SurfaceDefinition`：一个 surface 的状态，包括 `catalogId`、components map 和 theme。
- `UiEvent` / `UserActionEvent`：用户触发的事件。
- `Component`：单个 widget 实例的数据类，包括 type、id、properties。

### `lib/src/model/a2ui_message.dart`

**目的**：定义 A2UI 协议中的消息。  
**用途**：解析 server 响应。

`A2uiMessage` 是 sealed class，子类包括：

- `CreateSurface`
- `UpdateComponents`
- `UpdateDataModel`
- `DeleteSurface`

`A2uiMessage.fromJson(JsonMap json)` 用于解析任意 A2UI message。

### `lib/src/model/generation_events.dart`

**目的**：与生成过程相关的事件，例如 token、tool、text。  
**用途**：监控来自 LLM 的 stream。

子类型包括 `TextEvent` 和 `A2uiMessageEvent`。

### `lib/src/model/a2ui_client_capabilities.dart`

**目的**：描述 client 支持的 catalogs。  
**用途**：发送 client capabilities 给 server 或 LLM。

### `lib/src/model/a2ui_schemas.dart`

**目的**：提供常见数据类型和 validation 的预定义 JSON schemas。  
**用途**：更简洁地定义 `CatalogItem` schema。

## Catalogs & Component Infrastructure

### `lib/src/model/catalog.dart`

**目的**：表示一组 `CatalogItem`。  
**用途**：把 widgets 分组并提供给 `SurfaceController`。

关键能力：

- `Schema get definition`：生成完整 catalog JSON schema，供 LLM 使用。
- `Widget buildWidget(...)`：基于 context 构建 widget。
- `Catalog copyWith(List<CatalogItem> newItems)`：添加或替换 items。
- `Catalog copyWithout(Iterable<CatalogItem> itemsToRemove)`：移除 items。

### `lib/src/model/catalog_item.dart`

**目的**：定义单个 UI component 类型。  
**用途**：创建自定义 components。

```dart
final myItem = CatalogItem(
  name: 'MyWidget',
  dataSchema: S.object(...),
  widgetBuilder: (context) => MyWidget(...),
);
```

`CatalogItem` 包含：

- `name`
- `dataSchema`
- `widgetBuilder`
- `exampleData`
- `isImplicitlyFlexible`

`CatalogItemContext` 是传给 `widgetBuilder` 的 context，包含 `data`、`dataContext`、`buildChild`、`dispatchEvent`、`surfaceId` 等。

### `lib/src/catalog/basic_catalog.dart`

**目的**：定义 `BasicCatalogItems`，提供标准 A2UI components。  
**用途**：使用 `BasicCatalogItems.asCatalog()` 为 `SurfaceController` 获取一个开箱即用的 catalog。

```dart
final controller = SurfaceController(
  catalogs: [BasicCatalogItems.asCatalog()],
);
```

标准 catalog items 包括：

- `audioPlayer`
- `button`
- `card`
- `checkBox`
- `choicePicker`
- `column`
- `dateTimeInput`
- `divider`
- `icon`
- `image`
- `list`
- `modal`
- `row`
- `slider`
- `tabs`
- `text`
- `textField`
- `video`

## Utilities & Helpers

### `lib/src/transport/a2ui_parser_transformer.dart`

**目的**：把原始文本 chunk 解析成 `GenerationEvent` 的 stream transformer。  
**用途**：把 LLM 文本 stream 接到 `SurfaceController`。

它处理 JSON block 提取、括号平衡和混合文本。

### `lib/src/utils/json_block_parser.dart`

**目的**：从可能很混乱的 LLM 输出中稳健地提取 JSON。  
**用途**：即使 JSON 周围有 markdown 或不完整输出，也尽量解析。

### `lib/src/widgets/widget_utilities.dart`

**目的**：数据绑定和 widget 辅助工具。  
**用途**：从 data path 或 literal 创建 `ValueNotifier`，或者只在值非空时构建子 widget。

### `lib/src/primitives/logging.dart`

内部 logging，主要入口是 `genUiLogger`。

### `lib/src/widgets/fallback_widget.dart`

通用 fallback widget，用于在 GenUI 区域内显示错误或 loading。

## Tooling & Integrations

### `lib/src/development_utilities/catalog_view.dart`

**目的**：用 catalog item 的 example data 可视化 catalog。  
**用途**：开发和调试自定义 catalog。

## 测试与验证策略

解耦架构要求每一层都能独立验证，同时也要验证整体系统。测试策略分为 **Dart Unit Tests** 和 **LLM Evals**。

### 1. Dart Unit Tests

框架组件有单元测试覆盖。新增功能或修复问题时，PR 应添加新测试，并修复受影响的既有测试。

### 2. LLM Evals & Validation

因为“后端”可以是任意 LLM，所以必须验证模型能可靠地产生有效 A2UI commands。项目通过专用 evaluation framework 衡量模型是否能正确“说”A2UI 协议。

#### 评估目标

测量不同模型在标准 prompts 下的 “A2UI Compliance Rate”，并长期追踪结果。理想目标是在 Gemini、ChatGPT、Claude 等基础模型上，使框架至少 95% 的时间生成有效 A2UI commands。

#### 评估方法

1. **Dataset**：一组 `(Prompt, Expected UI Structure)` 对。
   - 示例：`Create a login form` -> 期待 `CreateSurface`，并包含 username/password `TextField` 与 `Button(Login)`。
2. **Execution**：
   - 发送 prompt + 标准 system instructions。
   - 捕获输出 stream。
3. **Validation Metrics**：
   - **Syntax Validity**：输出是否为有效 JSON。
   - **Protocol Compliance**：是否符合 A2UI schema，例如正确 message type、`version: "v0.9"`。
   - **Logic Correctness**：生成 UI 是否匹配意图，例如登录表单是否真的有 password field。
   - **Round-Trip Validity**：是否能被 `A2uiMessage.fromJson` 成功解析。

#### CI Integration

- 在 PR 上运行轻量 eval subset，捕获 system prompt 或 schema 回归。
- 每晚运行完整 eval suite，跟踪模型表现。

