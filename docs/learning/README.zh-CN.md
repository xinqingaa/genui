# GenUI 学习目录

这个目录用于沉淀个人学习笔记、架构理解和源码阅读路线。

它和官方文档分开：官方文档用于同步 upstream；这里用于保存你自己的理解、路线图、图解和实验记录。这样后续从官方仓库拉取更新时，更不容易和个人学习内容产生冲突。

## 建议阅读顺序

1. [项目架构总览](project-architecture.zh-CN.md)
2. [多包工作区模式](multi-package-workspace.zh-CN.md)
3. 根目录 [README.zh-CN.md](../../README.zh-CN.md)
4. `genui` 包 [README.zh-CN.md](../../packages/genui/README.zh-CN.md)
5. `genui` 设计文档 [design.zh-CN.md](../contributing/design.zh-CN.md)
6. `genui_a2a` 设计文档 [DESIGN.zh-CN.md](../../packages/genui_a2a/DESIGN.zh-CN.md)

## 学习主线

GenUI 的核心不是“AI 生成 Flutter 代码”，而是：

```text
AI/Agent
  -> 受约束的 A2UI JSON 协议
  -> A2uiMessage
  -> SurfaceController
  -> SurfaceDefinition + DataModel
  -> Surface
  -> CatalogItem builder
  -> Flutter Widget
```

学习时建议一直围绕三个问题：

- AI 被允许调用什么？
- 协议如何限制 AI 的输出？
- Flutter 端如何把协议消息安全地变成 UI？

## 建议实践

- 先运行 `dev_tools/catalog_gallery`，理解 catalog item 如何被渲染。
- 再运行 `examples/simple_chat`，理解 conversation loop。
- 最后看 `examples/verdure` 和 `packages/genui_a2a`，理解 A2A/A2UI server 如何驱动 Flutter UI。

