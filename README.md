# Shamanth N

AI engineer building evidence-grounded document AI for finance: due diligence, ESG and regulatory reporting.

Currently at **Vaia Investment Advisory LLP**, working on reporting and research tools for financial institutions.

## Recent work

- **Due diligence platform** — research, extraction and synthesis per report section (FastAPI, PostgreSQL, LangGraph), with every statement traced to a source. Parallel report generation on Celery workers (Redis), deployed on AWS (EC2, Lambda, CloudWatch).
- **ESG and decarbonisation reporting tool** — OCR ingestion of billing and operational documents, deterministic Scope 1-3 emissions, and Gemini-scored drafting against retrieved evidence, traced with LangSmith.
- **VAIA Finance Readiness Benchmark** — 1,194 questions across 7 capability categories and 40 sub-capabilities, scored on 10 frontier and open-weight models. Co-author, arXiv preprint [arXiv:2612.15526](https://arxiv.org/abs/2612.15526) (under review).
- **Newsletter platform** — agentic LLM-graded article ranking behind content-quality guardrails, with EventBridge-scheduled Lambda delivery. Live since January 2026 with 300+ subscribers.

## Selected projects

- **[autopitch](https://github.com/shamanth811/autopitch)** — scores a VC pitch deck section by section with six parallel LangGraph nodes, benchmarks the raise against SEC Form D filings and matches it to S-1 funding rounds via Voyage embeddings in Pinecone. Python, FastAPI, React. Runs locally; there is no hosted demo.
- **[agentic-ai-analyst](https://github.com/shamanth811/agentic-ai-analyst)** — document intelligence over Gemini and ChromaDB: a router that dispatches to question answering, summarisation or schema-constrained JSON extraction over a local retrieval index. Runs locally.

## Stack

Python, FastAPI, LangGraph/LangChain, PostgreSQL, Redis, Celery, Docker, AWS (EC2, Lambda, CloudWatch, EventBridge); Pinecone, ChromaDB, Voyage embeddings; SFT/LoRA, Gemini, Qwen, Llama, Groq.

**Email:** shamanthnagaraj11@gmail.com · **LinkedIn:** [shamanth-n](https://www.linkedin.com/in/shamanth-n/) · **Paper:** [arXiv:2612.15526](https://arxiv.org/abs/2612.15526)
