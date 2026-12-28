# Hi, I’m Quan 👋

I’m looking for **AI Agent Engineer** roles or opportunities to build **agent harnesses**.

**Email** · [axdq3888@gmail.com](mailto:axdq3888@gmail.com)

I build tools for running and debugging AI agents, with a focus on orchestration, sandboxing, and recovery after failures.

**If the worker finished, why was the coordinator still waiting?**

In [Orca](https://github.com/stablyai/orca/pull/85786), a completion notice could go unread when a terminal reconnected to a run. I fixed the coordinator’s wake-up logic so it could collect the result without waiting for new terminal output.

## Selected work

**[SourceLens](https://github.com/Quan-030/SourceLens)** is a Codex skill I built for developers getting to know a codebase. It traces one example through the code, maps the flow in a diagram, and links each step to the source.

In [Cindy’s Kiro plugin](https://github.com/makecindy/cindy-official-plugins/pull/803), I isolated model queries by account and session so concurrent requests wouldn’t return another account’s model list.

[More merged pull requests →](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AQuan-030+is%3Apublic&type=pull)

## Current focus

I’m exploring how execution traces can distinguish a bad tool choice from a timeout, and how to check what an agent remembers after context compression.

## Background

I’m pursuing a master’s in software engineering at Zhejiang Normal University.

- **360 安全科技** — Sandbox recovery for a cloud storage agent
- **每日互动** — Clause retrieval for healthcare contracts
- **杭州旭浩成科技** — Fine-tuning models to turn print requests into structured orders
