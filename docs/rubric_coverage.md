# Rubric Coverage Map

| # | Rubric item | Proven in notebook cell(s) | Test | Actual result |
|---|---|---|---|---|
| 1 | Tool calls + Pydantic/`with_structured_output` | Sections 7, 8, 9 | Section 8 tool test | Tools registered: `retrieve_gov_requirements`, `lookup_authority_contact`, `validate_document_checklist` |
| 2 | LLM-supervised routing (no if/else), constrained to real authorities via `Literal` | Sections 9, 10, 13 | `routing_agent` structured output type check | Routed correctly to `General Directorate of Passports (Jawazat)` and `Consumer Protection Department` in the two demo runs |
| 3 | RAG (load/split/embed/store/retrieve/answer) + Agentic RAG justification | Sections 5, 6 | Section 6 retrieval assert | 5 documents → 15 chunks embedded and stored |
| 4 | Checkpointer + thread_id + Store + cross-thread test | Sections 11, 13, 17 | Section 17 assertions | Cross-thread memory persisted (test PASS) |
| 5 | `interrupt()` + `Command(resume=...)` | Sections 12, 15, 16 | Section 16 assertion | Thread 1 paused at interrupt, resumed to `status: submitted` |
| 6 | Functional API (`@task`/`@entrypoint`) + 2 error-handling strategies incl. real RetryPolicy | Sections 10, 13 | Section 10 retry test, Section 19 | All 9 automated tests PASS |
| 7 | Named workflow pattern + justification | Section 14 | N/A — architectural | Routing pattern, justified in-notebook |
| 8 | Real LangSmith tracing + trace-based observation | Sections 3, 18 | Section 18 printed trace URL | Root run retrieved via LangSmith SDK for `ai-bureaucracy-assistant` project |

See `notebooks/SANAD.ipynb` Section 20 for the same table embedded directly
in the notebook, and `writeup/final_writeup.md` for the narrative writeup
based on these results.
