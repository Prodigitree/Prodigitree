# &渊 · Prodigitree

构建实用的 Human + AI 协作工具与轻量工作流。  
*Building practical Human + AI tools and lightweight workflows.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
[![Email](https://img.shields.io/badge/Email-prodigitre%40foxmail.com-1F6FEB?style=flat-square&logo=maildotru&logoColor=white)](mailto:prodigitre@foxmail.com?subject=%5BGitHub%5D%5B%E9%A1%B9%E7%9B%AE%E5%90%8D%2F%E5%88%86%E7%B1%BB%5D%20%E7%AE%80%E8%A6%81%E4%B8%BB%E9%A2%98)

## 项目 · Projects

| 项目 | 版本 | 状态 | 简介 |
| :--- | :---: | :---: | :--- |
| [**`Project_Desk`**](https://github.com/Prodigitree/Project_Desk) | `v0.4.0` | `Active` | 人机多 AI 协同的任务与项目同步中枢（Cloudflare D1 / MCP / Tauri） |
| [**`XKW_AI_Grader`**](https://github.com/Prodigitree/XKW_AI_Grader) | `v0.12.2` | `Maintained` | 学科网在线主观题 AI 辅助阅卷桌面工具（One-Pass 视觉评分 / 本地规则算分） |
| [**`NLP_Course`**](https://github.com/Prodigitree/NLP_Course) | `v2.3` | `Archived` | 朴素贝叶斯 + TF-IDF 电子邮件分类课程项目与报告（98% 准确率） |

## 规划 · Roadmap

### [`Project_Desk`](https://github.com/Prodigitree/Project_Desk) (`v0.4.0`)
- [x] **Phase 1**：Cloudflare Workers + D1 数据底座、双层日志、中国工作日历引擎与标准 stdio MCP Server
- [x] **Phase 2**：Web / PWA 主应用（项目组看板、日常 To-Do、一键 AI 上下文快照、14 天工作日覆盖、防轰炸提醒）
- [x] **Phase 3**：Tauri v2 跨端客户端骨架、Cloudflare 国内更新加速代理与 GitHub Actions 多端构建流水线
- [x] **Phase 4**：桌面小组件 v1（可拖拽置顶窗口）、嵌套聊天记录解析入库与全量 JSON 备份导出
- [ ] **Next**：Cloudflare 生产环境部署、生产鉴权切换（`API_TOKEN`）及 Win / macOS / Android 正式发版验证

### [`XKW_AI_Grader`](https://github.com/Prodigitree/XKW_AI_Grader) (`v0.12.2`)
- [x] **核心链路（[`v0.12.2`](https://github.com/Prodigitree/XKW_AI_Grader/releases/tag/v0.12.2)）**：分环节独立配置与 One-Pass 看图识字评分一体化、本地规则算分、双次核对与哨兵分隔离、网页状态监测与防错提交
- [x] **复核与校准**：平台回评样本只读采集、一致率 / MAE 统计、评分细则草稿建议与 SQLite 历史工作台
- [ ] **Next**：按实际阅卷场景持续维护，按需扩展新题型评分规则与视觉模型适配

### [`NLP_Course`](https://github.com/Prodigitree/NLP_Course) (`v2.3`)
- [x] **课程归档**：完成朴素贝叶斯 + TF-IDF + 网格搜索垃圾邮件分类（98% 测试集准确率）、特征权重分析与课程报告，已整理文档并只读封存

## 技术栈 · Stack

- **Languages**  
  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

- **Client**  
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  ![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=flat-square&logo=tauri&logoColor=white)
  ![Tkinter](https://img.shields.io/badge/Tkinter-306998?style=flat-square)
  ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)

- **Backend & Infra**  
  ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
  ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
  ![SQLite / D1](https://img.shields.io/badge/SQLite_%2F_D1-003B57?style=flat-square&logo=sqlite&logoColor=white)
  ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

- **AI & Protocols**  
  ![OpenAI-Compatible APIs](https://img.shields.io/badge/OpenAI--Compatible_APIs-412991?style=flat-square)
  ![Vision / OCR](https://img.shields.io/badge/Vision_%2F_OCR-0E8A16?style=flat-square)
  ![MCP](https://img.shields.io/badge/MCP-4A154B?style=flat-square)

## 联系 · Contact

- **Email**：[`prodigitre@foxmail.com`](mailto:prodigitre@foxmail.com?subject=%5BGitHub%5D%5B%E9%A1%B9%E7%9B%AE%E5%90%8D%2F%E5%88%86%E7%B1%BB%5D%20%E7%AE%80%E8%A6%81%E4%B8%BB%E9%A2%98)
- **邮件主题格式**：`[GitHub][项目名/分类] 简要主题`
  - 示例：`[GitHub][Project_Desk] MCP 接入反馈` / `[GitHub][XKW_AI_Grader] 评分规则建议` / `[GitHub][交流] ...`
