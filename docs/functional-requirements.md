# Functional requirements and use cases

## Scope and basis
This document describes the implementation in `app/main.py`, `schemas.py`, `service.py` and `store.py` as inspected on 2026-12-14. It is a reverse-engineered baseline, not a statement of approved business intent. The README's lab instructions describe earlier defects and a proposed search feature; the current source already implements those behaviors.

## Actors and data
An API client manages tasks over HTTP. Each task has integer `id`, `title`, `description`, `status` (`open` or `done`), `priority` (`low`, `medium` or `high`), `created_at`, and nullable `completed_at`. Timestamps created by the service are UTC ISO 8601 values.

## Functional requirements
| ID | Requirement / observable behavior |
|---|---|
| FR-01 | `GET /health` returns 200 and `{"status":"ok"}`; it does not check storage health. |
| FR-02 | `GET /tasks` returns all tasks in storage order when filters are omitted. |
| FR-03 | Optional `status` accepts `open` or `done` and selects exact status matches. Invalid values produce 422. |
| FR-04 | Optional `q` must contain at least one character; it matches a case-insensitive substring in title or description. Status and search filters combine with AND. No matches return 200 and an empty array. Whitespace is not trimmed. |
| FR-05 | `GET /tasks/{task_id}` returns a matching task with 200, or 404 with `Task not found` when no ID matches. A non-integer path ID produces 422. |
| FR-06 | `POST /tasks` accepts a JSON object with required title of 3–80 characters, optional description of at most 200 characters (default empty), and optional priority (default `medium`). Invalid input produces 422. |
| FR-07 | Creation assigns one more than the maximum existing ID, sets status `open`, UTC creation time and null completion time, saves the entire list, and returns the new task with 201. |
| FR-08 | `POST /tasks/{task_id}/complete` sets the matching task to `done`, sets a UTC completion timestamp, saves the list, and returns it with 200; a missing ID gives 404. Repeating completion overwrites the timestamp. |
| FR-09 | Tasks are stored in `data/tasks.json`; a missing file is read as an empty list. A write requires the parent directory to exist and be writable. |

## Use cases
| ID | Actor / goal | Main flow | Alternative |
|---|---|---|---|
| UC-01 | Client checks availability | Call health; receive ok. | Health does not prove the data file is usable. |
| UC-02 | Client finds tasks | Supply zero or both filters; receive matching list. | Invalid enum or empty `q`: 422; no matches: empty list. |
| UC-03 | Client retrieves a task | Supply integer ID; receive task. | Unknown ID: 404; invalid ID: 422. |
| UC-04 | Client creates a task | Supply valid title and optional fields; receive persisted open task and generated ID. | Invalid body: 422; storage failures are unhandled server errors. |
| UC-05 | Client completes a task | Supply existing integer ID; receive saved done task. | Unknown ID: 404; repeated call updates completion time. |

## Boundaries and limitations
No authentication, authorization, delete, edit, pagination, priority filter, or dedicated single-task search exists. Unknown query parameters are ignored by FastAPI; unknown body properties are ignored by the Pydantic model's default configuration. Validation counts characters without trimming; whitespace-only titles of sufficient length are accepted. The service has no explicit concurrency control, atomic writes, or recovery for malformed JSON; these are design limitations rather than promised behavior. Error response details for validation are framework-dependent. No performance, availability, security, or concurrency targets are defined in the source.
