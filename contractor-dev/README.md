# contractor-dev

一个 Claude Code Skill：让 **Claude 当乙方开发**、**你当甲方**，把一个软件项目从需求设计一路做到分阶段开发上线，全程经你审批与 review。

## 它怎么工作

项目分成两个独立对话阶段，靠项目根目录的 `docs/` 串起来：

**设计对话（说"设计…"触发）**
按固定顺序逐份产出 7 份文档，每份你审批通过后才落盘到 `docs/`，并进入下一份：

1. `docs/requirements.md` — 需求分析
2. `docs/functional-design.md` — 功能设计
3. `docs/architecture.md` — 架构设计
4. `docs/high-level-design.md` — 概要设计
5. `docs/detailed-design.md` — 详细设计
6. `docs/api.md` — 接口文档
7. `docs/dev-plan.md` — 开发计划

**开发对话（说"继续开发第 N 阶段"触发）**
Claude 读回 `docs/` 恢复上下文，按开发计划分阶段实现。每个阶段：对照文档开发 → 跑功能测试 → 测试通过后 commit + push + 开 PR → 输出结构化 PR 报告供你 review → 你通过后进入下一阶段。第一次开发会先和你确认仓库形态（新建仓库 / 已有仓库子目录）、远程和分支策略。

**随时可"修改"（说"修改…"触发）**
你调整功能时，Claude 先给变更影响分析（涉及哪些文档、哪些已开发模块、风险），你确认后再同步更新 `docs/` 并标注变更，然后才改代码。

## 三个触发词

| 说 | 进入 |
| -- | ---- |
| 设计 | 设计阶段，逐份文档审批 |
| 开发 | 开发阶段，分阶段实现 + 提 PR |
| 修改 | 变更管理，先分析后落地 |

## 安装

作为个人 skill：

```
~/.claude/skills/contractor-dev
```

作为项目级 skill，放到项目根目录：

```
<project-root>/.claude/skills/contractor-dev
```

复制完成后重启 Claude Code（或重新加载 skill）以便发现 `SKILL.md`。

## 关键约定

- **文档即合同**：开发只实现 `docs/` 里确认过的内容，不擅自增减。
- **审批门控**：每份文档、每个 PR、每次变更都要你明确通过才往下走。
- **跨对话靠 `docs/`**：开发对话不依赖设计对话的聊天记录，请在同一项目目录里打开 Claude Code。
- **测试先于提交**：每阶段先过功能测试，再 commit + push。
- **推送/开 PR 前会问你**：本地 commit 自由进行，但推送到远程、开 PR 这类会暴露代码的动作，提交前会向你确认。

## 目录结构

```
contractor-dev/
├── SKILL.md
├── README.md
├── templates/        # 7 份文档模板，设计阶段动笔前先读
│   ├── requirements.md
│   ├── functional-design.md
│   ├── architecture.md
│   ├── high-level-design.md
│   ├── detailed-design.md
│   ├── api.md
│   └── dev-plan.md
└── examples/
    └── pr-report-example.md   # 一份填好的 PR 报告
```
