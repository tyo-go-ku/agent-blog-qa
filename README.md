# 智能技术文档问答系统（RAG 增强实验）

> 基于 Lilian Weng 的经典博客《[LLM-Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)》构建的端到端检索增强生成（RAG）问答系统。  
> 本项目系统性探索并对比了多种高级 RAG 策略，旨在提升在**专业术语密集、逻辑结构复杂**的技术文档场景下的问答准确性与鲁棒性。

![RAG Architecture](https://img.shields.io/badge/LangChain-Advanced_RAG-blue) ![Python](https://img.shields.io/badge/Python-3.9+-green)

## 🧠 核心目标

传统 RAG 在面对如下挑战时表现不佳：

- 用户查询表述模糊或过于具体（如 “What is task decomposition for LLM agents?”）
- 文档分块导致上下文断裂
- 向量相似度无法捕捉否定、条件等语义

本项目通过集成 **多策略融合机制**，显著缓解上述问题。

## 🛠️ 技术栈

| 类别           | 组件                                                                      |
| -------------- | ------------------------------------------------------------------------- |
| **框架**       | LangChain, Chroma                                                         |
| **嵌入模型**   | 阿里云 DashScope `text-embedding-v2` (1536-dim)                           |
| **重排模型**   | `cross-encoder/ms-marco-MiniLM-L-6-v2`（本地运行，无需 API）              |
| **大语言模型** | 通义千问 Qwen-Plus（temperature=0，确保稳定性）                           |
| **增强策略**   | RAG-Fusion + RRF、HyDE、Step-Back Prompting、Cross-Encoder 重排、问题分解 |
| **工具**       | Jupyter Notebook, tiktoken, BeautifulSoup4                                |

## 📂 项目结构

agent-blog-qa/
├── rag_from_scratch_1_to_4.ipynb # 基础 RAG + 检索测试
├── rag_from_scratch_5_to_9.ipynb # Multi-Query, RAG-Fusion, Decomposition
├── rag_from_scratch_10_and_11.ipynb # Step-Back, HyDE
├── rag_from_scratch_12_to_14.ipynb # ColBERT 实验（可选）
├── rag_from_scratch_15_to_18.ipynb # 多策略融合 + 重排优化
├── requirements.txt # 环境依赖
├── README.md # 本文件
└── .gitignore # 忽略临时文件

## ▶️ 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt

```

### 2. 配置 API Key

- 在任意 notebook 开头添加（请勿提交真实 key！）：
  import os
  os.environ["DASHSCOPE_API_KEY"] = "your_dashscope_api_key_here"

### 3. 运行实验

jupyter notebook
