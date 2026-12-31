---
name: elixir-phoenix-api
description: Phoenix JSON API routers, plugs, controllers, and contracts. Use when adding or changing HTTP endpoints in a Phoenix API.
---

# Phoenix API

Treat the target as an API-first Phoenix service when that is the repo shape. LiveView is not the default.

1. Read router, plugs, controllers, contexts, and tests.
2. Fix the contract first. Update the repo OpenAPI file with `openapi-contract` when that skill is installed.
3. Authenticate and authorize in plugs. Keep rules in contexts.
4. Return bounded, explicit JSON. Do not leak structs or internals.
5. Test with ConnCase: success, invalid, unauthorized, not found.
