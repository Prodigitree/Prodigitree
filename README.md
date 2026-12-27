# &渊 · Prodigitree

构建实用的 **Human + AI** 协作工具与轻量工程工作流。  
*Building practical Human + AI tools and lightweight engineering workflows.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![AI Agents](https://img.shields.io/badge/AI_Agents-MCP_%26_LLM-6F42C1?style=flat-square)
[![Email](https://img.shields.io/badge/Email-prodigitre%40foxmail.com-1F6FEB?style=flat-square&logo=mail.ru&logoColor=white)](mailto:prodigitre@foxmail.com)

---

## 核心项目与状态总览 / Projects

| 项目 | 版本 | 维护状态 | 核心定位 | 主要技术栈 |
| :--- | :---: | :---: | :--- | :--- |
| [**`Project_Desk`**](https://github.com/Prodigitree/Project_Desk) | `v0.4.0` | 🚧 活跃开发中 | 面向「人 + 多 AI 协同」的任务与项目同步中枢 | TypeScript · React · Tauri · Cloudflare D1 · MCP |
| [**`XKW_AI_Grader`**](https://github.com/Prodigitree/XKW_AI_Grader) | `v0.12.2` | ✅ 稳定可用 | 学科网在线主观题 AI 辅助阅卷桌面工具 | Python · Tkinter · Selenium · SQLite · Vision-LLM |
| [**`NLP_Course`**](https://github.com/Prodigitree/NLP_Course) | `v2.3` | 📦 已归档 | NLP 课程项目：朴素贝叶斯 + TF-IDF 垃圾邮件分类 | Python · Scikit-learn · TF-IDF |

> 状态说明：`🚧 活跃开发中`（持续迭代新功能） · `✅ 稳定可用`（核心完备，按需维护） · `📦 已归档`（只读封存，不再更新）

---

## 项目进度与规划同步 / Roadmap Sync

### 1. [`Project_Desk`](https://github.com/Prodigitree/Project_Desk) — 🚧 活跃开发中（`v0.4.0`）
- **定位**：让不同 AI 客户端（Antigravity、Codex、Claude 等）在不同会话与设备间，通过统一云端数据结构与标准 MCP 接口同步项目上下文与日常事务。
- **当前进度**：已完成 Phase 1–4 核心落地（Cloudflare Workers + D1 REST API、MCP Server、Web/PWA 应用、Tauri v2 跨端骨架、桌面小组件 v1、嵌套聊天记录解析与全量 JSON 导出）。
- **下一步规划**：完成 Cloudflare 生产环境部署与鉴权切换，推送版本 Tag 触发 Windows / macOS / Android 多平台自动构建发版。

### 2. [`XKW_AI_Grader`](https://github.com/Prodigitree/XKW_AI_Grader) — ✅ 稳定可用（`v0.12.2`）
- **定位**：采用「大模型理解作答 + 本地 Python 规则算分」的桌面阅卷辅助工具，降低主观题批阅误判与页面操作风险。
- **当前进度**：已完成分环节独立配置与 One-Pass 看图识字评分一体化、双次核对与哨兵分隔离、网页状态监测与防错提交、平台回评校准及本地 SQLite 历史工作台。已发布 [`v0.12.2` Release](https://github.com/Prodigitree/XKW_AI_Grader/releases/tag/v0.12.2)。
- **下一步规划**：保持日常稳定运行，按实际使用反馈持续迭代题型评分规则与模型适配。

### 3. [`NLP_Course`](https://github.com/Prodigitree/NLP_Course) — 📦 已归档（`v2.3`）
- **定位**：基于朴素贝叶斯、文本预处理、TF-IDF 与网格搜索的电子邮件分类课程代码与项目报告，测试集准确率 98%。
- **当前状态**：已完成文档精修并设为只读归档，保留作为早期 NLP 实践留档。

---

## 技术栈 / Tech Stack

- **AI & Agents**  
  ![LLM / Vision-LLM](https://img.shields.io/badge/LLM_%26_Vision--LLM-6F42C1?style=flat-square)
  ![MCP](https://img.shields.io/badge/MCP-Protocol-4A154B?style=flat-square)
  ![OCR](https://img.shields.io/badge/OCR-Handwriting-0E8A16?style=flat-square)
  ![Rule-Hybrid Grading](https://img.shields.io/badge/Rule--Hybrid-Evaluation-0075CA?style=flat-square)

- **应用与桌面端**  
  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  ![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=flat-square&logo=tauri&logoColor=white)
  ![Tkinter](https://img.shields.io/badge/Tkinter-Desktop_GUI-306998?style=flat-square)
  ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)

- **后端与部署**  
  ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
  ![SQLite / D1](https://img.shields.io/badge/SQLite_%2F_D1-003B57?style=flat-square&logo=sqlite&logoColor=white)
  ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
  ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 联系 / Contact

- 邮箱：[`prodigitre@foxmail.com`](mailto:prodigitre@foxmail.com)
