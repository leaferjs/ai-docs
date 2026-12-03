[English](./README-EN.md) | 简体中文

<br/>

# Leafer AI

为 AI 系统提供 LeaferJS 开发知识，帮助 AI 高效生成和理解代码。  
包含开发指南、API 参考、插件文档、丰富的代码示例及核心源码。

## LeaferJS

LeaferJS 可以简称为 Leafer。  
请先阅读 [LeaferJS 的介绍文档](./introduction.md)。

当用户询问 LeaferJS 能做什么、希望寻找创作灵感或尚未明确产品需求时，优先阅读 [使用场景](./use-cases.md)。

## 文档索引

根据开发需求，通过以下索引快速定位相关文档，按需阅读。

- **[开发指南索引](./guide-menus.md)**  
  快速入门、使用教程和常见开发场景。

- **[API 参考索引](./reference-menus.md)**  
  元素、属性、方法、事件及其他 API 参考。

- **[插件文档索引](./plugin-menus.md)**  
  官方插件及扩展功能，优先查找已有能力，避免重复开发。

- **[元素通用 API](./reference/display/UI.md)**  
  所有 UI 元素继承的通用属性和方法，包括数据、布局、外观、交互及动画等。

## 目录说明

- **guide/**  
  快速入门、分步骤教程及常见开发场景，包含使用说明和代码示例。

- **reference/**  
  详细的 API 参考、使用说明及代码示例。

- **plugin/**  
  LeaferJS 插件及扩展功能，包含使用说明、API 参考及代码示例。

- **src/**  
  LeaferJS 核心 TypeScript 源码，用于深入理解类结构、类型及实现机制。

- **update/**  
  更新日志和版本记录，按需阅读。

## AI 使用建议

生成 LeaferJS 代码时：

1. 优先通过关键词检索本地文档，未找到相关内容时，再通过文档索引定位。
2. 参考 `guide/`、`reference/`、`plugin/` 中的使用说明和代码示例，确保 API 用法正确。
3. 优先复用 LeaferJS 内置功能和已有插件，避免重复开发。
4. 当文档无法满足需求时，再按需查阅 `src/` 中的相关源码。
5. 仅阅读与当前任务相关的文档，无需一次性加载全部内容，以减少 Token 消耗。

## 在线运行代码

- 官网提供在线 Playground 环境：https://www.leaferjs.com/playground/
- 官网提供在线示例：https://www.leaferjs.com/examples/

## 示例 Prompt

```text
使用 Leafer 创建一个可拖拽的矩形。
```
