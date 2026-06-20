# ether-admin（前端）

ether 项目的前端（管理端）。**本仓库除本 README 外即代码**；详细设计、方案、契约等
文档统一在 `ether-docs`。

## 技术栈

| 类别 | 选型 |
|---|---|
| 框架 | **React + TypeScript** |
| 构建 | **Vite** |
| UI 组件库 | **Ant Design (antd)** |
| API 客户端 | **openapi-typescript / openapi-fetch**（从 OpenAPI 契约生成类型化客户端） |
| 服务端状态 | TanStack Query |
| 客户端状态 | Zustand |
| 表单 / 校验 | react-hook-form + zod |
| 鉴权 | 对接后端 JWT（由 gale 提供） |

> 选型理由见 ADR-0003。

## 与契约的关系（重要）

- 接口类型与客户端**从 `ether-docs/contracts/openapi` 的 OpenAPI 契约自动生成**，不手写接口类型。
- 契约一改就重新生成，保持前后端类型同步（防漂移）。

## 构建产物

- 前端打包产物输出到 `./dist/`（已加入 `.gitignore`）。

## 文档索引

- **文档总索引** → [../ether-docs/README.md](../ether-docs/README.md)
- 交互 / 页面规格见 `ether-docs/specs/`、接口契约见 `ether-docs/contracts/openapi/`、
  通用概念见 `ether-docs/explanation/`（前端框架选型见 ADR-0003）。
- 新功能 / 改动请先在 `ether-docs/changes/` 出方案（spec-first）。
