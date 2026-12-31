---
name: elixir-ecto-data-performance
description: Ecto schemas, queries, transactions, and index use. Use when changing persistence, migrations, or query performance.
---

# Ecto Performance

FilaPass persists in MySQL via MyXQL and uses Redis for ephemeral state.

1. Preload intentionally. Paginate lists.
2. Keep transactions short. Put Redis/network I/O outside DB transactions when possible.
3. Add indexes that match real filters.
4. Do not store durable admission history only in Redis.
