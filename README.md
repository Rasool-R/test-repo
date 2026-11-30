# Demo Catalog API

Minimal FastAPI service used as a disposable reference repository for automated SDLC workflows.

## Endpoints

- `GET /health` — Service health probe returning `{"status": "ok"}`.
- `GET /items` — Lists all catalog items along with the total count.

### Query Parameters for `GET /items`

- `limit`: Specifies the maximum number of items to return. Useful for pagination.
  
  Example: `/items?limit=10` returns a maximum of 10 items.

- `offset`: Specifies the number of items to skip before starting to collect the result set. Useful for pagination.
  
  Example: `/items?offset=20` skips the first 20 items and returns the subsequent items.
- `GET /items/{item_id}` — Retrieves a single catalog item by ID.

## Running Tests

```bash
pytest
```