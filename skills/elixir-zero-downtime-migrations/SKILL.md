---
name: elixir-zero-downtime-migrations
description: Expand/contract Ecto migrations and safe backfills. Use when changing production MySQL schema.
---

# Ecto Zero-Downtime Migrations

Add compatible schema first, backfill in batches, switch reads, then remove old columns later. Keep migrations reversible when the project expects that. Avoid locking large tables.
