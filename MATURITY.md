# Richardson Maturity Model Evaluation — Task Manager API

This document evaluates the Task Management REST API (built in Practical 4)
against the Richardson Maturity Model (RMM) and records the HATEOAS design
that would be needed to reach Level 3.

## Evaluation Table

| Level | Criterion | Does our API satisfy this? | Evidence |
|-------|-----------|------------------------------|----------|
| **0 — The Swamp of POX** | A single URL is used for every operation; the "action" is usually encoded in the request body rather than the URL or HTTP verb. | **No** (this is good — we're past Level 0) | Our API exposes multiple distinct endpoints (`/tasks`, `/tasks/:id`) rather than one catch-all URL like `/api`. |
| **1 — Resources** | Distinct URLs identify distinct resources. | **Yes** | `GET/POST /tasks` addresses the tasks collection; `PUT/DELETE /tasks/:id` addresses a single task resource by its id. Defined in `routes/taskRoutes.js`. |
| **2 — HTTP Verbs** | Correct HTTP verb is used for each operation, and meaningful HTTP status codes are returned for every response (success and error). | **Yes** | `GET /tasks` → 200, `POST /tasks` → 201 (400 on bad body, 415 on missing/invalid `Content-Type`), `PUT /tasks/:id` → 200 (400 on invalid id, 404 if not found), `DELETE /tasks/:id` → 200 (400 on invalid id, 404 if not found). Verified via Postman/curl testing — see `taskController.js`, `checkContentType.js`, `validateTaskId.js`, `notFound.js`, `errorHandler.js`. |
| **3 — Hypermedia Controls (HATEOAS)** | Response bodies include links (`_links`) telling the client what actions/related resources are available next, so URLs don't need to be hardcoded client-side. | **No** | Current responses return only the task's own fields (`id`, `title`, `completed`) with no `_links` object. This is the gap between our current Level 2 API and full Level 3. |

**Conclusion:** The API currently satisfies **Level 2** of the Richardson
Maturity Model. It does not yet implement Level 3 (HATEOAS), which is
addressed in the awareness section below per the assignment's scope
(design only, no implementation required at this stage).

## HATEOAS Awareness (Level 3 design, not implemented)

If this API were extended to Level 3, each task response would include a
`_links` object so a client could discover available actions without
hardcoding URL patterns. Example shape for a single task response:

```json
{
  "id": "123",
  "title": "Task A",
  "completed": false,
  "_links": {
    "self": { "href": "/tasks/123", "method": "GET" },
    "update": { "href": "/tasks/123", "method": "PUT" },
    "delete": { "href": "/tasks/123", "method": "DELETE" }
  }
}
```

- **`self`** — lets the client re-fetch or bookmark this exact resource without reconstructing the URL from scratch.
- **`delete`** — tells the client this task can be removed and exactly how (verb + URL), instead of the client assuming DELETE is always available.

Two links chosen for this awareness exercise: `self` and `delete`.

## Why Most Production APIs Stop at Level 2

In practice, most production REST APIs stop at Level 2 rather than pursuing
full HATEOAS (Level 3). Correct verbs and status codes (Level 2) already
give clients a predictable, cacheable, well-understood contract that maps
cleanly onto standard HTTP semantics and tooling (Postman, API gateways,
monitoring, HTTP caches). Level 3, by contrast, asks the *client* to parse
and follow `_links` dynamically rather than hardcoding endpoints — which
sounds elegant but adds real engineering cost: front-end and mobile clients
still overwhelmingly hardcode routes because it's simpler and faster to
develop against a known, documented contract (e.g. an OpenAPI/Swagger spec)
than to write a generic hypermedia-following client. The payload size and
response complexity also grow with every `_links` entry, which matters at
scale. As a result, HATEOAS tends to show up only in specific ecosystems
(e.g. some hypermedia-driven or API-marketplace products) rather than as a
general industry default — most teams get the practical benefits they need
from a well-documented, consistent Level 2 API.
