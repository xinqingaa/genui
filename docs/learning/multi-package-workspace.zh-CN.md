# 多包工作区模式学习笔记

本文用于理解当前仓库的 Dart/Flutter 多包工作模式。

## 根 `pubspec.yaml`

根目录的 `pubspec.yaml` 定义了一个 monorepo workspace：

```yaml
name: genui_monorepo
publish_to: none

environment:
  sdk: ">=3.10.0 <4.0.0"
  flutter: ">=3.35.7 <4.0.0"

workspace:
  - dev_tools/catalog_gallery
  - dev_tools/composer
  - examples/simple_chat
  - examples/verdure/client
  - packages/a2ui_core
  - packages/genui
  - packages/genui_a2a
  - packages/json_schema_builder
  - tool/e2e
  - tool/fix_copyright
  - tool/release
  - tool/test_and_fix
```

这意味着这些子项目共享同一个 workspace resolution。大多数子包中都有：

```yaml
resolution: workspace
```

## 为什么这样组织

这个仓库同时包含：

- 可发布的 packages
- 示例 app
- 开发工具
- 仓库维护工具
- 端到端测试工具

如果每个包都完全独立维护依赖版本，会很容易出现版本漂移。workspace 的价值在于让多个包在同一套依赖解析下协作开发。

## 包之间的依赖关系

```mermaid
graph TD
  dev_tools/catalog_gallery --> genui
  dev_tools/composer --> genui
  examples/simple_chat --> genui
  examples/verdure/client --> genui
  examples/verdure/client --> genui_a2a
  genui_a2a --> genui
  genui --> genai_primitives
  genui --> json_schema_builder
  a2ui_core --> json_schema_builder
```

> 注意：`genai_primitives` 当前存在于 `packages/` 下，但根 `pubspec.yaml` 没有把它放入 workspace。它自己的 `pubspec.yaml` 也说明这是为了避免循环依赖和不相关更新。

## 目录职责

### `packages/`

放核心库。这里的包可以被 examples、dev_tools 或外部项目依赖。

### `examples/`

放示例应用。用于展示真实接入方式，不一定承担框架核心职责。

### `dev_tools/`

放开发阶段工具，例如 catalog gallery 和 composer。它们帮助维护者调试组件、预览 sample、验证生成式 UI。

### `tool/`

放仓库维护工具，例如：

- `tool/e2e`：端到端测试
- `tool/fix_copyright`：修复 copyright header
- `tool/release`：发布管理
- `tool/test_and_fix`：测试和自动修复工具

## 建议命令

使用 FVM 固定 Flutter 版本：

```bash
fvm use 3.41.9
fvm flutter --version
```

获取依赖：

```bash
fvm flutter pub get
```

运行分析：

```bash
fvm flutter analyze
```

运行核心包测试：

```bash
cd packages/genui
fvm flutter test
```

运行 catalog gallery：

```bash
cd dev_tools/catalog_gallery
fvm flutter run
```

## 个人 fork 工作流

当前建议 remote 约定：

```text
origin   -> https://github.com/xinqingaa/genui.git
upstream -> https://github.com/flutter/genui.git
```

日常模式：

1. 从 `upstream` 拉官方更新。
2. 在本地做学习笔记、中文文档、个人理解修改。
3. 推送到 `origin`。

常用命令：

```bash
git fetch upstream
git pull upstream main
git push origin main
```

如果后续开始做代码实验，建议新建个人分支：

```bash
git switch -c codex/learning-notes
```

## 学习建议

多包仓库里最容易迷路。建议每次阅读源码先问：

- 这个文件属于 package、example、dev tool 还是 repo tool？
- 它是 public API、内部实现，还是测试/示例？
- 它依赖上游抽象，还是被其他包消费？
- 它和 A2UI 协议边界、catalog 边界、data model 边界有什么关系？

只要把这些边界看清，GenUI 的结构会很快变得顺眼。

