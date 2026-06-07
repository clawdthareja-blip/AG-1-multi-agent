# Multi-Agent Cross-Jurisdiction Retrieval

**AI Hackathon — The AI Collective Tri-Valley | Humans In AI Week**

## Submission Form Answers

### One-Sentence Pitch

A multi-agent system that splits broad, all-jurisdiction questions across parallel agents that share what they learn, so comparisons cover the full set of jurisdictions instead of a thin sample.

### What problem are you solving?

Broad “compare across all jurisdictions” queries currently run on a single agent that only samples a handful of documents, so the answer is incomplete and the comparison is unreliable.

### Who experiences this problem, and how often?

Legal and compliance researchers running cross-state comparisons hit it on every all-corpus query — the common case whenever someone asks how a rule differs across jurisdictions.

### What inspired the idea?

Failure cases where one heavy jurisdiction took 60–120 seconds alone, and where the same rule lived under different section names in different states, causing agents to repeatedly rediscover the same dead ends.

### Describe your solution in simple language

Split the jurisdictions across several agents working at the same time. Each agent shares what it learns so the others benefit, and the results are combined into one clear comparison answer.

### Why does this matter?

It turns incomplete, single-sample answers into full-coverage cross-jurisdiction comparisons while keeping cheap single-jurisdiction queries fast and unchanged.

### What makes it unique vs. existing alternatives?

The agents learn from each other as they work, and the workload is balanced fairly across them so no single heavy jurisdiction becomes a bottleneck — giving full coverage without slowing down.

### Current Status

Prototype — built on our existing SOTA single-agent retrieval system, Agentoid AR-1, which already outperforms classical and contextual RAG. The fan-out, shared pool, and merge are being added on top of that proven base.

Website: https://www.agentoid.io

### How was AI used?

AI functionality — the agents are LLM-driven navigators and synthesizers — plus AI-assisted coding.

## How the Multi-Agent System Works

This builds on Agentoid AR-1, our state-of-the-art retrieval agent that already outperforms classical and contextual RAG. The multi-agent layer extends it to broad, cross-jurisdiction questions.

When a question only concerns one jurisdiction, it runs on our existing single agent, just as today. When a question spans many jurisdictions, the work is split across several agents that run at the same time.

Each agent handles its own share of the jurisdictions, and the agents share what they learn as they go — so a useful insight found by one helps the others rather than being figured out again. When they finish, their results are combined into a single, easy-to-read comparison answer.

Two things make this work well: the jurisdictions are divided so the workload is balanced fairly across agents, and the broad comparison mode is kept separate from the single-jurisdiction mode so each stays fast and reliable at what it does.

## Diagram

![Multi-agent system overview](multi-agent-diagram.png)
