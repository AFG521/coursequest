# 系统架构（ARCHITECTURE）

## 1. 分层

```
┌─────────────────────────────────────────────┐
│ 表现层  mobile/  Android 或 PWA               │
│  采集(录音/拍照/文件) · 证据时间轴 · 问答        │
├─────────────────────────────────────────────┤
│ 接口层  server/  FastAPI                      │
│  /api/ingest  /api/jobs  /api/lectures/*      │
│  鉴权 · 限流 · 任务状态                        │
├─────────────────────────────────────────────┤
│ 处理管线层  tools/（复用 FireKB, MIT）         │
│  transcribe → ocr → parse → skeleton → kp → verify │
├─────────────────────────────────────────────┤
│ 语义理解层（自研）                             │
│  术语消歧 · 知识卡片 · 资料核验                 │
├─────────────────────────────────────────────┤
│ 问答与证据层（自研）                            │
│  证据约束问答 · 引用校验 · 证据回放 · 修正传播   │
├─────────────────────────────────────────────┤
│ 数据与基础设施                                 │
│  SQLite/PostgreSQL · 向量索引 · 对象存储        │
└─────────────────────────────────────────────┘
```

## 2. 核心数据对象

| 对象 | 关键字段 |
|---|---|
| Course / Lecture | id, name, term, lecture_no |
| Segment | id, lecture_id, start_ms, end_ms, text, page_ref |
| Slide / Note | id, lecture_id, page_no, image_path, text |
| Term | id, course_id, surface, sense, definition, evidence_ref |
| KnowledgeCard | id, lecture_id, title, body, evidence_refs[] |
| Resource | id, title, url, verified(bool), verified_by |
| QA | id, question, answer, citations[], confidence |
| Correction | id, target_type, target_id, old, new, propagated_to[] |

## 3. API 草案

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/ingest` | 上传音频/图片/文件，创建任务 |
| GET | `/api/jobs/{id}` | 任务进度与状态 |
| GET | `/api/lectures/{id}/notes` | 讲次双语笔记 |
| GET | `/api/lectures/{id}/timeline` | 证据时间轴 |
| POST | `/api/qa` | 基于证据的问答，返回 citations |
| POST | `/api/corrections` | 提交修正并传播 |

## 4. 与上游关系

`tools/` 管线复用 FireKB（MIT），详见 `OPEN_SOURCE.md`。`server/`、`mobile/` 与语义理解/问答层为本项目自研。
