---
name: git-commit-conventions
description: Enforces Conventional Commit-style messages (type(scope) summary) for multi-worktree, multi-agent, and orchestrator workflows. Use when writing or reviewing commit messages, git history, merge coordination, cross-worktree dependencies, or when the user asks for commit standards.
---

# Git 提交规范（多 worktree / 调度场景）

在多 worktree、多 agent、并行开发与中间调度并存时，`git commit` 不只是保存代码，还承担：**让调度位快速理解改动性质**、**让其他 worktree 感知接口/依赖变化**、**让 agent 从可读历史中提炼语义**。

## 消息格式（最小稳定规范）

```text
type(scope): summary
```

- **type**：本次改动类别（见下表）。
- **scope**：模块或领域，尽量固定、可扫描（见「模块名」）。
- **summary**：一句中文说明「做了什么」，动词开头、可读；不必写成长段落。

示例：

```text
feat(auth): 新增登录接口
fix(login): 修复表单重复提交
refactor(config): 拆分环境变量解析逻辑
docs(coordination): 更新 merge 顺序
chore(worktree): 同步各分支 touched files
```

---

## 提交类型（先固定这 8 个）

| type | 含义 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat(auth): 新增 JWT 登录接口` |
| `fix` | 修 bug | `fix(api): 修复空参数导致 500` |
| `refactor` | 重构，不改变对外行为 | `refactor(order): 抽离价格计算逻辑` |
| `docs` | 文档 | `docs(coordination): 更新 worktree 依赖` |
| `test` | 测试 | `test(auth): 增加登录接口单元测试` |
| `chore` | 杂务/维护，非核心业务逻辑 | `chore(repo): 调整 eslint 配置` |
| `perf` | 性能 | `perf(cache): 减少重复查询` |
| `style` | 纯格式，不改逻辑 | `style(ui): 统一缩进与换行` |

---

## 模块名（scope）建议

在仓库内尽量固定使用，便于调度位扫一眼识别领域：

- `auth`、`api`、`ui`、`config`、`order`、`db`
- `coordination`、`worktree`、`merge-plan`、`status`、`decision`

新增业务模块时，在团队内补充到同一套列表，避免随意造词。

---

## 一条 commit 只做一件主要的事

避免同一提交里混合：接口改动 + 前端表单 + 配置 + 文档。应拆成多条，例如：

```text
feat(auth): 新增登录接口
docs(auth): 记录登录接口响应结构
feat(ui-login): 对接登录接口返回字段
```

---

## 中间调度 worktree 的优先写法

调度位常见改动是状态、合并计划、决策、协调信息，**优先**使用下列模块与类型组合，便于与业务提交区分：

**文档协调类：**

```text
docs(coordination): 更新当前 worktree 总览
docs(merge-plan): 调整分支合并顺序
docs(decision): 记录登录响应结构决策
```

**状态同步类：**

```text
chore(status): 同步 wt-auth 与 wt-ui-login 进度
chore(worktree): 补充各分支 touched files
```

---

## 提交前检查（简短）

- 本次提交目标是否单一。
- `type` / `scope` / `summary` 是否能让调度位从**最近几条 commit** 判断：功能 / 修复 / 重构 / 文档 / 调度动作。
- 若涉及**接口或类型变更**：summary 中写明**影响谁**（例如 `供 ui-login 对接`）。
- 临时调试、试验性改动：**不要**合并进正式长期分支后再用含糊消息糊弄。
- 若更新状态/协调文档：相应任务状态在文档或后续提交中保持一致。

---

## 禁止用作全文 message 的无意义词

以下单独作为或等同于整句 summary 时，对调度无帮助，应改写为具体动作 + 模块：

- `update`、`fix`、`改一下`、`提交`、`test`、`final`、`111`、`修改`

---

## 跨 worktree 影响时要在 message 中体现

调度位依赖 commit 行判断依赖，例如：

```text
feat(auth): 固定登录响应结构供 ui-login 对接
```

```text
refactor(types): 调整用户类型定义，影响 auth 与 ui-login
```

---

## Agent 行为要点

- 代用户拟写 `git commit -m` 时，默认采用本规范；若用户指定其他团队规范，以用户为准。
- **代码/文档是否变更**以 Git 为准；message 是对改动的**语义标签**，与 orchestrator skill 中的状态文件配合时，若冲突需点明。
- summary 宜短：**类型与模块已表达类别与领域，summary 聚焦动作与对象即可**。

## 反例与正例

**差：**

```text
修改
再改
update
```

**好：**

```text
feat(auth): 新增登录接口
fix(auth): 修正 token 过期判断
docs(coordination): 更新并行开发状态
```

---

## 与 orchestrator / worktree 技能的关系

- `git-worktree` / `worktree-orchestrator`：管**目录与调度流程**。
- 本 skill：管**提交信息如何写**，使 orchestrator 能优先用「分支名 + 最近 commit + 文件列表」做决策，而不必每次读全量 diff。
