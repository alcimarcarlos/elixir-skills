---
name: elixir-core-mix-otp
description: Elixir Mix and OTP structure, supervision, and runtime config. Use when changing application boot, processes, or project layout.
---

# Elixir Core

Confirm Elixir, Phoenix, adapter, and database libraries in `mix.exs` before adding OTP patterns.

1. Follow the existing supervision tree and context boundaries.
2. Add processes only for real concurrency or ownership. Prefer functions and contexts for request work.
3. Keep runtime config in `config/runtime.exs`.
4. Run `mix test` and `mix format` when those tasks exist.
