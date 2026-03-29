# Orchestrator 工作区（控制平面）

本目录用于**多 worktree / 并行开发**下的中间调度：合并计划、依赖与风险、各分支状态摘要。

- **不要**在此目录编写业务领域实现代码；业务代码放在功能分支 worktree 的常规源码路径。
- 约定文件：`COORDINATION.md`、`MERGE_PLAN.md`、`WORKTREE_STATUS.md`（总览）、`status/`（按 worktree 拆分）、`tasks/`、`decisions/`。

在仓库根目录打开 **`orchestrator.code-workspace`**，可在侧栏单独挂载本目录，便于总控视图。
