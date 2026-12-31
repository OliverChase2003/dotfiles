# 由架构文档驱动开发的工作流

这是一个”文档驱动的代码开发“的工作流介绍，用于长期的代码项目管理。旨在实现架构文档和代码在结构和行为上
    的一一对应，避免模型产出大量 AI Slop，保证项目的可维护性。

## 文件结构

一般情况下，适用此工作流维护的项目文件结构如下:

```text
work_dir/
├── docs/
│   └── architecture/   ## 架构文档文件夹
│       ├── architecture.md
│       ├── moduleA/
│       ├── moduleB/
│       └── ...
├── ...                 ## 项目其它文件
├── AGENTS.md           ## 项目 AGENTS.md
└── SPEC.md             ## 用户决定清单
```

**核心文件**:

1. `docs/architecture/`: 架构文档文件夹
2. `SPEC.md`: 用户决定清单

## 流程

基本流程如下:

```mermaid
flowchart LR
    spec_append["添加 spec"]
    draft_doc["起草架构文档"]
    implement["实现代码"]
    spec_to_doc["整理 spec 进文档"]
    remove_spec["移除已经整合的 spec"]

    spec_append -->|已有对应模块的文档| implement
    spec_append -->|没有对应模块的文档| draft_doc
    draft_doc --> remove_spec
    implement --> spec_to_doc
    spec_to_doc --> remove_spec
```

### 追加 spec

用户与 Agent 对话，过程中 Agent 会给出若干选择或建议，用户需要做出决定，将用户的决定追加
    到 `SPEC.md` 中，具体操作参考 skill: `skills/doc-driven-development/spec-appending/`

### 起草架构文档

根据 `SPEC.md` 中用户提供的需求和业务逻辑梳理出具体且必要的数据结构、接口。起草基本的架构
    文档，具体操作参考 skill: `skills/doc-driven-development/architecture-document/`

### 实现代码

根据对应模块的**架构文档与 spec** 实现相关代码，不同类型 spec 的优先级参考 skill:
    `skills/doc-driven-development/spec-appending/`

### 整理 spec 进入文档

用户一般自行把值得留存的 spec 整理进文档，剩余的 spec 会被用户删除，后续以代码行为为准。


## Subagent 附加规则

1. `planner`:
	- 规划时，应**极力避免**与文档定义的数据结构冲突。
	- 当判断文档定义的数据结构会使得业务代码编写困难（例如子结构要反向访问父结构），你需要停下来反馈给用户（由主 Agent 转交）
2. `implementer`:
	- 尽可能避免使用中间数据结构存放本应持续保存的数据，除非它真的只是中间值
	- 当出现: 文档的数据结构无法支持某个业务功能时，不要强行实现，停下来反馈
