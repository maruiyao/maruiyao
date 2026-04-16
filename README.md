这是一份根据你提供的 PDF 简历内容、个人背景以及 GitHub 项目信息，为你量身定制的 GitHub Profile (README.md) 风格简历。

-----

# 👋 你好，我是 马睿遥 (Ruiyao Ma)

### 🤖 AI Agent 开发者 | 理学硕士在读 @ 新加坡国立大学


我专注于 **AI Agent 智能体架构设计**与 **高性能 RAG 系统**的开发。热衷于解决长上下文治理、结构化记忆以及多智能体协同中的复杂工程挑战。

-----

### 🏫 教育背景

  * **新加坡国立大学 (NUS)** | 理学硕士 · 人工智能 (AI for Science) | [cite_start]*2025 - 2027 (预计)* [cite: 8, 9, 11]
  * **南开大学 (NKU)** | 工学学士 · 物联网工程 | [cite_start]*2021 - 2025* [cite: 12, 13]

-----
### 🛠 技术栈

  - **编程语言:**  
  - **Agent 框架:** `LangGraph` | `LangChain` | `Coze` | [cite_start]`MCP (Model Context Protocol)` [cite: 10, 38]
  - **大模型技术:** RAG (检索增强生成) | Prompt Engineering | Tool Calling | [cite_start]Checkpoint & Resume [cite: 25, 39]
  - **数据库 & 存储:** `Neo4j` (知识图谱) | `Qdrant` | [cite_start]`Milvus` (向量数据库) [cite: 28]
  - **开发工具:** `Cursor` | `Git` | `macOS` | [cite_start]`Docker` [cite: 40]

-----

### 🚀 精选 AI 项目

#### 1\. Pico-本地代码智能体 (Pico-Agent)

**核心关注：代码仓库长链路任务、上下文压缩、结构化记忆**

  * [cite_start]**架构设计：** 统一模型接入与工具执行流，设计 Checkpoint/Resume 机制，支持任务中断恢复，避免重复读取历史 [cite: 16, 23]。
  * [cite_start]**长上下文治理：** 实现分层管理与预算裁剪，将平均 Prompt 长度压缩 **16.19%**（最高 **33.28%**），确保高 token 利用率下逻辑不丢失 [cite: 21]。
  * [cite_start]**分层记忆系统：** 结合任务摘要与过程笔记，减少 **12 组**记忆依赖任务中的冗余工具调用 [cite: 22]。
  * 🔗 **GitHub:** [maruiyao/pico-agent](https://github.com/maruiyao/pico-agent.git)

#### 2\. 医疗 RAG 问答系统 (Medical-RAG)

**核心关注：意图识别、知识图谱、多路检索融合**

  * [cite_start]**多元知识库：** 结合 **Neo4j** 知识图谱（语义）与 **Qdrant** 向量库（情景），有效缓解医疗领域 LLM 幻觉问题 [cite: 27, 28]。
  * [cite_start]**混合检索链路：** 实现 `实体识别 -> 查询重构 -> 知识图谱检索 -> 向量混合检索 -> Rerank` 的完整工作流 [cite: 28]。
  * [cite_start]**工程落地：** 基于 Python 与 Streamlit 构建，支持体检报告、药品说明书的动态上传与结构化解析 [cite: 28]。
  * 🔗 **GitHub:** [maruiyao/MRY\_MedicalRag](https://github.com/maruiyao/MRY_MedicalRag.git)

-----


### 💼 实习经历

  * **中科院自动化所** | C++ Qt 开发实习生 | *2024.06 - 2024.09*
      * [cite_start]基于 FFmpeg 开发 Tacview 项目的多路视频播放器模块，实现音视频同步与窗口调度 [cite: 31, 33, 35]。

-----

### 📫 联系我

  * [cite_start]**Email**: [2111445@mail.nankai.edu.cn](mailto:2111445@mail.nankai.edu.cn) / [maruiyao\_@outlook.com](mailto:maruiyao_@outlook.com) [cite: 6]
  * [cite_start]**WeChat**: M2004M\_ [cite: 7]
  * [cite_start]**Location**: 新加坡 / 北京 [cite: 4, 5]

-----

*"The best way to predict the future is to build it (with Agents)."*
