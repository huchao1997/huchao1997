# Hi, I'm Huachao 👋

**AI 应用开发方向 · LLM / RAG / AI Agent · 企业业务系统集成**  
Open to Work | AI Application Development · RAG · AI Agents · FDE

## 关于我 / About Me

关注制造业业务场景中的 AI 应用，包括企业知识检索、采购报价、库存及订单查询。通过 AI 辅助开发的个人工程实践，完成从数据清洗、模型微调、效果评估到应用部署和自动化验收的完整流程，持续提升 Python 独立开发、代码阅读与系统排错能力。

## 核心项目 / Featured Project

### [Tattoo AI — 企业智能助手](https://github.com/huchao1997/Tattoo-AI-LLM)

基于 Qwen2.5-3B-Instruct 的本地企业 AI 教学实践项目，整合行业模型微调、RAG 知识库、Agent 工作流和模拟 ERP HTTP 接口。

[完整源码](https://github.com/huchao1997/Tattoo-AI-LLM) · [最终应用与部署说明](https://github.com/huchao1997/Tattoo-AI-LLM/tree/main/lesson60_final) · [实验报告](https://github.com/huchao1997/Tattoo-AI-LLM/tree/main/07_evaluation)

![ERP 采购报价实际运行截图](https://raw.githubusercontent.com/huchao1997/Tattoo-AI-LLM/main/screenshots/final_quote.png)

| 工程实践 | 实验结果 |
| --- | ---: |
| 审核后 V3 教学数据（训练、验证、测试） | 576 条 |
| V3 SFT 训练数据 | 456 条 |
| 最佳 SFT 验证 Loss | 0.278285 |
| BF16 推理速度（本地测试） | 34.22 tokens/s |
| 正常业务工具及参数留出测试 | 20/20 |
| 全部 Agent 留出测试 | 24/32 |
| 最终系统集成测试 | 55/55 |

```mermaid
flowchart TD
    UI[企业 AI 网页工作台] --> API[FastAPI / JWT / RBAC]
    API --> RAG[RAG 检索与证据引用]
    API --> AG[LangGraph Agent]
    RAG --> LLM[本地 V3 大模型]
    AG --> LLM
    AG --> MCP[MCP 工具]
    MCP --> ERP[模拟 ERP HTTP 服务]
    ERP --> DB[(MySQL)]
    API --> REDIS[(Redis 会话 / 限流)]
```

## 技术实践 / Technical Stack

| 方向 | 技术 |
| --- | --- |
| 编程与接口 | Python · SQL · FastAPI · REST API · JSON Schema |
| 模型训练 | Qwen2.5 · PyTorch · Transformers · LLaMA Factory · SFT · LoRA · QLoRA · DPO |
| RAG | Embedding · FAISS · BM25 · RRF · Reranker |
| Agent | Function Calling · Tool Calling · LangGraph · MCP |
| 数据与部署 | SQLite · MySQL · Redis · Docker Compose · WSL · CUDA · BF16 · NF4 |
| 企业应用 | JWT · RBAC · 会话隔离 · 限流 · 审计 · ERP 接口 |

## 求职方向 / Career Interests

- 初级 AI 应用开发 / RAG 开发 / AI Agent 开发
- AI 解决方案工程师 / FDE（企业应用方向）
- 初级大模型微调与部署方向

期待参与真实企业 AI 应用开发与交付，持续提升独立工程能力。

> 项目为 AI 辅助开发的个人教学实践，使用模拟业务数据及 ERP 接口。55/55 是指定场景的系统功能验收成绩，并非模型回答准确率或生产级安全认证。评估报告保留了模型失败案例及实验限制。
