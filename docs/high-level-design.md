# High-level design

## Purpose and context
A compact FastAPI task tracker exposes health, list, retrieve, create and complete operations. A local JSON file is its persistence boundary. The design below reflects the current implementation rather than proposing a production architecture.

```mermaid
flowchart LR
  C[HTTP API client] --> A[FastAPI routes: app/main.py]
  A --> M[Pydantic models: app/schemas.py]
  A --> S[Task operations: app/service.py]
  S --> T[JSON store: app/store.py]
  T --> F[(data/tasks.json)]
```

## Components and responsibilities
| Component | Responsibility |
|---|---|
| `main.py` | Defines routes, query/path handling, response models, 201 and 404 responses. FastAPI handles request validation and serialization. |
| `schemas.py` | Defines task status and priority enums, output model, and creation input constraints and defaults. |
| `service.py` | Filters records, locates IDs, creates records, and marks records done. It generates UTC timestamps. |
| `store.py` | Loads and saves the entire JSON array and calculates `max(id)+1`. Missing file reads as an empty list. |
| `data/tasks.json` | Local persistent task records. |

## Interfaces
| Method and route | Input | Successful output | Expected client errors |
|---|---|---|---|
| GET `/health` | none | 200 status object | — |
| GET `/tasks` | optional `status`, `q` | 200 array of Task | 422 invalid status or empty q |
| GET `/tasks/{task_id}` | integer ID | 200 Task | 404 missing, 422 invalid ID |
| POST `/tasks` | TaskCreate JSON | 201 Task | 422 invalid body |
| POST `/tasks/{task_id}/complete` | integer ID | 200 Task | 404 missing, 422 invalid ID |

## Data flows
1. Listing: route validates filters; service loads all records, checks status and case-folded substring conditions, and returns matches; FastAPI validates/serializes the response.
2. Creation: route validates and defaults input; service loads the array, allocates the next ID and timestamps the record; store rewrites the file; route returns the record.
3. Completion: service loads the array, changes the matching record, rewrites the file, and returns it; route returns 404 when absent. Repeating the operation updates the timestamp.

## Deployment and operational considerations
Python 3.11+ and the packages in `requirements.txt` are expected. The README starts the application with `uvicorn app.main:app --reload`; `/docs` exposes interactive API documentation. Data is local to the running instance; the data directory must exist and be writable for modifications. Reads and writes are synchronous and operate on the whole file. Concurrent read-modify-write requests can lose updates or allocate duplicate IDs; truncating writes can expose partial data or lose data on failure. Invalid JSON, invalid stored records, and filesystem failures have no application-level recovery or mapped error response. Health does not exercise the file. There is no built-in authentication or authorization. Production deployment, backup, scaling and nonfunctional targets are not specified.
