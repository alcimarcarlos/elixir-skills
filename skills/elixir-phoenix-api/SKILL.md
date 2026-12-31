---
name: elixir-phoenix-api
description: Phoenix JSON API routers, plugs, controllers, and contracts. Use when adding or changing HTTP endpoints in a Phoenix API.
---

# Phoenix API

FilaPass is an API-first Phoenix service: waiting room, tokens, admission, OpenAPI. LiveView is not the default.

1. Read router, plugs, controllers, contexts, and tests.
2. Fix the contract first. Update OpenAPI when the project requires it.
3. Authenticate and authorize in plugs. Keep rules in contexts.
4. Return bounded, explicit JSON. Do not leak structs or internals.
5. Test with ConnCase: success, invalid, unauthorized, not found.
