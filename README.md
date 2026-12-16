<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1A3A,55:12506B,100:20BFAE&height=170&section=header&text=Mohsin%20Sheikhani&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=34&desc=AI%20Engineer%20%C2%B7%20Agents%20%C2%B7%20RAG%20%C2%B7%20LLM%20Evaluations&descAlignY=56&descSize=18"/>
</div>

<div align="center">

**AI Engineer · AWS Community Builder**

I build AI agents and RAG systems, evaluated before they ship, including systems that handle regulated data.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohsin-sheikhani)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:imohsinsheikhani@gmail.com)
![AWS Community Builder](https://img.shields.io/badge/AWS%20Community%20Builder-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

`5 years backend & cloud` |  `1.5 years production LLM systems`  |  `Evals gate every merge`

</div>

---

## 🚀 Recent Work

- **[Governed AML Triage Agent](https://github.com/mohsinsheikhani/governed-aml-triage-agent)** (LangGraph, Temporal, OpenFGA, LiteLLM, Bedrock AgentCore): drafts the first review of an **anti-money-laundering alert** for a fictional UAE bank. An investigator decides, and closing an alert needs a second approver. Every record the draft cites is checked to exist, personal data is masked before the model call, data stays in one AWS region, and one command stops the agent. Open source, synthetic data.

## 🚀 Flagship Work
*(client systems, described without client names)*


- **Maintenance Triage Agent** (LangGraph, FastAPI, Postgres, MCP): resolves **60–85%** of requests end to end. Human time per ticket went from **4h to 12m**.
- **Agent Eval Harness** (Langfuse, Offline/Online Evals, CI): **14 graders** gate every merge. LLM judges agree with human labels at **95% TPR / 93% TNR**.
- **RAG Retrieval** (Qdrant, OpenAI embeddings): Recall@5 went from **18% to 87%** on a golden set built from real user questions.
- **Model Selection** (LiteLLM gateway): **15x lower** cost per correct answer across 5 models. Also caught a spend loop that would have cost **100x** more.
- **Semantic Caching** (Redis, FastAPI): P95 time to first token dropped from **3.2s to 1.3s** on repeat queries.

## ✍️ Published Articles

- [Cost-Optimize Your AI the Right Way (DEV - Oct 2026)](https://dev.to/mohsinsheikhani/cost-optimize-your-ai-the-right-way-41hk): why the real target is cost per successful outcome, not cost per token. Covers measuring spend, cutting wasted work, and keeping costs in check in production.
- [An AI Gateway Is Not a Router. It's a Governance Layer. (DEV - Jul 2026)](https://dev.to/mohsinsheikhani/an-ai-gateway-is-not-a-router-its-a-governance-layer-2j79): four controls in one LiteLLM gateway. Team and org budgets that reject before spend, PII masking with Presidio, routing and failover, and an audit trail in Langfuse. Full config and demos included.
- [How to Use Claude Code with Qwen models for Free (Linux) (DEV - Jan 2026)](https://dev.to/mohsinsheikhani/how-to-use-claude-code-with-qwen-models-for-free-linux-1fc4): a step-by-step setup that runs Claude Code on Qwen models through Claude Code Router, plus how to fix expired tokens.
- [Hands-On with Amazon Bedrock Agents: Hotel Booking Assistant (DEV - Jun 2025)](https://dev.to/mohsinsheikhani/hands-on-with-amazon-bedrock-agents-hotel-booking-assistant-with-action-groups-and-knowledge-bases-1j): a booking agent that answers room questions from a RAG knowledge base, checks availability, and books rooms through Lambda and DynamoDB action groups.

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Strands Agents](https://img.shields.io/badge/Strands%20Agents-232F3E?style=for-the-badge)
![OpenAI Agents SDK](https://img.shields.io/badge/OpenAI%20Agents%20SDK-412991?style=for-the-badge&logo=openai&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google%20ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Pydantic AI](https://img.shields.io/badge/Pydantic%20AI-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge)
![A2A](https://img.shields.io/badge/A2A-0B1A3A?style=for-the-badge)
![DSPy](https://img.shields.io/badge/DSPy-20BFAE?style=for-the-badge)

![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![Haystack](https://img.shields.io/badge/Haystack-0B1A3A?style=for-the-badge)
![Hindsight](https://img.shields.io/badge/Hindsight-20BFAE?style=for-the-badge)
![Zep](https://img.shields.io/badge/Zep-6E40C9?style=for-the-badge)
![DeepEval](https://img.shields.io/badge/DeepEval-0B1A3A?style=for-the-badge)
![RAGAS](https://img.shields.io/badge/RAGAS-20BFAE?style=for-the-badge)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=for-the-badge)
![Promptfoo](https://img.shields.io/badge/Promptfoo-0B1A3A?style=for-the-badge)

![Temporal](https://img.shields.io/badge/Temporal-000000?style=for-the-badge)
![LiteLLM](https://img.shields.io/badge/LiteLLM-20BFAE?style=for-the-badge)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Bedrock Agents](https://img.shields.io/badge/Bedrock%20Agents-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![ECS](https://img.shields.io/badge/ECS-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white)
![Postgres RLS](https://img.shields.io/badge/Postgres%20RLS-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![RBAC](https://img.shields.io/badge/RBAC-0B1A3A?style=for-the-badge)
![Audit Logging](https://img.shields.io/badge/Audit%20Logging-0B1A3A?style=for-the-badge)

## 📫 Reach Me
**Email:** imohsinsheikhani@gmail.com  ·  **LinkedIn:** [mohsin-sheikhani](https://www.linkedin.com/in/mohsin-sheikhani)

🌱 Building agents or RAG systems and hitting the messy parts (evals, memory, cost, multi-tenancy)? Happy to compare notes. DMs open.

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:20BFAE,45:12506B,100:0B1A3A&height=100&section=footer"/>
</div>
