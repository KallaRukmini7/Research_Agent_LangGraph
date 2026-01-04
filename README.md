# Research_Agent_LangGraph
# AUTONOMOUS RESEARCH AGENT USING LANGGRAPH

## ABSTRACT

Large Language Models (LLMs) are powerful text generators, but they lack autonomy, verification, and iterative reasoning.  
This project presents an **Autonomous Research Agent** that transforms an LLM into a **stateful, multi-step, self-improving system** using **LangGraph**.

The system incorporates **planning, web-based research, source verification, critique–revision loops, and confidence estimation**, resulting in higher-quality, more reliable outputs compared to traditional prompt-based approaches.

---

## MOTIVATION

Prompt-only LLM systems suffer from fundamental limitations:

- No explicit reasoning steps  
- No verification of external information  
- No iteration or quality control  
- High risk of hallucinations  

This project addresses these issues by designing an **agentic workflow** inspired by human research and editorial processes.

---

## WHAT IS AN AI AGENT?

An AI agent is **not a single prompt**.  
It is a **system** composed of:

- **STATE** – persistent shared memory  
- **TOOLS** – web search, APIs, databases  
- **DECISION LOGIC** – conditional routing  
- **ITERATION** – feedback-driven improvement  

Instead of:
This repository implements a modular, agentic workflow designed to transform high-level queries into verified, structured reports.

## Overview
Agents in this system follow a rigorous operational cycle:
**GOAL** → **PLAN** → **ACT** → **OBSERVE** → **DECIDE** → **ITERATE** → **FINALIZE**

---

## System Architecture

The architecture ensures that reasoning is separated from retrieval and writing, creating a "checks and balances" system.

1.  **User Query:** The initial prompt or research topic.
2.  **Planner Agent:** Deconstructs the query into a multi-step roadmap.
3.  **Research Agent:** Fetches raw data from Wikipedia and Web APIs.
4.  **Source Verification:** Filters data for credibility and factual consistency.
5.  **Writer Agent:** Drafts the content based on verified facts.
6.  **Critic Agent:** Reviews the draft for quality and accuracy.
7.  **Revision Loop:** If the critic identifies issues, the Writer and Critic iterate.
8.  **Final Output:** Delivers the content with a **Confidence Score**.

---

## Core Components

### 📋 Planner Agent
Decomposes high-level queries into explicit research steps.
* **Purpose:** Prevents shallow reasoning and ensures comprehensive topic coverage.
* **Method:** Outputs a structured 5-point plan (Background → Key Concepts → Source Collection → Synthesis → Review).

### 🔍 Research Agent
Retrieves external information using specialized tools.
* **Responsibilities:** Query external sources and store raw factual data in a shared state.
* **Constraint:** This agent **does not** generate final prose; it only gathers information.

### ⚖️ Source Verification Agent
Acts as a factual filter to significantly reduce hallucinations.
* **Verification Criteria:**
    * **Source Reputation:** Domain authority.
    * **Factual Consistency:** Cross-referencing findings across multiple sources.
    * **Speculation Detection:** Identifying and flagging non-factual or biased claims.

### ✍️ Writer Agent
Synthesizes the plan and the verified data into a cohesive article.
* **Constraints:** Strictly adheres to the provided sources; never invents facts.

### 🛡️ Critic Agent (Quality Gate)
Evaluates the draft based on five pillars: **Accuracy, Structure, Clarity, Completeness, and Engagement.**

---

## The Revision Loop
If the Critic Agent does not approve the draft, the system triggers a conditional loop:

* **Logic:** `Writer revises based on critique` $\rightarrow$ `Critic reviews again`.
* **Termination:** The loop breaks once the draft is **Approved** or the **Max Revisions** limit is hit.

---

## State Management
The system utilizes a shared, typed state passed across all agents. **LangGraph** ensures single-writer updates and deterministic execution.

```python
class ResearchState(TypedDict):
    topic: str
    plan: List[str]
    research_data: str
    verified_sources: list
    draft: str
    critique: str
    revision_count: int
    max_revisions: int
    final_output: str
    messages: List[str]
```

## TECHNOLOGY STACK

* LANGGRAPH – AGENT ORCHESTRATION
* LANGCHAIN – TOOLING AND INTEGRATIONS
* CHATGROQ (LLAMA-3.3-70B) – LLM REASONING
* WIKIPEDIA API – EXTERNAL KNOWLEDGE
* PYTHON – CORE IMPLEMENTATION
## Conclusion
While LLMs are powerful text generators, this multi-agent architecture transforms them into reliable, fact-driven research systems by enforcing a structured editorial workflow.

