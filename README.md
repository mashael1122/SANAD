# SANAD | سند

**SANAD** is an AI-powered government procedure assistant developed as a capstone project for the **Building Agentic AI Systems** course by **SDAIA Academy** in collaboration with **Daico Academy**.

The system helps users navigate complex government procedures by understanding their request, identifying the appropriate authority, retrieving relevant requirements, checking required documents, and generating a clear step-by-step action plan.

## Project Overview

SANAD is designed to assist users with procedures such as:

* Opening an e-commerce store
* Resolving a rental dispute
* Replacing a lost passport
* Obtaining a business license
* Filing a complaint

The workflow begins by classifying the user's intent and routing the request to the appropriate simulated government authority. It then uses **Agentic RAG** to retrieve relevant requirements, checks the user's documents, and generates an action plan. Before submission, the system requires **Human-in-the-Loop approval**.

## Key Features

* **Intent Classification** — Understands the user's request and identifies the required government procedure.
* **LLM-Based Routing** — Routes each case to the appropriate authority using structured LLM output.
* **Agentic RAG** — Retrieves relevant government procedure requirements from a vector database.
* **Document Checklist Validation** — Checks the user's available documents against procedure requirements.
* **AI Action Planning** — Generates clear steps for completing the procedure.
* **Human-in-the-Loop** — Requires user confirmation before final submission.
* **Short-Term & Long-Term Memory** — Maintains case context and remembers useful information across different sessions.
* **LangSmith Observability** — Provides tracing and monitoring of the agent workflow.
* **Gradio Interface** — Provides an interactive interface connected directly to the agent workflow.

## System Workflow

```text
User Request
     ↓
Intent Classification Agent
     ↓
Government Routing Agent
     ↓
Requirement Collector
     ↓
Agentic RAG
     ↓
Document Checker
     ↓
Action Planner
     ↓
Human-in-the-Loop Confirmation
     ↓
Final Submission
```

The project follows the **Routing workflow pattern**, where an LLM supervisor determines the appropriate path before specialized agents handle the remaining steps.

## Technologies Used

* Python
* LangChain
* LangGraph
* Google Gemini
* Chroma Vector Database
* RAG (Retrieval-Augmented Generation)
* Pydantic Structured Outputs
* LangSmith
* Gradio
* Google Colab

## Agent Architecture

SANAD uses multiple specialized AI components:

**Intent Agent**
Identifies and classifies the government procedure requested by the user.

**Government Routing Agent**
Determines the appropriate authority using LLM-based structured routing.

**Requirement Collector**
Uses Agentic RAG to retrieve the relevant requirements for the selected procedure.

**Document Checker**
Compares the user's available documents with the required document checklist.

**Action Planner**
Creates a clear step-by-step plan for completing the procedure.

**Human Confirmation**
Uses LangGraph's `interrupt()` and `Command(resume=...)` flow to ensure the user approves the action before submission.

## Memory & Reliability

The system uses:

* **MemorySaver** for thread-level short-term memory.
* **InMemoryStore** for cross-thread long-term memory.
* **RetryPolicy** for handling transient failures in agent tasks.
* Additional error handling through fallback mechanisms.

This allows SANAD to maintain state, recover from temporary failures, and preserve useful information between different cases.

## RAG Architecture

SANAD implements **Agentic RAG** rather than a fixed retrieval pipeline. Retrieval is exposed as a tool, allowing the Requirement Collector agent to decide when and how to retrieve information based on the user's request.

The knowledge base is processed through document loading, text splitting, embeddings, and storage in a **Chroma vector database** before being retrieved by the agent.

## Human-in-the-Loop

Before a case is considered submitted, SANAD pauses the workflow and requests user confirmation.

This ensures that important actions are not automatically completed without explicit approval from the user.

## Team

Developed by:

* **Mashael Alshathri**
* **Leen Alrayes**
* **Munnera Alkhamis**
* **Aljawharah Alabdulkarem**

## Program

**Course:** Building Agentic AI Systems
**Provided by:** SDAIA Academy × Daico Academy

## Disclaimer

The government-procedure documents used in this project are synthetic sample documents created for demonstration and academic purposes. SANAD is a capstone prototype and should not be treated as an official source of government information.

---

**SANAD | سند**
*Making complex procedures easier to understand and navigate.*
