# 👋 你好，我是 马睿遥 (Ruiyao Ma)

### 🤖 AI Agent 开发者 | 理学硕士在读 @ 新加坡国立大学

我专注于 **AI Agent 智能体架构设计**与 **高性能 RAG 系统**的开发。热衷于解决长上下文治理、结构化记忆以及多智能体协同中的复杂工程挑战。

---

### 🛠 技术栈

- **语言 & 基础:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
- **Agent 框架:** `LangGraph` | `LangChain` | `Coze` | `MCP (Model Context Protocol)`
- **大模型技术:** RAG (检索增强生成) | Prompt Engineering | Tool Calling | Checkpoint & Resume
- **数据库 & 存储:** `Neo4j` (知识图谱) | `Qdrant` | `Milvus` (向量数据库)
- **开发工具:** `Cursor` | `Git` | `macOS` | `Docker`

---

### 🚀 精选 AI 项目

#### 1. [Pico-本地代码智能体 (Pico-Agent)](https://github.com/maruiyao/pico-agent.git)
**核心关注：代码仓库长链路任务、上下文压缩、结构化记忆**
* **架构设计：** 统一模型接入与工具执行流，设计 Checkpoint/Resume 机制，支持任务中断恢复，避免重复读取历史。
* **长上下文治理：** 实现分层上下文管理与预算裁剪机制，在 12 组配置中，将平均 Prompt 长度从 7082 压缩至 5664，压缩率达 **16.19%**（最高 **33.28%**）。
* **结构化记忆系统：** 针对多轮任务中 Agent 重复读文件、重复确认已知事实的问题，实现任务摘要、文件摘要、过程笔记的分层管理。
* **任务恢复机制：** 设计 checkpoint/resume 机制，使 Agent 在上下文超预算或中断后能快速恢复状态，无需重读完整历史。

#### 2. [医疗 RAG 问答系统 (Medical-RAG)](https://github.com/maruiyao/MRY_MedicalRag.git)
**核心关注：意图识别、知识图谱、多路检索融合**
* **多元医学知识库：** 结合 **Neo4j** 知识图谱（语义记忆）与 **Qdrant** 向量库（情景记忆），解决医疗领域的幻觉与专业度问题。
* **混合检索链路：** 实现 `实体识别 -> 查询重构 -> 知识图谱检索 -> 向量混合检索 -> Rerank` 的完整工作流。
* **工程落地：** 基于 Python 与 Streamlit 构建，支持体检报告、药品说明书的动态上传与结构化解析。

---

### 🏫 教育背景

* **新加坡国立大学 (NUS)** | 理学硕士 · 人工智能 (AI for Science) | *2025 - 2027 (预计)*
* **南开大学 (NKU)** | 工学学士 · 物联网工程 | *2021 - 2025*

---

### 💼 实习经历

* **中科院自动化所** | C++ Qt 开发实习生 | *2024.06 - 2024.09*
    * 基于 FFmpeg 开发 Tacview 项目的多路视频播放器模块，实现音视频同步与窗口调度。

---

### 📫 联系我

* **Email**: [2111445@mail.nankai.edu.cn](mailto:2111445@mail.nankai.edu.cn) / [maruiyao_@outlook.com](mailto:maruiyao_@outlook.com)
* **WeChat**: M2004M_
* **Location**: 新加坡 / 北京

---
*"The best way to predict the future is to build it (with Agents)."*
