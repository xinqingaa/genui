# genui

> 中文学习版翻译。英文原文见 [README.md](README.md)。

`genui` 是一个 Flutter 包，用于构建由生成式 AI 模型驱动的动态、对话式用户界面。

它允许你创建一种应用：UI 不是静态预定义的，而是由 AI 根据用户对话在运行时构造出来。这样可以实现更灵活、更上下文感知、更可交互的用户体验。

这个包提供 GenUI 的核心能力。

## 功能

- **动态 UI 生成**：从生成式 AI 返回的结构化数据渲染 Flutter UI。
- **简化的对话流程**：高层 `Conversation` facade 管理与 AI 的交互循环。
- **可定制 Widget Catalog**：定义一组 AI 可以用来构建界面的 Flutter widget “词汇表”。
- **SurfaceController**：管理输入/输出 pipeline 和 UI 状态的高层 controller。
- **Parser Transformer**：`A2uiParserTransformer` 用于从文本 chunk 中稳健地解析 A2UI 消息流。
- **事件处理**：捕获用户交互，例如按钮点击、文本输入；更新客户端侧数据模型，并把状态作为下一轮上下文发回 AI。
- **响应式 UI**：当 widget 绑定的数据变化时，相关 widget 自动重建。

## 核心概念

这个包主要由以下组件组成：

1. **`Conversation`**：包的主要 facade 和入口。它封装 `SurfaceController` 与 `Transport`，管理 conversation events，并编排整个生成式 UI 流程。
2. **`Catalog`**：`CatalogItem` 的集合，定义 AI 被允许使用的 widgets。每个 `CatalogItem` 指定 widget 名称、属性数据 schema，以及渲染 Flutter widget 的 builder。
3. **`DataModel`**：集中式、可观察的动态 UI 状态 store。Widgets 会绑定到这个模型中的数据；数据变化时，只有依赖该数据的 widgets 会重建。
4. **`SurfaceController`**：运行时 engine，管理 UI surfaces 的生命周期，处理 data model 更新，并应用 A2UI 消息。
5. **`A2uiTransportAdapter`**：`Transport` 的实现，包装 `A2uiParserTransformer`，把原始文本 chunk（例如来自 LLM stream）解析成结构化 `GenerationEvent`。
6. **`A2uiMessage`**：AI 发给 UI 的消息，用于执行 `createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface` 等动作。

## 工作方式

`Conversation`、`SurfaceController` 和 `A2uiTransportAdapter` 管理完整交互循环：

1. **用户输入**：用户提供 prompt，app 调用 `conversation.sendRequest()`。
2. **调用 AI**：`Conversation` 触发 `A2uiTransportAdapter.onSend`。
3. **处理流**：app 的 `onSend` 实现调用 LLM，并把响应 chunk 传给 `A2uiTransportAdapter.addChunk()`。
4. **解析**：`A2uiTransportAdapter` 使用 `A2uiParserTransformer` 把 chunk 解析成 `TextEvent` 或 `A2uiMessageEvent`。
5. **更新 UI 状态**：`SurfaceController` 处理消息并更新 `DataModel`。
6. **UI 渲染**：监听 `SurfaceController` 的 `Surface` widgets 自动重建。
7. **用户交互**：用户操作按钮等控件触发事件，`SurfaceController` 捕获后在 `onSubmit` 上发出 `ChatMessage`。
8. **循环**：`Conversation` 监听 `onSubmit`，并自动触发下一轮 AI 请求。

```mermaid
graph TD
    subgraph "User"
        UserInput("Provide Prompt")
        UserInteraction("Interact with UI")
    end

    subgraph "GenUI Framework"
        Conversation("Conversation")
        Transport("A2uiTransportAdapter")
        SurfaceController("SurfaceController")
        Transformer("A2uiParserTransformer")
        Surface("Surface")
    end

    UserInput -- "calls sendRequest()" --> Conversation;
    Conversation -- "calls onSend" --> ExternalLLM[External LLM];
    ExternalLLM -- "returns chunks" --> Transport;
    Transport -- "pipes to" --> Transformer;
    Transformer -- "parses events" --> Transport;
    Transport -- "streams messages" --> SurfaceController;
    SurfaceController -- "updates state" --> Surface;
    Surface -- "renders UI" --> UserInteraction;
    UserInteraction -- "creates event" --> SurfaceController;
    SurfaceController -- "emits submit" --> Conversation;
    Conversation -- "loops back" --> ExternalLLM;
```

更详细的设计见 [design.md](../../docs/contributing/design.md)。

## 使用 `genui` 入门

下面的指导展示如何快速开始使用 [`genui`](https://pub.dev/packages/genui)。

### 1. 添加 `genui`

把 `genui` 添加到你的 Flutter app。官方示例通常以 `flutter create` 创建的新 app 为基础。

### 2. 配置 agent provider

`genui` 后端无关，可以连接到任何 agent provider。你只需要实现 `A2uiTransportAdapter` 的 `onSend` callback，把你的 AI service 接入框架。

1. **实现 `onSend`**：该 callback 接收一个 `ChatMessage`，返回 `Future<void>`。
2. **调用你的 AI Service**：使用你偏好的 AI client，例如 `google_generative_ai`、`firebase_vertexai` 或自定义 HTTP client。
3. **传入结果**：当 AI stream 产生文本 chunk 时，把它们传给 `A2uiTransportAdapter.addChunk()`。

### 3. 建立 agent 连接

如果你的 Flutter 项目构建到 iOS 或 macOS，需要在 `{ios,macos}/Runner/*.entitlements` 中添加以下 key，以允许出站网络请求：

```xml
<dict>
...
<key>com.apple.security.network.client</key>
<true/>
</dict>
```

然后按以下方式连接 agent：

1. 创建 `SurfaceController`。
2. 创建 `A2uiTransportAdapter`。
3. 使用 `SurfaceController` 和 `A2uiTransportAdapter` 创建 `Conversation`。

示例：

```dart
class _MyHomePageState extends State<MyHomePage> {
  late final SurfaceController _controller;
  late final A2uiTransportAdapter _transport;
  late final Conversation _conversation;

  @override
  void initState() {
    super.initState();

    _controller = SurfaceController(catalogs: [BasicCatalogItems.asCatalog()]);

    _transport = A2uiTransportAdapter(onSend: _onSendToLLM);

    _conversation = Conversation(
      controller: _controller,
      transport: _transport,
    );
  }

  Future<void> _onSendToLLM(ChatMessage message) async {
    final responseStream = myLlmClient.streamGenerateContent(message);
    await for (final chunk in responseStream) {
      _transport.addChunk(chunk);
    }
  }

  @override
  void dispose() {
    _conversation.dispose();
    _transport.dispose();
    _controller.dispose();
    super.dispose();
  }
}
```

> 学习备注：英文 README 中部分示例仍使用旧命名，例如 `CoreCatalogItems` 或旧的 `Surface` 参数形态。当前源码中核心 catalog 是 `BasicCatalogItems`，`Surface` 接收 `surfaceContext`。

### 4. 发送消息并显示 agent 响应

使用 `Conversation.sendRequest` 向 agent 发送消息。

要显示生成的 UI：

1. 监听 `Conversation` 的事件，追踪 surface 的新增和删除。
2. 对每个活跃 surface ID，构造一个 `Surface` widget。

当前源码中的核心模式可以理解为：

```dart
final surfaceContext = _controller.contextFor(surfaceId);

Surface(
  surfaceContext: surfaceContext,
);
```

### 5. 可选：把自己的 widget 加入 catalog

除了使用 `BasicCatalogItems` 提供的标准 widgets，你还可以创建自定义 widget 给 agent 生成。

#### 依赖 `json_schema_builder`

```bash
flutter pub add json_schema_builder
```

#### 创建 widget schema

每个 catalog item 都需要 schema，用于定义填充该 widget 所需的数据。

```dart
import 'package:flutter/material.dart';
import 'package:genui/genui.dart';
import 'package:json_schema_builder/json_schema_builder.dart';

final _schema = S.object(
  properties: {
    'question': S.string(description: 'The question part of a riddle.'),
    'answer': S.string(description: 'The answer part of a riddle.'),
  },
  required: ['question', 'answer'],
);
```

#### 创建 `CatalogItem`

`CatalogItem` 表示 agent 可以生成的一种 widget 类型。它把名称、schema 和 builder 函数组合在一起。

```dart
final riddleCard = CatalogItem(
  name: 'RiddleCard',
  dataSchema: _schema,
  widgetBuilder: (context) {
    final question = context.data['question'] as String? ?? '';
    final answer = context.data['answer'] as String? ?? '';

    return Container(
      constraints: const BoxConstraints(maxWidth: 400),
      decoration: BoxDecoration(border: Border.all()),
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(question, style: Theme.of(context.buildContext).textTheme.headlineMedium),
          const SizedBox(height: 8),
          Text(answer, style: Theme.of(context.buildContext).textTheme.headlineSmall),
        ],
      ),
    );
  },
);
```

#### 把 `CatalogItem` 加入 catalog

创建 `SurfaceController` 时把你的 catalog items 包进去：

```dart
final controller = SurfaceController(
  catalogs: [BasicCatalogItems.asCatalog().copyWith([riddleCard])],
);
```

#### 更新系统提示词

为了让 agent 知道什么时候使用新 widget，需要用 prompt engineering 技术（例如 one-shot 或 few-shot prompting）明确告诉它如何使用。提示词中应包含 `CatalogItem` 的名称。

## Data Model 与数据绑定

`genui` 的核心概念之一是 **`DataModel`**：它是一个集中式、可观察的动态 UI 状态 store。Widgets 不各自持有状态，而是把状态放在 `DataModel` 中。

Widgets 会绑定到模型中的数据。当模型数据变化时，只有依赖该数据的 widgets 会重建。这个能力通过传给 widget builder 的 `DataContext` 实现。

### 绑定到 DataModel

AI 发来的属性可以是直接值，也可以是特殊 JSON 对象，例如 `{ "path": "/user/name" }`，表示绑定到 data model 中的某个路径。

静态文本示例：

```json
{
  "Text": {
    "text": "Welcome to GenUI",
    "hint": "h1"
  }
}
```

图片示例：

```json
{
  "Image": {
    "url": "https://example.com/image.png",
    "hint": "mediumFeature"
  }
}
```

### 更新 DataModel

输入类 widgets，例如 `TextField`，会直接更新 `DataModel`。当用户在绑定到 `/user/name` 的输入框中输入内容时，`DataModel` 会更新，其他绑定到相同路径的 widgets 会自动重建并显示新值。

这种响应式数据流简化了状态管理，也构成了用户、UI 和 AI 之间的高带宽交互循环。

## 下一步

查看仓库中的 [examples](../../examples)。其中 [simple_chat](../../examples/simple_chat) 展示了如何定义自己的 widget `Catalog`，让 agent 生成领域专属 UI。

如果文档不清楚或缺失，请到官方仓库 [create an issue](https://github.com/flutter/genui/issues/new/choose)。

## Troubleshooting / FAQ

### 如何配置 logging？

为了观察 app 和 agent 之间的通信，可以在 `main` 方法中启用 logging。

```dart
import 'package:logging/logging.dart';
import 'package:genui/genui.dart';

final logger = configureLogging(level: Level.ALL);

void main() async {
  logger.onRecord.listen((record) {
    debugPrint('${record.loggerName}: ${record.message}');
  });

  // 其他 bindings 和 Firebase 初始化。
}
```

### macOS/iOS 最低版本报错怎么办？

Firebase 对 Apple 平台有 [minimum version requirement](https://firebase.google.com/support/release-notes/ios)，可能高于 Flutter 默认值。检查 iOS 的 `Podfile` 和 macOS 的 `CMakeLists.txt`，确保目标版本满足 Firebase 要求。
