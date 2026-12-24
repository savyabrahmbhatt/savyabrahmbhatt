# Savyasachi Brahmbhatt

**Senior AI Engineer (LLM applications, AI agents, RAG, LLM evaluation). I take agents from idea to production, and measure whether they work.**

Five years of building production AI and machine learning systems in Python, working with client, product and QA teams across finance, retail, laboratory and industrial software. I'm based in Ahmedabad, India, and work in English, Hindi and Gujarati.

[LinkedIn](https://www.linkedin.com/in/savyasachi-brahmbhatt) · [Email](mailto:savyabrahmbhatt@gmail.com)

## Projects

### [indic-rag-eval](https://github.com/savyabrahmbhatt/indic-rag-eval)

Does a RAG assistant still work when people ask in Hindi, Gujarati, or mixed Gujarati-English? On 40 test questions, keyword search over English lessons found the right one first for 88% of English questions and only 10% of Hindi ones. The project is a reference implementation of an evaluation suite: retrieval scores with confidence intervals, code checks and a model grader for answers, a Claude assistant with citations, and an MCP server.

`Python` `Claude API` `MCP` `RAG` `LLM evaluation`

### [payables-agent](https://github.com/savyabrahmbhatt/payables-agent)

An agent that pays supplier invoices and stops to ask a person when something looks off. I made 20% of its tool calls fail: with plain retries, 33 of 200 runs paid an invoice twice. With idempotency keys, all 200 finished and none paid twice.

`LangGraph` `TypeScript` `MCP` `Claude API` `OpenTelemetry`

### [model-drift-monitor](https://github.com/savyabrahmbhatt/model-drift-monitor)

When should a deployed model be retrained? Replaying 41,188 real bank calls in order, the common input-drift alarm (PSI) fired after every batch. Checking predictions against real answers matched its accuracy with 9 retrains instead of 15.

`scikit-learn` `MLflow` `FastAPI` `Monitoring`

### [Lock In](https://github.com/savyabrahmbhatt/lockin)

A mobile planner you talk to. It interviews you about your goals, then builds a balanced week and changes it by voice. Speech is transcribed on the phone, and editing a task sends the model only that task, not the whole week.

`React Native` `Expo` `Claude, OpenAI and Gemini APIs`

## Work I've shipped

The code is private, so here is what each system did.

| System | What it did |
|---|---|
| **Financial modelling assistant** | Turned prompts and scanned files into linked financial models. Cut build time from 3–5 days to 20 minutes, with 150+ concurrent users. |
| **Text-to-SQL assistant** | Let 120+ non-technical users a month query PostgreSQL in plain language, with 55% less query effort for analysts. |
| **Entity extraction** | Fine-tuned Mistral 7B, raising precision by 18% and recall by 15%. Processes 8,000+ documents a day. |
| **Enterprise knowledge platform** | Multi-agent system combining hybrid RAG over documents with Text-to-SQL over databases. Independent tasks run in parallel, and new data sources can be added without a redesign. |

## What I work with

**LLM systems:** agent orchestration, tool calling, hybrid retrieval, fine-tuning, LangGraph, LangChain, LlamaIndex, vLLM, Hugging Face<br>
**Backend and data:** Python, FastAPI, asyncio, PostgreSQL, pgvector, Pinecone, ChromaDB<br>
**Running it:** Docker, Kubernetes, GitHub Actions, MLflow, OpenTelemetry, AWS, Azure
