# 项目看板配置（BOARD）

## 1. 关联仓库
仓库页 → `Projects` 标签 → `Link a project` → 选「课堂证据链学习助手」。

## 2. 字段（Fields）
| 字段 | 类型 | 取值 |
|---|---|---|
| Status | Single select | Todo / In Progress / In Review / Done |
| Priority | Single select | P0 / P1 / P2 |
| Area | Single select | 移动端 / 服务端 / 算法 / 评测 / 文档合规 |
| Iteration | Iteration | 每周 |
| Estimate | Number | 人天 |

## 3. 视图（Views）
- **Board**：按 Status 分列
- **Table**：全部条目 + Priority/Area
- **Roadmap**：按 Iteration

## 4. 录入流程
1. 在仓库建 Issue（用 `.github/ISSUE_TEMPLATE/task.md`）
2. 项目里 `Add item → Import items → Open issues → 选仓库`
3. 给每条设置 Priority / Area / Iteration

## 5. 日常节奏
- 每天站会：看 Board 的 In Progress
- 每周复盘：更新 Iteration，关闭 Done
