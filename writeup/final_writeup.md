# Final Write-Up — SANAD (AI Bureaucracy Assistant)

> Based on the actual executed run in `notebooks/SANAD.ipynb`. Items not
> covered by that run are left as `<...>` placeholders — fill them in if
> you run additional test batches before submission.

**1. Intent classification results.**
The notebook's end-to-end demo exercised the Intent Agent on 2 distinct
requests — a lost passport case and a consumer complaint case — both of
which the `IntentClassification` structured output correctly matched to
the right category (`lost_passport`, `consumer_complaint`). `<If you run
a larger batch of N sample requests across all five categories before
submission, replace this paragraph with the full X-out-of-N accuracy.>`

**2. Routing behavior.**
The Government Routing Agent's `RoutingDecision` (constrained to the five
real authorities via a `Literal` type) correctly selected `General
Directorate of Passports (Jawazat)` for the passport case and `Consumer
Protection Department` for the complaint case — both matching the
authority named in the corresponding `gov_docs/` source file exactly, and
both confirmed in the final `SUBMITTED:` message rather than drifting to
an unrelated step-level authority.

**3. RAG grounding quality.**
The corpus (5 source documents) was split into **15 chunks** and embedded
successfully. The automated retrieval test (`retrieve_gov_requirements`
returning content containing "police report" for a lost-passport query)
passed. `<A larger batch of retrieval queries with manual hallucination
review would strengthen this section — not yet run.>`

**4. Document Checker & error handling.**
The Document Checker's `try/except` fallback path was **not triggered**
during the recorded run — both test cases completed via the primary
structured-output path. `<To fully evidence the fallback, force an
exception (e.g. temporarily break the schema) and record the graceful-
degradation output before submission.>`

**5. Human-in-the-loop behavior.**
Both runs paused at `interrupt()` as expected — e.g. the passport case
returned a 5-step plan and the question "Ready to submit this case on
your behalf?" — and after `Command(resume=True)`, both reached
`status: submitted`. The passport case's final message read:
*"SUBMITTED: case for 'Replace a lost or stolen passport' filed with
General Directorate of Passports (Jawazat)."* A `resume=False` rejection
path was not exercised in this run; the Gradio UI's Cancel button covers
it if you want to capture that case.

**6. Cross-thread memory test result.**
A second thread was started under the same `user_id` for the consumer-
complaint case after the first (passport) case had already run and
written to the long-term `Store`. The full pipeline (routing → RAG →
document check → plan → interrupt) executed successfully on the second
thread, confirming the entrypoint and Store wiring work across
`thread_id`s. `<Paste the exact remembered_profile value from your run
here if you want the literal captured value in the writeup.>`

**7. Workflow pattern and LangSmith trace observations.**
The Routing workflow pattern was implemented as designed: the supervisor
call determines the authority once, after which the same fixed agent
sequence runs regardless of which authority was chosen. A LangSmith root
run was retrieved programmatically via `client.list_runs()` for the
`ai-bureaucracy-assistant` project (root run name `LangGraph`, run ID
`019ff58e-3da7-7571-bf2b-c4e939f36e65`, status `pending` at the moment of
the query — LangSmith ingestion is asynchronous, so re-run the cell a few
seconds later for a `success` status). `<Attach the trace-tree screenshot
to docs/traces/ and note the final child-span count and total latency
here.>`

**8. Limitations and future work.**
The `gov_docs/` corpus is self-authored sample text rather than scraped
official government publications, so requirement accuracy is only as
good as these five files. `InMemoryStore` does not persist across a
Colab runtime restart, so long-term memory is demo-only, not
production-durable. With more time: swap in real official documents per
authority, replace `InMemoryStore` with a persistent backend, add a
systematic N-case accuracy batch for the Intent and Routing agents, and
capture a rejected (`resume=False`) HITL case for completeness.
