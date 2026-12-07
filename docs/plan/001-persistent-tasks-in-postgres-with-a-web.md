---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Persistent tasks in Postgres with a web task list
gitops_app: ika100-demo/taskboard37-gitops
status: completed
repos:
- id: taskboard37-gitops
  shape: gitops-app
  summary: Postgres database for the Task API, 2 API replicas in dev, API_URL wiring for the website
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.4
  order: before-merge
  gitops:
  - resource: postgres
    type: database
  - uses: postgres
    component: taskboard37-api
  - replicas: 2
    component: taskboard37-api
    instance: dev
  - env:
      API_URL: http://taskboard37-api
    component: taskboard37-web
  depends_on: []
  done: true
- id: taskboard37-api
  shape: service-python
  summary: Keep tasks in Postgres
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.3
  criteria:
  - Given tasks A, B and C were created through `POST /tasks`, when the service is restarted or replaced
    by a new version against the same database and a client sends `GET /tasks`, then the response is `200`
    with exactly A, B and C in creation order (oldest first, also for tasks created in the same instant),
    each with the same `id`, `title`, `due_date` and `created_at` its create response returned; with no
    task stored in the database the response is `200` with `[]` (system AC-001.1) (replaces AC-001.6)
  - Given the service starts with `DATABASE_URL` pointing at an empty Postgres database, when it starts,
    then it creates the storage it needs by itself without a manual step, and `POST /tasks` and `GET /tasks`
    keep their request body, response fields, `201`/`200` codes and `422` validation exactly as in the
    existing contract (system AC-001.1)
  - Given two instances of the service use the same database, when a client creates a task through one
    instance and then sends `GET /tasks` 10 times alternating between both instances, then every one of
    the 10 responses contains that task (system AC-001.2)
  - 'Given the database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`,
    then the response is `503` with the JSON body `{"detail": "Task storage unavailable"}` within 5 seconds,
    `GET /ready` answers `503` and `GET /health` answers `200`; with the database reachable `GET /ready`
    answers `200` (system AC-001.3)'
  - Given the database is unreachable when the service process starts, when `/health` and `/ready` are
    called, then the process keeps running, `/health` answers `200` and `/ready` answers `503`, and once
    the database is reachable `/ready` answers `200` and `POST /tasks` works without a restart (system
    AC-001.3)
  - Given a `POST /tasks` with a valid body answered `503` because the database was unreachable, when
    the database is reachable again and a client sends `GET /tasks`, then that task is not in the list
    (system AC-001.3)
  arguments: |
    Connection settings come only from the injected DATABASE_URL (and PG* if preferred); no new secret, no other env var.
    Keep the TaskStore seam of spec 001's design (add/list/clear behind get_task_store); tests may run against a real Postgres.
  depends_on: []
  done: true
- id: taskboard37-web
  shape: web-nextjs
  summary: Task list and create form on the start page
  acs:
  - AC-001.4
  - AC-001.5
  - AC-001.6
  - AC-001.7
  - AC-001.8
  criteria:
  - Given the Task API's `GET /tasks` at `API_URL` returns tasks A, B and C, when a person opens the start
    page `/`, then the page shows a task list with A, B and C in the order the API returned them (oldest
    first), each with its title and its `due_date` as `YYYY-MM-DD`, or `No due date` when `due_date` is
    `null`, and the template's welcome content is gone (system AC-001.4)
  - Given the Task API's `GET /tasks` returns `[]`, when a person opens the start page, then the page
    shows the text `No tasks yet` instead of a list, together with the create form (a title field, a due
    date chosen with a date input, a submit button) (system AC-001.5)
  - 'Given the start page is open, when a person enters the title `Buy milk` and the due date `2027-01-15`
    and submits the form, then the website''s server sends `POST /tasks` to `API_URL` with `{"title":
    "Buy milk", "due_date": "2027-01-15"}` (an empty due date is sent as `null`), and within 2 seconds
    and without a manual page reload the created task appears as the last entry of the list and both form
    fields are empty again (system AC-001.6)'
  - Given the start page is open, when a person submits the form with a title that is empty, only whitespace,
    or longer than 200 characters after trimming, then `Title is required (1 to 200 characters)` is shown
    next to the title field, the entered values stay in the form and no `POST /tasks` is sent (system
    AC-001.7)
  - Given the Task API answers `POST /tasks` with `422` and a `detail` item whose `loc` ends in `title`,
    when the person submitted the form, then `Title is required (1 to 200 characters)` is shown next to
    the title field; for a `loc` ending in `due_date` `Due date must be a valid date` is shown next to
    the due date field; in both cases the entered values stay in the form (system AC-001.7)
  - Given the Task API is unreachable, answers `503` or another status the contract does not list, or
    does not answer within 3 seconds, when a person opens the start page, then the page shows `Tasks could
    not be loaded. Try again later.` in place of the list (with the create form) (system AC-001.8)
  - Given the Task API is unreachable, answers `503` or another status the contract does not list, or
    does not answer within 3 seconds, when a person submits a valid create form, then `The task could
    not be saved. Try again later.` is shown, the entered values stay in the form and the list is unchanged
    (system AC-001.8)
  arguments: |
    The browser never calls the Task API: page load and submit go through the website's server (server component plus a
    server action or route handler) to `${API_URL}/tasks`. API_URL is read at request time, not baked in at build time.
  depends_on: []
  done: true
gitops_pin:
- service: taskboard37-api
  overlay: dev
  apply_after: taskboard37-api
  note: the database and DATABASE_URL land with the gitops entry before the merge, so the persistent API
    can go to dev as soon as it merges
- service: taskboard37-web
  overlay: dev
  apply_after: merge_of_all
  note: the task list is only meaningful against the persistent API with 2 replicas; pin after both component
    PRs merged
---

## Decomposition

Three repos, no build dependency between the component repos: the Task API's HTTP contract stays exactly as it is (spec A2), so the website builds against the contract below while the API changes only where tasks are kept. The gitops entry lands first (before-merge) because the API needs `DATABASE_URL` and a second replica to show AC-001.1 to AC-001.3 in dev, and the website needs `API_URL`; injecting `DATABASE_URL` into today's in-memory API is harmless. No shared library: the two components share no code, only the HTTP contract.

## taskboard37-gitops — Postgres database for the Task API, 2 API replicas in dev, API_URL wiring for the website

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4 · **Depends on:** []

Declares the system's one Postgres database (spec A1, A9: no `environments:` limit, so it follows the API into staging and prod on promotion), lets the Task API use it (`DATABASE_URL`, `PG*` from the CloudNativePG Secret), runs the API with 2 replicas in dev as AC-001.2 states, and wires the website to the API's Service at `http://taskboard37-api` (spec notes: server side only). It owns the infrastructure half of AC-001.1 (a database outliving every API instance), AC-001.2 (two replicas sharing it) and AC-001.4 (the website can reach the API). No backups (non-goal). Expose stays as it is: both components are already published.

## taskboard37-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

Replaces the in-memory `TaskStore` with Postgres behind the same seam, so tasks survive restarts and are shared by replicas (AC-001.1, AC-001.2), and adds the outage behaviour of AC-001.3: `503` with `{"detail": "Task storage unavailable"}`, `/ready` tied to the database, `/health` independent of it, and a failed create leaves nothing behind. Its spec 001 criterion AC-001.6 ("since the service started" gives `[]`) is replaced by the first criterion. No data is migrated from memory (spec A3); the request and response format and the validation are unchanged (non-goal).

## taskboard37-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

Replaces the template's welcome content on `/` with the task list, the empty state and the create form (spec A5), fetched and submitted through the website's server against `API_URL`. It checks the title before sending with the API's rule and maps the API's `422` items to the field messages of A7; every other failure shows the AC-001.8 texts (A8: English, worded as in the criteria).

## Contract

Provider: `taskboard37-api`. Consumer: `taskboard37-web`, from its server side only, at the base URL `API_URL` (`http://taskboard37-api` in the cluster). All bodies are `application/json`. No authentication (spec non-goal). The contract of `POST /tasks` and `GET /tasks` is the one of the API's spec 001 (`docs/specs/001-create-and-list-tasks-in-memory/design.md` in taskboard37-api), unchanged; this plan adds only the `503` answer.

### `GET /tasks`

- `200`: a JSON array of task objects, oldest first (creation order), `[]` when none exist. No query parameters.
- `503`: `{"detail": "Task storage unavailable"}` when the database is unreachable.

### `POST /tasks`

Request body:

| Field | Type | Rules |
|---|---|---|
| `title` | string, required | JSON string only; trimmed by the API; 1 to 200 characters after trimming |
| `due_date` | string or null, optional | omitted or `null` = no due date; else exactly `YYYY-MM-DD` and a real calendar date; past dates accepted |
| other fields | — | ignored |

Responses:

- `201`: the created task object.
- `422`: FastAPI's standard body, nothing stored: `{"detail": [{"type": "...", "loc": ["body", "title"], "msg": "...", ...}]}`; `detail` is a non-empty array, an invalid `title` gives an item with `loc` `["body", "title"]`, an invalid `due_date` one with `loc` `["body", "due_date"]`.
- `503`: `{"detail": "Task storage unavailable"}` when the database is unreachable; nothing is stored, also when the database fails part-way through the create.

### Task object

| Field | Type | Meaning |
|---|---|---|
| `id` | string | server-generated UUID v4, lowercase hyphenated; stable across restarts |
| `title` | string | the trimmed title |
| `due_date` | string or null | `YYYY-MM-DD` or `null` |
| `created_at` | string | UTC `YYYY-MM-DDTHH:MM:SS.ffffffZ`; the value returned on create is the value listed later, unchanged |

### Probes (API, for the platform)

- `GET /health`: `200` while the process runs, independent of the database.
- `GET /ready`: `200` when the database answers, `503` when it does not.

### Rules

No shared rules: the API's validation is unchanged and stays defined by its spec 001 contract, and its `422` body is FastAPI's (`loc` is a path array, there is no rule id), which the spec 110 field/rule/message format cannot express; the website, by spec A7, shows its fixed field messages for a `422`, which the generated web contract test (provider message at the field) contradicts.

The rules both sides hold, checked by each repo's own tests: `title` is required, a string, and 1 to 200 characters after trimming leading and trailing whitespace (the website applies the same trim before checking); `due_date` is `null` or a `YYYY-MM-DD` calendar date (the website's date input produces only that form or empty, sent as `null`).

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Try again later."
```

- `422` on `POST /tasks`: the website reads the last element of each item's `loc`; `title` shows `Title is required (1 to 200 characters)` at the title field, `due_date` shows `Due date must be a valid date` at the due date field (spec A7), and the entered values stay. A `422` item naming neither field is treated like an unlisted response.
- `503` (`{"detail": "Task storage unavailable"}`), any status the contract does not list, a body that is not the listed JSON, a refused connection or a timeout: on `GET /tasks` the start page shows `Tasks could not be loaded. Try again later.` in place of the list; on `POST /tasks` the form shows `The task could not be saved. Try again later.` and keeps the entered values. The website never retries a create on its own, so a failed submit creates no task.

### Timeouts

- Website server to `GET /tasks`: 3 seconds; on timeout or a refused connection the load error of AC-001.8 is shown. No retry.
- Website server to `POST /tasks`: 3 seconds; on timeout or a refused connection the save error of AC-001.8 is shown. No retry (a create is not idempotent).
- Task API to Postgres: connect timeout 2 seconds, statement timeout 2 seconds; when exceeded or refused the API answers `503` `{"detail": "Task storage unavailable"}` within 5 seconds of the request and rolls the transaction back. `/ready` checks the database with a 1 second limit and answers `503` when it fails; `/health` never touches the database.
- A slow but answering API (below 3 seconds) is shown normally; AC-001.6's 2 seconds holds in dev with the API and database healthy.

## gitops-app PR

The gitops entry PR (before the component PRs merge) adds the `postgres` resource, `uses: [postgres]` on `taskboard37-api`, `replicas: 2` for `taskboard37-api` in dev, and `API_URL: http://taskboard37-api` on `taskboard37-web`, then renders. After Argo reconciles dev: the CloudNativePG cluster is healthy, two `taskboard37-api` pods are ready and have `DATABASE_URL` set, and `taskboard37-web` has `API_URL=http://taskboard37-api`.

Pins: `taskboard37-api` to dev once its PR merges (verify: create a task, restart both pods, `GET /tasks` still lists it; 10 list calls all contain it); `taskboard37-web` to dev after both component PRs merged (verify: the start page lists the tasks and a created task appears without reload). Staging follows by the existing `after-dev-smoke` promotion; the database comes with the API's staging instance (A9).
