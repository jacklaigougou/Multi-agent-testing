---
name: git-worktree
description: Enforces Git worktree directory layout, branch naming, and safe add/list/remove/prune workflows. Use when the user mentions worktrees, git worktree, parallel branches, multiple checkouts, side-by-side feature folders, hotfix isolation, or cleaning up linked worktrees.
---

# Git Worktree 规范

## 何时使用 worktree

- 需要在**同一仓库**上并行处理多条分支（例如一边修 hotfix，一边继续功能分支），且不想频繁 `stash` / `checkout` 切换。
- 需要**独立工作目录**跑构建、测试或本地服务，避免与当前工作区互相覆盖。
- 用户明确要求「另开目录/checkout 多份」「并行开发」时，**优先**用 `git worktree`，而不是复制整份仓库到新路径（复制会丢失 `.git` 关联或产生多份独立仓库）。

## 目录与命名约定

1. **主仓库（primary worktree）**  
   保留在原始克隆路径；不在主目录里嵌套其他 worktree 子目录。

2. **附加 worktree 路径**  
   与主仓库**同级**的兄弟目录，目录名体现分支用途，建议使用：

   `{主仓库目录名}.wt/{分支简短描述}`  

   示例：主仓库在 `~/projects/myapp`，功能分支 worktree 放在 `~/projects/myapp.wt/feature-auth`。

3. **分支名**  
   新建 worktree 时**一条 worktree 对应一条分支**；分支名与目录语义一致（如 `feature/auth` 对应 `feature-auth` 目录）。

4. **禁止**  
   在已有 worktree 的 `.git` 工作树内部再 `git worktree add` 到子路径（避免嵌套混乱）；不要对**同一分支**检出多个 worktree（Git 不允许）。

## 标准操作流程

### 列出

```bash
git worktree list
```

### 新增（基于新分支）

```bash
git worktree add -b <新分支名> <路径> [<起始提交或分支>]
```

### 新增（基于已有分支）

```bash
git worktree add <路径> <已有分支名>
```

### 移除 worktree 目录

先在**该 worktree 目录外**执行：

```bash
git worktree remove <路径>
# 若目录已手动删除或不可用：
git worktree prune
```

### 清理无效登记

```bash
git worktree prune -n   # 预览
git worktree prune      # 执行
```

路径在文档与命令示例中统一使用正斜杠（如 `../myapp.wt/feature-x`），在 Windows 的 Git Bash / PowerShell 中同样适用。

## 安全与仓库卫生

- 删除磁盘上的 worktree 文件夹前，尽量先 `git worktree remove`，避免残留 metadata。
- 不要删除**唯一**的主仓库目录 while 其他 worktree 仍依赖该 `.git`；移主仓前先处理或移除所有附加 worktree。
- 长时间不用的 worktree：移除目录并 `prune`，减少混淆。

## Agent 执行清单

当任务涉及多目录、多分支并行或 worktree 时：

1. 用 `git worktree list` 确认现有 worktree 与路径。
2. 新增时遵循**同级 `.wt/` 命名**，并明确分支名与路径对应关系。
3. 移除时使用 `git worktree remove` 或 `prune`，不假设仅删文件夹即可。
4. 在终端中操作时使用用户仓库的实际路径，替换示例中的占位符。

## 可选延伸阅读

若需完整子命令说明，在任务需要时查阅官方文档：`git help worktree`。
