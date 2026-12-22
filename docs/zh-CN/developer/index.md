---
title: 开发者文档
description: 构建、理解、扩展并参与 Freya NLE 开发。
---

# 开发者文档

Freya NLE 以共享的 Rust 工作区（时间线、特效、音频、渲染、媒体）为基础，对外提供 **Rust + Slint + wgpu** 界面；自 0.8 移除 Qt 前端以来，这是唯一的前端。该工作区提供类型化的时间线数据、FFmpeg 媒体处理、Lua 插件、原生效果包与 wgpu 渲染。

## 开始贡献

1. 阅读[从源码构建](./building)。
2. 阅读主仓库的[贡献指南](https://github.com/GT-610/Freya-NLE/blob/main/CONTRIBUTING.md)。
3. 修改前后运行相关自动化测试。
4. 行为或界面标签变化时同步更新用户文档。

## 扩展方向

- [效果与对象](./effects)：原生包 JSON 元数据与 `aviqtl-wgsl-v1` 渲染契约。
- [插件开发](./plugins)：Lua 自动化、生命周期钩子、权限和包分发。
- 原生应用开发：主仓库中的 Rust、Slint、wgpu、时间线服务、媒体解码、渲染、音频与测试。

## 产品目标与工作流

- [AviUtl 操作体验目标](./operability-targets)：指导开发的编辑模型兼容目标。
- [AviUtl2 功能对齐](./aviutl2-function-parity)：从 AviUtl2 采纳了什么、保留了什么，
  以及哪些是刻意不做的。
- [时间线编辑目标规则](./timeline-edit-targets)：时间线命令作用于何处。
- [片段文件](./fragment-files)：保存一组片段的本机格式，以及与 AviUtl 物件文件的关系。
- [AviUtl 物件文件](./exo-object-files)：`.exo` 导入翻译了什么、保留了什么、有意跳过了什么。
- [AviUtl 工程文件](./aup-project-files)：逐场景打开 `.aup` 工程。
- [AviUtl2 工程文件](./aup2-project-files)：`.aup2` 文本格式，已能读取、尚未导入。
- [发布检查清单](./release-checklist)：有效发布版本的要求。

用户工作流保留在[用户手册](/zh-CN/guide/start-here/)中，避免 API 和架构内容打断任务说明。
