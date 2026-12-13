# 多 Agent 协作进度条

> 规则：只保留当前活跃任务与最近 10 条交接记录；超出的旧记录归档到 `logs/` 对应日期日志，避免文件过长浪费上下文。

## 当前进行中

- **历史公开课重塑（01–11 重写 / 12–18 轻修）**：
  - 方案：`outputs/history-rewrite-plan.md`（已审定）
  - 标尺试写：第 02 课 `outputs/history-02-rewrite-v3.md`（已达标，保留“每一件都得靠别人”等点破组织本质的核心句）
  - 下一步：由 WorkBuddy 按新标尺继续推进第 01、03–11 课草稿，每课单独存 `outputs/history-XX-rewrite-draft.md`，严禁直接覆盖正式文件。

## 最近交接记录（最多保留 10 条）

- `[2026-12-13 17:18] [Antigravity]` 将 `~/.agents/skills/` 中 5 个轻量文稿/分析技能软链至 `~/.workbuddy-ai/skills/`，WorkBuddy 已实测加载通过。
- `[2026-12-13 17:35] [WorkBuddy]` 通读历史公开课 18 课并输出全套重塑方案 `outputs/history-rewrite-plan.md`（原文件未改动）。
- `[2026-12-13 18:28] [WorkBuddy]` 完成历史第 02 课试写 v3 `outputs/history-02-rewrite-v3.md`（顺叙、白描、6.5KB 凝练版，原文件未改动）。
- `[2026-12-13 18:32] [Antigravity]` 建立共享进度条 `logs/PROGRESS.md`，在 `AGENTS.md` 补充多 Agent 交接规则，并将 v3 实测写作铁律同步至 `outputs/history-rewrite-plan.md`。
- `[2026-12-13 21:16] [Antigravity]` 新增博客《买不到字节股票，普通人怎么参与这轮再分配？》并配 SVG 示意图，与《看公司的方法 1.0》共用「商业分析」标签，构建通过并已本地提交（未 Push） | `site/src/content/blog/zh/business/01-bytedance-and-private-data.md` | 等待用户手动 Push 上线
