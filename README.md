<img src="assets/banner.svg" width="100%" alt="Savyasachi Brahmbhatt, Senior AI Engineer. LLM applications, AI agents, RAG and MCP, from first design to production.">

I design, build and run production AI systems: multi-agent platforms, retrieval-augmented generation (RAG), Text-to-SQL and fine-tuned models. In five years I have shipped them for finance, retail, laboratory and industrial teams, working directly with clients, leading design reviews and mentoring engineers.

**[LinkedIn](https://www.linkedin.com/in/savyasachi-brahmbhatt)** · **[Email](mailto:savyabrahmbhatt@gmail.com)** · Ahmedabad, India · English, Hindi, Gujarati

## Results in production

| 3–5 days → 20 min | 8,000+ a day | 55% less effort | 99.6% uptime |
|:--|:--|:--|:--|
| to build a financial model with an AI assistant | documents processed by a fine-tuned Mistral 7B | for analysts, with Text-to-SQL used by 120+ people a month | on stateless AI services with resilient queues |

## Systems I've built at work

The code is private, so here is what each one does.

| System | What I built | Stack |
|:--|:--|:--|
| **Multi-agent enterprise platform** | Agents that combine hybrid RAG over documents with schema-aware Text-to-SQL. Independent tasks run in parallel, and new data sources plug in without a redesign. | Multi-agent orchestration, RAG, Text-to-SQL |
| **Financial modelling assistant** | An async engine that turns prompts and scanned files into linked financial models, with isolated sessions for 150+ concurrent users. | Python, asyncio, OCR, LLMs |
| **Entity extraction service** | A fine-tuned Mistral 7B behind REST endpoints. Precision rose 18% and recall 15%. | Mistral 7B, fine-tuning, REST APIs |
| **Retail video analytics** | Detection, multi-object tracking and person re-identification on edge devices, so video never leaves the store. | YOLO, tracking, re-identification, edge AI |
| **Azure MLOps** | Model versioning, drift tracking and automated tests, reaching 99.5% deployment reliability with 40% fewer regressions and false alerts. | Azure ML, MLflow, Docker |

## Open-source projects

Personal projects, built with AI coding tools.

| Project | What it shows | Stack |
|:--|:--|:--|
| **[payables-agent](https://github.com/savyabrahmbhatt/payables-agent)** | An AI agent that pays invoices and asks a person when unsure. With 20% of tool calls failing, plain retries paid 33 of 200 invoices twice. Idempotent retries paid none twice. | LangGraph, MCP, TypeScript, OpenTelemetry |
| **[indic-rag-eval](https://github.com/savyabrahmbhatt/indic-rag-eval)** | RAG evaluation in English, Hindi, Gujarati and mixed Gujarati-English. Keyword search found the right lesson for 88% of English questions but 10% of Hindi ones. A glossary raised Hindi to 90%. | Claude API, embeddings, LLM evals, MCP |
| **[model-drift-monitor](https://github.com/savyabrahmbhatt/model-drift-monitor)** | When to retrain a deployed model, tested on 41,188 real bank calls. Checking predictions against real answers matched constant retraining with 9 retrains instead of 15. | scikit-learn, MLflow, FastAPI |
| **[Lock In](https://github.com/savyabrahmbhatt/lockin)** | A voice AI planner for Android and iOS. An LLM coach interviews you, then builds and edits your week by voice. | React Native, Expo, Claude, OpenAI, Gemini |

## Tech stack

| Area | Tools |
|:--|:--|
| **Generative AI and LLMs** | Claude, OpenAI, Gemini, Llama, Mistral, DeepSeek, prompt engineering, fine-tuning, vLLM, Hugging Face |
| **AI agents** | LangGraph, LangChain, LlamaIndex, CrewAI, Model Context Protocol (MCP), tool calling, multi-agent orchestration, human-in-the-loop |
| **RAG and search** | Hybrid retrieval, re-ranking, embeddings, pgvector, Pinecone, ChromaDB, Weaviate |
| **Evaluation and observability** | LLM evals, guardrails, OpenTelemetry, drift monitoring |
| **Machine learning and vision** | PyTorch, TensorFlow, scikit-learn, YOLO, SAM, OpenCV, OCR |
| **Backend** | Python, SQL, FastAPI, Flask, asyncio, PostgreSQL, microservices |
| **Cloud and MLOps** | AWS (Bedrock, IoT Core), Azure ML, GCP Vertex AI, Docker, Kubernetes, GitHub Actions, MLflow, Airflow |
