# Elixir Skills

Canonical skills live in `skills/<name>/SKILL.md`.

Detect Elixir, Phoenix, database, and Redis versions from `mix.exs`. Do not assume LiveView.

- API work: `elixir-phoenix-api`
- Persistence: `elixir-ecto-data-performance`
- Tokens/tenant: `elixir-security-auth`
- Use Oban, Ash, Nx, or LiveView skills only if those libraries already exist in `mix.exs`.

- API contract changes: `openapi-contract`, using the OpenAPI file already in the target repo.

Keep token lifecycle rules from the target repo. Validate with `mix test` and `mix format`.
