<img src="assets/banner.svg" width="100%" alt="Savyasachi Brahmbhatt, Senior AI Engineer. LLM applications, AI agents, RAG and MCP, from first design to production.">

I architect and ship production AI systems: multi-agent orchestration, hybrid RAG, schema-aware Text-to-SQL, LLM fine-tuning, edge computer vision, and the MLOps that keeps them reliable. Over five years I've moved from Azure MLOps and time-series models to LLM platforms and agentic systems, and I still own the parts around the model: async backends, retrieval, evaluation, CI/CD and observability.

**[LinkedIn](https://www.linkedin.com/in/savyasachi-brahmbhatt)** · **[Email](mailto:savyabrahmbhatt@gmail.com)** · Ahmedabad, India · English, Hindi, Gujarati

## Production impact

| −42% latency | +18% precision, +15% recall | 99.6% uptime | −38% incidents |
|:--|:--|:--|:--|
| Async, session-aware LLM backends for chat, file ingestion and model jobs | Fine-tuned Mistral 7B for entity extraction, at 8,000+ documents a day | Stateless services behind resilient queues | Containerised CI/CD with model versioning and observability |

## Systems I've designed and built

The code is proprietary, so this covers the design and the outcome.

### Agentic AI and LLM platforms · 2023 to now

- **Multi-agent enterprise intelligence platform.** Hybrid RAG over unstructured knowledge, combined with schema-aware Text-to-SQL. Retrieval, query execution, orchestration and response synthesis are decoupled components, so independent subtasks fan out in parallel and new data sources plug in incrementally.
- **Financial modelling engine.** An async conversational and computation engine that turns prompts and OCR-extracted files into synchronised financial models. It isolates state per session for 150+ concurrent users and cut model build time from 3–5 days to 20 minutes.
- **RAG-aided Text-to-SQL.** Table retrieval from ChromaDB narrows the schema context before SQL generation over PostgreSQL, with session memory. It cut analyst query effort by 55% for 120+ non-technical users a month.
- **Domain entity extraction.** Fine-tuned Mistral 7B served over REST, with precision up 18% and recall up 15% on domain entities.

### Computer vision and edge inference · 2026

- **Retail video analytics.** YOLO detection, multi-object tracking, person Re-ID and zone-based dwell-time analytics on on-site edge boxes. Inference stays local to each store.
- **Automated laboratory inspection.** A YOLO + SAM pipeline integrated with robotic gantry control, video streaming, and MQTT and AWS IoT Core messaging. Inference, business rules and alerting sit behind separate service boundaries, so models can be swapped without breaking downstream API contracts.

### MLOps and applied ML · 2021 to 2023

- **Azure MLOps.** Azure ML, MLflow, Docker and Azure DevOps CI/CD, at 99.5% deployment reliability. Drift tracking and automated tests cut regressions and false alerts by 40%.
- **Low-latency retrieval.** Real-time streaming and Pinecone vector search with tuned schemas and indexing, cutting retrieval and inference latency by 45%.
- **Predictive maintenance.** Time-series models on IoT telemetry that reduced unplanned downtime by 25%.

## Open source

Personal projects, built with AI coding tools.

| Project | Engineering problem | Result | Stack |
|:--|:--|:--|:--|
| **[payables-agent](https://github.com/savyabrahmbhatt/payables-agent)** | Safe side effects for tool-calling agents under partial failure | At a 20% tool fault rate, idempotent retries completed 200 of 200 runs with no duplicate payments. Naive retries duplicated 33. | LangGraph, MCP, TypeScript, OpenTelemetry |
| **[ai-sre-agent](https://github.com/savyabrahmbhatt/ai-sre-agent)** | Bounding what an LLM agent can change in production | Under random plans, 28% of runs made an outage worse without guardrails, and none with a policy gate and a careful approver. With a careless approver, the gate didn't help. | LangGraph, Claude, FastAPI |
| **[indic-rag-eval](https://github.com/savyabrahmbhatt/indic-rag-eval)** | Cross-lingual retrieval in Hindi, Gujarati and code-mixed queries | BM25 recall@1 fell from 88% in English to 10% in Hindi. Query expansion recovered it to 90%. | BM25, multilingual E5, RRF, Claude, MCP |
| **[model-drift-monitor](https://github.com/savyabrahmbhatt/model-drift-monitor)** | Retraining policy under distribution drift | A calibration trigger matched the Brier score of retraining on every batch, with 9 retrains instead of 15. PSI fired on every batch. | scikit-learn, MLflow, FastAPI |
| **[Lock In](https://github.com/savyabrahmbhatt/lockin)** | Token-efficient LLM planning on mobile | A planner that builds the week's skeleton first, then details each day in parallel. Task-level voice edits send only that task. | React Native, Expo, Claude, OpenAI, Gemini |

## Technical stack

| Area | Tools |
|:--|:--|
| **Agentic AI** | LangGraph, LangChain, LlamaIndex, CrewAI, Model Context Protocol (MCP), tool calling, multi-agent orchestration, human-in-the-loop |
| **LLMs and Generative AI** | Claude, OpenAI, Gemini, Llama, Mistral, DeepSeek, fine-tuning, vLLM, Hugging Face Transformers, structured outputs, prompt engineering |
| **Retrieval** | Hybrid search, re-ranking, embeddings, pgvector, Pinecone, ChromaDB, Weaviate |
| **Evaluation and observability** | LLM evals, guardrails, OpenTelemetry tracing, model and prompt versioning, drift monitoring |
| **ML and computer vision** | PyTorch, TensorFlow, scikit-learn, YOLO, SAM, OpenCV, multi-object tracking, OCR |
| **Backend and data** | Python, SQL, asyncio, FastAPI, Flask, PostgreSQL, event-driven microservices, message queues, ETL |
| **Cloud and MLOps** | AWS (Bedrock, IoT Core), Azure ML, GCP Vertex AI, Docker, Kubernetes, GitHub Actions, MLflow, Airflow |
