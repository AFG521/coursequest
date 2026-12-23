# 课堂证据链学习助手（coursequest）

> 面向移动终端的「课堂学习证据链」应用：把课堂录音 / 课件照片 / 笔记 / 资料连成**可追溯、可核验、可修正**的证据链，产出双语笔记、知识卡片与有出处的问答。
>
> 本项目基于开源项目 **FireKB（MIT）** 做二次开发，详见 [OPEN_SOURCE.md](OPEN_SOURCE.md)。

## 1. 项目简介

课堂学习中，学生面对录音、PPT、板书、教材多个信息源，事后难以复现"老师当时到底怎么说的"。本项目用「证据链」把每条笔记、每张知识卡片、每次问答都**钉回到原始材料的页码 / 时间戳 / 块号**，并支持用户修正后沿证据链传播，形成"采集 → 对齐 → 理解 → 复核 → 修正"的闭环。

- **面向场景**：移动端课堂学习（Android / PWA）
- **核心价值**：结论可核验、引用不编造、修正可追溯

## 2. 核心功能（P0）

| 编号 | 功能 | 说明 |
|---|---|---|
| F1 | 移动采集 | 手机录音、拍照、选文件上传 |
| F2 | 转写 / OCR | 录音转文字、课件图片识别 |
| F3 | 时间轴对齐 | 音频、幻灯片、文本按时间对齐 |
| F4 | 双语笔记 | 按讲次生成结构化笔记 |
| F5 | 术语判定 | 课程语境下的术语义项消歧 |
| F6 | 知识卡片 | 关键词驱动的卡片，附出处 |
| F7 | 资料核验 | 只推荐人工核实过的资料，不编造 |
| F8 | 证据问答 | 基于证据的问答，引用可点击回放 |
| F9 | 修正闭环 | 用户修正沿证据链传播 |

## 3. 技术架构（概览）

```
手机 App(Android / PWA) ──HTTPS──► FastAPI 服务(server/)
   采集 · 证据时间轴 · 问答              │
                                        ├─ 复用 FireKB tools/ 管线
                                        │    transcribe → ocr → parse → skeleton → kp → verify
                                        ├─ 自研：术语消歧 · 知识卡片 · 资料核验 · 修正传播
                                        └─ 存储：SQLite / PostgreSQL + 向量索引
```

详细设计见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## 4. 目录结构

```
coursequest/
├─ server/            # FastAPI 服务（封装管线、对外 API）
├─ mobile/            # 移动端（Android / PWA）
├─ tools/             # 复用自 FireKB 的 Python 管线（见 OPEN_SOURCE.md）
├─ docs/              # 架构、路线图、Issue 清单
├─ project/           # 看板字段与流程说明
├─ .github/           # Issue / PR 模板、CI
├─ OPEN_SOURCE.md     # 开源复用声明（必读）
├─ NOTICE             # 第三方版权声明
└─ LICENSE            # MIT
```

## 5. 快速开始

```bash
# 1) 克隆
git clone https://github.com/AFG521/coursequest.git
cd coursequest

# 2) 后端（示例，待实现后更新）
cd server
python -m venv .venv && . .venv/Scripts/activate   # Windows
pip install -r requirements.txt
uvicorn main:app --reload

# 3) 移动端
cd ../mobile
# 按所选技术栈（Android / PWA）执行
```

> 当前仓库处于**骨架阶段**，`server/`、`mobile/` 待按 [docs/ISSUES.md](docs/ISSUES.md) 逐条实现。

## 6. 二次开发与开源声明

- 上游：`https://github.com/alts1450/FireKB`（MIT）
- 复用范围、自研范围、许可证义务：见 **[OPEN_SOURCE.md](OPEN_SOURCE.md)**
- 第三方组件版权：见 **[NOTICE](NOTICE)**

## 7. 团队与分工

三人，只分前后端（不设独立的数据/评测岗，评测与文档由后端承担）：

| 成员 | 角色 | 负责 |
|---|---|---|
| （待填） | 前端（移动端） | 采集端（录音/拍照/文件）、证据时间轴、问答 UI、导出（ISSUE-1） |
| （待填） | 后端 · 算法 | 管线封装、术语消歧、知识卡片、资料核验（ISSUE-2/3/4） |
| （待填） | 后端 · 服务与评测 | 修正闭环、问答服务、评测与文档、部署（ISSUE-5/6） |

## 8. 许可证

本项目采用 [MIT License](LICENSE)。二次开发中复用的 FireKB 代码同样遵循 MIT，版权归原作者所有。
