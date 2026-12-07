---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web task list
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with a web task list

## Problem

The Task API keeps tasks in the memory of one service instance: every restart or redeploy empties the list, and with more than one replica each replica shows a different list. The website was just created from the template and shows no tasks at all, so the only way to record or read a task is to call the API by hand. People who want to use the taskboard therefore cannot rely on it to remember anything and have no screen to work with. Storing tasks in a Postgres database of the system and giving the website a task list with a create form makes the taskboard usable for the first time.

## Stories

As a taskboard user, I want the tasks I create to still be there after the system is restarted or updated, so that I can rely on the board as my record of work.
**Repos:** taskboard37-gitops, taskboard37-api

As a taskboard user, I want to see all tasks on the website, so that I know what is recorded without calling the API.
**Repos:** taskboard37-web, taskboard37-gitops

As a taskboard user, I want to create a task with a title and an optional due date on the website, so that I can record work without any tools.
**Repos:** taskboard37-web, taskboard37-api, taskboard37-gitops

## Acceptance criteria

- **AC-001.1** Given tasks A, B and C were created through `POST /tasks` of the Task API, when every instance of the Task API is restarted or replaced by a new version and a client then sends `GET /tasks`, then the response is `200` with exactly A, B and C in creation order, each with the same `id`, `title`, `due_date` and `created_at` its create response returned.
- **AC-001.2** Given the Task API runs with 2 replicas, when a client creates a task with `POST /tasks` and then sends `GET /tasks` 10 times, then every one of the 10 responses contains that task.
- **AC-001.3** Given the Task API's database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is `503` with a JSON body `{"detail": "Task storage unavailable"}`, `/ready` answers `503`, `/health` still answers `200`, and once the database is reachable again no task from the failed `POST` appears in `GET /tasks`.
- **AC-001.4** Given tasks A, B and C exist, when a person opens the website's start page, then the page shows a task list with A, B and C in creation order (oldest first), each showing its title and its due date as `YYYY-MM-DD`, or `No due date` when it has none.
- **AC-001.5** Given no task exists, when a person opens the website's start page, then the page shows the text `No tasks yet` instead of a list, together with the create form.
- **AC-001.6** Given the start page is open, when a person enters the title `Buy milk` and the due date `2027-01-15` in the create form and submits it, then within 2 seconds and without a manual page reload the task appears as the last entry of the list, the form fields are empty again, and `GET /tasks` of the Task API returns that task with `title` `"Buy milk"` and `due_date` `"2027-01-15"`.
- **AC-001.7** Given the start page is open, when a person submits the create form with a title that is empty, only whitespace, or longer than 200 characters after trimming, then the message `Title is required (1 to 200 characters)` is shown next to the title field, the entered values stay in the form, and no task is created.
- **AC-001.8** Given the Task API is unreachable or answers `503`, when a person opens the start page, then the page shows `Tasks could not be loaded. Try again later.` in place of the list; and when a person submits the create form in that state, then the message `The task could not be saved. Try again later.` is shown, the entered values stay in the form, and no task is created.

## Non-goals

- Editing, completing or deleting tasks, in the API or on the website.
- Users, login or per-user task lists: anyone who can reach the website or the API may see and create tasks, as decided for the Task API (its spec 001, answered 2026-12-07).
- Pagination, filtering, sorting options or search; the list shows every task.
- Fields beyond title and due date.
- Moving tasks that live in a running API instance's memory today into the database.
- Database backups and restore; a later spec can turn them on.
- Changes to the existing request and response format or validation rules of `POST /tasks` and `GET /tasks`.

## Assumptions

- **A1** The system gets one Postgres database, declared as a resource of the system, used only by the Task API; the website never reads the database and works only through the Task API (other option: the website reads the database directly; affects AC-001.1, AC-001.2, AC-001.6).
- **A2** The Task API keeps its existing contract of `POST /tasks` and `GET /tasks` unchanged (fields, `201`/`200`, `422` validation, title trimmed to 1 to 200 characters, `due_date` as `YYYY-MM-DD`); only where tasks are kept changes (other option: a versioned or extended API; affects AC-001.1, AC-001.6, AC-001.7).
- **A3** Tasks held in memory by a running Task API at the switch are not moved: the list starts empty in each environment once the database is in use, because in-memory tasks are lost on every restart today anyway (other option: a one-off copy; affects AC-001.1).
- **A4** A database outage answers `503` with `{"detail": "Task storage unavailable"}` and makes the API not ready, while liveness stays healthy so that the instance is not restarted in a loop (other option: `500`, or liveness failing too; affects AC-001.3).
- **A5** The task list and the create form live on the website's start page and replace the template's welcome content (other option: a separate `/tasks` page; affects AC-001.4 to AC-001.8).
- **A6** The website shows tasks in the API's order, oldest first, with the due date in the stored `YYYY-MM-DD` form and `No due date` for none (other option: newest first, a localized date format; affects AC-001.4, AC-001.6).
- **A7** The website checks the title before sending (same rule as the API: 1 to 200 characters after trimming) and also shows the message of AC-001.7 when the API answers `422` for `title`; a `422` for `due_date` shows `Due date must be a valid date` next to the due date field; the due date is chosen with a date input, so free-text dates cannot be entered (other option: validation in the API only; affects AC-001.7).
- **A8** Error and empty-state texts are English and worded as in AC-001.5, AC-001.7 and AC-001.8 (other option: other wording or languages; affects AC-001.5, AC-001.7, AC-001.8).
- **A9** The database exists in every environment the Task API runs in (today dev; staging and prod follow on promotion); `environments:` is not limited (other option: dev only; affects AC-001.1 to AC-001.3).

## Notes for the architect

- The Task API's own spec 001 (`001-create-and-list-tasks-in-memory`, status done) lists persistence as a non-goal and keeps tasks in memory (its A7); its AC-001.6 ("no task has been created since the service started" gives `[]`) no longer holds once tasks survive restarts. The component spec derived for taskboard37-api should mark that criterion `superseded by` its new persistence criterion.
- The website should call the Task API from its server side through a system-wired `API_URL` (the API's Service name inside the namespace), so that the browser does not need to reach the API's host.

## Open questions

<!-- Only what may not be decided by default (spec 149): security or access, money, destroying or migrating data, or a request too ambiguous to build. Approval is refused while any is open. Strike answered ones (~~…~~) and fold the answer into the criteria. -->

None.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-07 created
- 2026-12-07 priority P1 proposed: P1: normal bug or feature
- 2026-12-07 approved
- 2026-12-07 building
- 2026-12-07 done
