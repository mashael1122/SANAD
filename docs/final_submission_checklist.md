# Final Submission Checklist — AI Bureaucracy Assistant

## Rubric item 1 — Agent fundamentals
- [ ] Every LLM output consumed by code uses `with_structured_output` + a Pydantic model
- [ ] `retrieve_gov_requirements`, `lookup_authority_contact`,
      `validate_document_checklist` are called via `.invoke(...)`, not as bare
      Python functions
- [ ] Section 8 tool test passes

## Rubric item 2 — Multi-agent architecture
- [ ] No `if/else` or keyword string-matching used to decide routing anywhere
- [ ] `RoutingDecision` is produced by an LLM call with structured output
- [ ] Confirmed in a run where routing correctly separates at least 3 distinct
      authorities

## Rubric item 3 — RAG
- [ ] Real files loaded from `gov_docs/` via `TextLoader` (not inline strings
      passed straight into a prompt)
- [ ] Documents actually split into more chunks than source files
- [ ] Embeddings stored in Chroma and retrieved via `.invoke`
- [ ] RAG architecture (Agentic RAG) explicitly named and justified in Section 6
- [ ] Retrieval test assertion passes

## Rubric item 4 — State
- [ ] `MemorySaver` checkpointer attached to the `@entrypoint`
- [ ] `thread_id` used and shown to scope state to one case
- [ ] `InMemoryStore` attached and used for a fact that must survive across
      threads
- [ ] Cross-thread test (Section 17) run and passing, with the actual
      `remembered_profile` value captured

## Rubric item 5 — Human-in-the-loop
- [ ] `interrupt()` called before the consequential `submit_application` step
- [ ] First `.invoke()` call demonstrably pauses (interrupt payload returned,
      not a final result)
- [ ] `Command(resume=True)` successfully resumes and reaches
      `status: submitted`
- [ ] (Optional, stronger evidence) a rejected/`resume=False` path also tested

## Rubric item 6 — LangGraph Functional API
- [ ] Only `@task` / `@entrypoint` used — no `StateGraph`, `add_node`, or
      `add_edge` anywhere in the notebook
- [ ] A real `RetryPolicy` attached to at least one `@task`
      (`intent_agent`), with a test showing a simulated transient failure
      is retried
- [ ] A second, distinct error-handling strategy present (guarded
      `try/except` fallback in `document_checker`)

## Rubric item 7 — Workflow pattern
- [ ] One workflow pattern (Routing) explicitly named
- [ ] Written justification for why it fits this problem, and why the
      alternatives (e.g. orchestrator-workers) were not chosen

## Rubric item 8 — LangSmith
- [ ] `LANGCHAIN_TRACING_V2=true` set before any LLM/graph calls are made
- [ ] `LANGCHAIN_PROJECT` set to a project name used consistently
- [ ] Trace-based observation pulled programmatically via the LangSmith SDK
      (Section 18), not just described from memory
- [ ] Screenshot of the actual trace tree saved to `docs/traces/` and
      referenced in the README

## Packaging
- [ ] Repository matches the structure in the README
- [ ] `.gitignore` present and excludes secrets, `chroma_gov_db/`, checkpoints
- [ ] Programme, cohort, track, and team-member placeholders filled in
      (README + notebook header)
- [ ] `writeup/final_writeup.md` completed with **actual** observed results,
      not hypothetical ones
- [ ] All "Expected output" blocks in the notebook replaced with actual
      captured output, or clearly left as "Expected output" where a cell
      genuinely was not re-run before submission
- [ ] Notebook runs top-to-bottom in a fresh Colab runtime without manual
      intervention (aside from the intentional HITL pause)
