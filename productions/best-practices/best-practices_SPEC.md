# 最佳实践文档规范

本规范适用于 `productions/best-practices/` 下的最佳实践文档。根目录 `SPEC.md` 是上位规范；本文件补充面向运行模式选型、会话接入、代码示例和生产运维的组织与视觉规范。

## 内容范围与目录组织

最佳实践面向已完成基础概念了解、需要将智能体接入业务后端或落地生产环境的研发人员。目录按**运行架构模式**组织（与 `bytedance/agentkit-samples` 下的 `08-agentkit-infra` 演进顺序一致），使读者能够明确区分每一项接口与配置所属的运行模式：

- **概览（`index.mdx`）**：四种运行架构（Direct 直连、Queue 自托管队列、Direct MPA 多智能体、Queue Cloud 与 Cloud Deployment 进阶模式）的能力对照与示例工程卡片导航
- **Direct 直连模式（`direct-mode/`）**：绑定会话创建与 `/run_sse` 流式调用、运行期排队追问/改向/终止控制与终态回调、云沙箱按需分配与 `/files` 文件传输、技能挂载与独享网关无密钥（TIP）鉴权、MCP 服务及 `refreshSnapshot` / `harness` 动态配置更新
- **Queue 自托管队列模式（`queue-selfhosted/`）**：`/v1/sessions` 托管会话接入与 `after_sequence` 事件流续读，以及客户侧 Dispatcher 在 AgentKit 沙箱、本地进程、Kubernetes 与 VKE AX / Substrate 四种环境的部署方案
- **Direct MPA 多智能体模式（`direct-mpa/`）**：独享网关下 Main Runtime、Cloud Worker、OpenViking 与飞书渠道的一键或分步编排及私网隔离配置
- **进阶模式与生产运维（`advanced/`）**：Queue Cloud 平台托管队列模式、Cloud Deployment 固定版本自动化运行与会话续聊、多副本 PostgreSQL 会话持久化、高并发 Worker 调优、可观测属性与 IAM 最小权限策略

单个 CLI 子命令的全量标志表归属 `productions/agentkit-cli/`，单接口完整 HTTP OpenAPI 定义归属 `productions/api-reference/`。最佳实践重点说明跨接口协作顺序、设计取舍、验收判据与可运行示例，并通过根路径链接到对应参考页。

## 目录与双语结构

```text
productions/best-practices/
└── preview/
    ├── zh/
    │   ├── index.mdx
    │   ├── direct-mode/
    │   ├── queue-selfhosted/
    │   ├── direct-mpa/
    │   └── advanced/
    └── en/
        ├── index.mdx
        ├── direct-mode/
        ├── queue-selfhosted/
        ├── direct-mpa/
        └── advanced/
```

配套双语矢量架构图存放在 `images/best-practices/{zh,en}/*.svg`。中英文路径、章节结构、表格字段、示例命令、风险提示和内部链接保持等价。所有页面提供 `title` 与 `en_link` 或 `zh_link`，不添加 `description` 或正文重复一级标题。

## 排版与写作要求

- 架构与状态图优先使用对齐规整、文字可缩放的双语矢量 SVG（提供描述性 `alt` 文本），配合 Mintlify 原生布局组件（`<CardGroup>` / `<Card>`、`<CodeGroup>`、`<Tabs>`、`<Steps>`、`<AccordionGroup>`）保持页面层次清爽。
- 比较表保持表头精炼、单元格短语平行紧凑，避免在多列表格单元格中堆砌长句。
- 正文陈述简洁直接：一条约束或验收条件只用正向语句交代一次，不反复罗列误区与否定铺垫。
- 涉及云资源创建、模型调用计费、凭据注入、覆盖更新或删除清理时，在操作前使用 `<Warning>` 说明影响范围。
- 不暴露服务端容器内部源码路径、私有函数名或未公开的内部管理机制。
