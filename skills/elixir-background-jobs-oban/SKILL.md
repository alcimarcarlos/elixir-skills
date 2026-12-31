---
name: elixir-background-jobs-oban
description: Oban background jobs, retries, and idempotency. Use when the project already depends on Oban or the task adds durable jobs.
---

# Oban Jobs

Use only if `oban` is in `mix.exs`. FilaPass does not currently depend on Oban. Do not add it unless asked. Jobs must be idempotent, with explicit queue, attempts, and uniqueness when needed.
