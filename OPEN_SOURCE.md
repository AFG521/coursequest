# 开源复用声明（OPEN_SOURCE.md）

本文件用于向评审、合作者与后续维护者**清晰披露**本项目哪些部分来自开源、哪些为团队自研，确保合规与原创性可辩护。

## 1. 上游项目

| 项 | 内容 |
|---|---|
| 项目名 | FireKB |
| 仓库 | https://github.com/alts1450/FireKB |
| 许可证 | MIT |
| 引入方式 | Fork / 代码复用（请在下方填写实际 commit） |
| 上游 commit | `待填：git rev-parse HEAD`（记录 fork 点） |
| 上游版本 | v1.0.0（2026-11-11） |

## 2. 复用范围（来自 FireKB，MIT）

> 仅列**直接复用或大幅借鉴**的模块；引用其设计思想但重写的，归入"自研"。

| 模块 / 文件 | 用途 | 许可 |
|---|---|---|
| `tools/transcribe.py` | 音频转写 | MIT |
| `tools/ocr_pages.py` | 页面 OCR | MIT |
| `tools/parse_docs.py` | 文档解析与分页 | MIT |
| `tools/build_skeleton.py` | 讲次骨架 | MIT |
| `tools/extract_kp.py` | 知识点抽取 | MIT |
| `tools/verify_kp.py` | 逐字核验 | MIT |
| `docs/架构与数据契约.md` | 数据链设计参考 | MIT |

## 3. 自研范围（本项目原创）

| 模块 | 说明 |
|---|---|
| `server/` | FastAPI 服务层、任务队列、鉴权、移动端 API |
| `mobile/` | Android / PWA 采集端与证据时间轴、问答 UI |
| `tools/term_disambiguate.py` | 课程语境术语识别与义项消歧 |
| `tools/card_gen.py` | 关键词驱动知识卡片生成 |
| `tools/resource_verify.py` | 人工核实资料库与推荐核验 |
| `tools/correction_chain.py` | 用户修正沿证据链传播 |
| 评测集与指标脚本 | 术语 F1、引用正确率、拒答率等 |

## 4. 许可证义务

- **保留版权与许可声明**：`LICENSE` 与 `NOTICE` 保留上游 MIT 版权声明，不得删除。
- **标注修改**：对上游文件的修改，在文件头注明 "Modified from FireKB (MIT)"。
- **不含 AGPL 组件**：上游可选的 **PyMuPDF 为 AGPL**，本项目不打包、不依赖；如确需使用，须单独评估并隔离。
- **分发**：若对外分发二进制，附上 LICENSE 与 NOTICE。

## 5. 原创性说明

本项目为**衍生作品**，不是从零原创。参赛/申报材料中应如实说明：
- 哪些能力来自 FireKB（转写、OCR、分页、逐字核验等）；
- 哪些是本团队新增（移动端、术语消歧、知识卡片、资料核验、修正闭环）；
- 团队的实质性工作量与创新点。
