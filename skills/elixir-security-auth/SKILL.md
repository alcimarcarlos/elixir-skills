---
name: elixir-security-auth
description: Phoenix authentication, signed tokens, tenant isolation, and secret handling. Use when changing auth, admission tokens, or sensitive data.
---

# Elixir Security

Signed tokens need lifecycle, TTL, revocation, and replay protection when the app issues them.

1. Scope every query by tenant/actor.
2. Sign and verify tokens with the project's existing crypto. Use constant-time compares.
3. Rate-limit auth and other public write endpoints.
4. Never log tokens, secrets, or personal data.
5. Fail closed when verification fails.
