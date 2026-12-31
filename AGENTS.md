# Elixir Skills

Canonical skills live in `skills/<name>/SKILL.md`.

FilaPass API is Elixir 1.16 + Phoenix 1.8 + MySQL + Redis. Frontends are Nuxt, not LiveView.

- API work: `elixir-phoenix-api`
- Persistence: `elixir-ecto-data-performance`
- Tokens/tenant: `elixir-security-auth`
- Use Oban, Ash, Nx, or LiveView skills only if those libraries already exist in `mix.exs`.

Keep OpenAPI and token lifecycle rules from the target repo. Validate with `mix test` and `mix format`.
