# `genui_a2a` 设计文档

> 中文学习版翻译。英文原文见 [DESIGN.md](DESIGN.md)。

## 概览

本文描述 `genui_a2a` 包的设计。它是一个 integration layer，用于把 `genui` 框架连接到实现 [A2UI Streaming UI Protocol](https://a2ui.org) 的 server。

它的主要目标是让 Flutter 应用可以根据 A2A（Agent-to-Agent）server 接收到的消息动态渲染 UI，并处理用户交互。

## 目标

为使用 `genui` 的 Flutter 应用提供一种顺畅、稳健的方式来消费 A2UI streams。它复用 `genui` 已有的 UI 渲染和状态管理能力，同时避免把核心 `genui` 包与 A2A 协议细节强耦合。

## 核心组件与设计

`genui_a2a` 的架构围绕一个核心类展开：

1. **`A2uiAgentConnector`**：封装 A2A 协议的底层细节。
   - 管理连接。
   - 构造并发送 A2A messages，包括用户输入和 UI events。
   - 接收来自 server 的 `A2AStreamEvent`。
   - 从 event 中解析 A2UI JSON message。
   - 暴露 `A2uiMessage` 和 text events stream，供应用接入 `SurfaceController`。
   - 管理 server 返回的 conversation 状态，例如 `taskId` 和 `contextId`。

## 数据流

```mermaid
graph TD
    User --> FlutterApp[Flutter Application]
    FlutterApp --> Conversation[Conversation \n genui]
    Conversation -- onSend --> A2uiAgentConnector
    A2uiAgentConnector -- A2AClient --> A2AServer[A2A Server]
    A2AServer -- A2AStreamEvent --> A2uiAgentConnector
    A2uiAgentConnector -- A2uiMessage --> FlutterApp
    FlutterApp -- pipes to --> SurfaceController[SurfaceController \n genui]
    SurfaceController -- update state --> Surface[Surface \n genui]
    Surface --> FlutterApp
    Surface -- UiEvent --> SurfaceController
    SurfaceController -- client event --> Conversation
```

1. 用户输入通过 `Conversation.sendRequest` 发送，这会触发 `onSend` callback。
2. callback 委托给 `A2uiAgentConnector`，把消息发送到 A2A server。
3. server 流式返回包含 A2UI messages 的 `A2AStreamEvent`。
4. `A2uiAgentConnector` 把这些内容解析成 `A2uiMessage` 对象。
5. 应用通过手动 pipe，把这些 messages 转发给 `SurfaceController`。
6. `SurfaceController` 处理 message，并更新 surface state。
7. 状态变化触发 `Surface` 重新渲染。
8. 用户在 `Surface` 上交互，生成 `UiEvent`；事件被 `SurfaceController` 捕获，传给 `Conversation`，再经 `onSend` 通过 `A2uiAgentConnector` 发回 server。

## 考虑过的替代方案

- **把 A2A 逻辑直接嵌入 `genui`**：被拒绝，因为这会让核心框架和特定通信协议耦合。
- **重新实现渲染逻辑**：被拒绝，因为 `genui` 已经提供了成熟的 `SurfaceController` 与 `Surface`。

最终选择单独的 integration package（`genui_a2a`），以获得更好的关注点分离。

## 总结

`genui_a2a` 提供 `A2uiAgentConnector`，它是 A2A server 与 `genui` 框架之间的 transport bridge。通过把它的输出 stream 接入 `SurfaceController`，开发者可以从 A2A backend 驱动动态 Flutter UI。

