# Test cases

## Execution and fixture
These are proposed API tests derived from current code, not results of an executed test run. Use an isolated temporary JSON file by overriding `app.store.DATA_FILE` before requests, and ensure its parent directory exists. Reset the fixture before each independent case; do not modify the working `data/tasks.json`. Use an HTTP test client or running isolated instance. Compare JSON fields semantically and timestamps as UTC datetimes. Framework validation error detail text may vary; assert status and relevant field instead.

Fixture F: ID 1: title `Launch Plan`, description `First release`, status `open`, priority `high`; ID 2: title `Fix login`, description `Launch redirect`, status `done`, priority `low`; ID 3: title `Workshop`, description `Partner session`, status `open`, priority `medium`. Give each valid UTC `created_at`; set `completed_at` null for open and a valid UTC time for done. IDs remain in this order. Unless stated otherwise, use F and verify response schema and no unintended changes.

## Health, list and filter combinations
| ID | Request / setup | Expected result |
|---|---|---|
| T01 | GET `/health` | 200, `{"status":"ok"}`. |
| T02 | GET `/tasks` | 200, IDs [1,2,3] in order. |
| T03 | `?status=open` / `?status=done` | 200, respectively [1,3] / [2]. |
| T04 | `?q=launch` / `?q=LAUNCH` | 200, [1,2] in both; title and description matches, case-insensitive. |
| T05 | `?q=art` | 200, [3]; substring within description. |
| T06 | `?status=open&q=launch` / `?status=done&q=launch` | 200, [1] / [2]. |
| T07 | `?status=open&q=redirect` / `?status=done&q=workshop` | 200, [] / []; filters use AND. |
| T08 | `?q=missing` / `?q=%20` | 200, [] / [1,2,3] (space occurs in each fixture). Whitespace is literal. |
| T09 | `?q=` / `?status=OPEN` / `?status=invalid` / `?status=` | Each 422. |
| T10 | `?unknown=value` | 200, [1,2,3]; unknown query parameter ignored. |
| T11 | Empty array, list with and without valid filters | 200, [] in each case. |

## Retrieval and creation
| ID | Request / setup | Expected result |
|---|---|---|
| T12 | GET `/tasks/1`, `/tasks/999`, `/tasks/abc`, `/tasks/0`, `/tasks/-1` | 200 ID 1; 404; 422; 404; 404 respectively. |
| T13 | POST title `New` only | 201, ID 4, description empty, priority medium, status open, UTC created_at, completed_at null; subsequent GET returns same task. |
| T14 | POST valid title lengths 3 and 80, description lengths 0 and 200; run with each priority low, medium, high | Each 201; supplied values preserved, unique sequential IDs when executed sequentially. Exercise boundary/priority combinations independently. |
| T15 | POST titles of length 2 and 81, or missing title | Each 422, no new task. |
| T16 | POST description length 201; priority `urgent`, `HIGH`, or null | Each 422, no new task. |
| T17 | POST title null, description null, non-object body, or malformed JSON | Each 422, no new task. |
| T18 | POST title of three spaces and an extra unknown field | 201; spaces preserved and extra field ignored. |
| T19 | Start with empty array; create valid task | 201, ID 1. Start with IDs 1 and 3; create: ID 4. |

## Completion, persistence and error conditions
| ID | Request / setup | Expected result |
|---|---|---|
| T20 | POST `/tasks/1/complete`, then GET `/tasks/1` and reload store | 200; status done and non-null UTC completed_at persist; other fields and records unchanged. |
| T21 | Complete already done ID 2 twice, allowing clock to advance | Each 200; timestamp is replaced by the latest completion time and persists. |
| T22 | Complete IDs 999, 0, -1, and `abc` | 404, 404, 404, 422 respectively; storage unchanged. |
| T23 | Missing data file with existing writable parent: list, then create | List 200 empty; create 201 ID 1 and creates file. |
| T24 | Malformed JSON, unreadable file, or unwritable/missing parent on write | Operation fails as an unhandled server error (normally HTTP 500); health may still return 200. Test client may need server exceptions disabled. Do not assert data integrity after a failed write. |
| T25 | Valid create, restart application using same file, then retrieve; repeat for completion | Created record and completed state survive restart. |

## Traceability
FR-01: T01, T24; FR-02–04: T02–T11; FR-05: T12; FR-06–07: T13–T19, T23, T25; FR-08: T20–T22, T25; FR-09: T23–T24. Concurrent writes, crash recovery and load behavior are risks requiring separate tests and agreed acceptance criteria; the current design does not guarantee safe concurrent updates.
