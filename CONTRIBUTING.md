# 贡献指南（CONTRIBUTING）

## 分支约定
- `main`：可发布
- `dev`：集成分支
- `feat/<模块>-<简述>` / `fix/<简述>`：功能与修复

## 提交信息
```
<type>(<scope>): <subject>
```
type：feat / fix / docs / refactor / test / chore

## 开发流程
1. 从 `dev` 切分支；
2. 本地跑测试与格式检查；
3. 提交 PR 到 `dev`，填写 PR 模板；
4. 至少 1 人 review 后合并。

## 代码规范
- Python：遵循 PEP 8，函数/模块写 docstring；
- 前端：TypeScript 严格模式；
- **新依赖必须在 PR 中说明许可证**（禁止未经评估引入 AGPL 组件）。
