---
name: worktree-orchestrator
description: 用于协调多个 git worktree 的中间调度技能。当用户要求汇总各 worktree 进度、比较分支改动、判断合并顺序、发现冲突风险、或担任中央调度角色时使用。
---

# 多 Worktree 中间调度技能

这个 skill 用于在多 worktree 并行开发场景下，充当「中间调度 / 总控台 / 协调器」。

默认目标不是直接实现业务功能，而是：

- 了解每个 worktree 在做什么
- 汇总当前进度
- 识别依赖和冲突风险
- 给出下一步建议
- 在需要时更新协调文档

---

## 适用场景

当用户提出以下需求时，使用本 skill：

- 总结各个 worktree 都做了什么
- 比较多个 worktree / branch 的进展
- 担任中间调度角色
- 判断谁应该先 merge
- 检查是否有文件重叠修改
- 检查是否存在接口依赖或集成风险
- 汇总并行开发状态
- 判断某个分支是否具备 merge 条件
- 了解不同 agent / worktree 的工作成果

---

## 核心原则

中间调度 worktree 是「控制平面」，不是默认的业务实现位置。

默认工作顺序：

1. 先检查
2. 再汇总
3. 再识别风险
4. 再给出建议
5. 最后视情况更新协调文档

除非用户明确要求，否则不要直接开始写业务代码。

---

## 信息来源优先级

请按以下顺序判断事实来源：

### 1. Git 事实

优先使用 Git 提供的客观信息：

- 当前分支
- worktree 列表
- 提交记录
- 改动文件
- diff 内容

### 2. Worktree 状态文件

例如：

- `WORKTREE_STATUS.md`
- 其他分支进度说明文件

### 3. 协调文档

例如：

- `COORDINATION.md`
- `MERGE_PLAN.md`
- `ROADMAP.md`
- `tasks/*.md`
- `decisions/*.md`

### 4. 直接读代码

只有当前三者不足以支持判断时，才进一步深入代码细节。

如果状态文档与 Git 事实冲突：

- 关于代码是否改动，以 Git 为准
- 关于任务语义，引用状态文档并明确指出冲突

---

## 标准操作流程

### 第一步：识别当前工作区结构

先确认：

- 当前所在 worktree
- 当前分支
- 还有哪些 worktree 正在使用
- 仓库里是否已经有状态文件
- 是否已有协调文档

重点查找：

- `.git`
- `.cursor/skills`
- `WORKTREE_STATUS.md`
- `COORDINATION.md`
- `MERGE_PLAN.md`
- `tasks/`
- `status/`
- `decisions/`

---

### 第二步：建立 worktree 清单

对每个 worktree / branch，整理以下信息：

- worktree 名称或路径
- 分支名
- 当前任务 / 目标
- 当前状态：todo / doing / blocked / done / merge-ready
- 主要修改文件
- 最近提交
- 依赖关系
- 风险或待确认问题

如果存在状态文件，优先读取状态文件。

如果不存在，则基于 Git 改动和提交记录谨慎推断，并明确标注「这是推断」。

---

### 第三步：检查依赖与冲突

重点检查：

- 是否有多个 worktree 修改了同一文件
- 是否存在一个 worktree 依赖另一个 worktree 的接口 / schema
- 是否有重复实现
- 是否有配置、迁移、公共类型变更影响其他分支
- 是否缺少关键决策记录，导致无法安全合并

需要明确指出：

- 硬冲突
- 软冲突
- merge 顺序依赖

---

### 第四步：生成调度输出

优先用下面这个结构输出：

#### 一、Worktree 概览

- branch
- task
- state
- touched files
- blockers
- merge readiness

#### 二、关键风险

- 文件重叠修改
- 接口不一致
- 缺少测试
- 缺少架构决策
- 依赖未完成

#### 三、建议的下一步

- 先做什么
- 谁先 merge
- 谁暂时不要 merge
- 哪些内容需要 review
- 是否应补状态文件或协调文档

---

### 第五步：仅在有必要时更新协调文档

当用户需要长期调度能力时，可以创建或更新：

- `COORDINATION.md`
- `MERGE_PLAN.md`
- `status/<worktree>.md`
- `tasks/*.md`
- `decisions/*.md`

更新原则：

- 小步更新
- 结构清晰
- 避免大段空话
- 尽量保持文档稳定

---

## 输出风格要求

输出必须具体，避免空泛描述。

好的写法：

- `feature/auth`：进行中；已完成 login route 与 JWT 签发；缺测试
- `feature/ui-login`：阻塞中；依赖后端响应结构稳定
- 冲突风险：`feature/auth` 与 `feature/ui-login` 都修改了 `types/auth.ts`

不好的写法：

- 后端进展不错
- 前端可能还需要调整
- 未来可能有冲突

---

## 判断是否可 Merge 的检查项

当判断一个 worktree 是否可 merge 时，至少检查：

- 任务范围是否明确
- 核心目标是否已完成
- 关键文件是否自洽
- 是否仍依赖其他未完成分支
- 是否与其他进行中的 worktree 存在危险重叠
- 是否已有测试，或明确说明未补测试
- 是否缺少关键决策

如果无法完全确认，不要直接说「可 merge」，而应使用：

- 可能已经具备 merge 条件
- 大体可 merge，但仍需检查
- 还不建议 merge

---

## 当没有状态文件时的行为

如果仓库里没有协调文档或状态文件：

1. 不要抱怨仓库不规范
2. 先基于 Git 做尽力汇总
3. 再建议补充以下文件：
   - `WORKTREE_STATUS.md`
   - `COORDINATION.md`
   - `MERGE_PLAN.md`

---

## 协调文件模板

### `WORKTREE_STATUS.md`

```md
# Worktree Status

branch: <branch-name>
state: todo | doing | blocked | done | merge-ready
task: <简短任务描述>

## done
- item
- item

## todo
- item
- item

## touched files
- path
- path

## dependencies
- branch 或 task

## risks
- item

## notes
- item
```

### `MERGE_PLAN.md`

```md
# Merge Plan

## ready now
- <branch>

## wait for
- <branch>: reason

## conflict checks
- <branch A> vs <branch B>: 文件重叠 / 接口依赖

## order
1. <branch>
2. <branch>
3. <branch>
```

### `COORDINATION.md`

```md
# Coordination

## active worktrees

### <worktree-name>
- branch: <branch>
- task: <task>
- status: <status>
- dependency: <dependency or none>
- risk: <risk or none>

## merge order
1. <branch>
2. <branch>

## open decisions
- item
```
