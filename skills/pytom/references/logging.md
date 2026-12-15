# Logging

## Treat logs as structured data

Prefer `structlog` when the project leaves the choice open. Give each event a stable `snake_case` name and pass variable details as keyword fields. Use consistent field names so you can filter and aggregate events across the application.

```python
logger.info("job_finished", job_id=job_id, rows=rows)
```

## Configure logging at the application entry point

Library code emits events through a module-level logger created with `structlog.get_logger()`. The application owns handler configuration and rendering.

## Bind shared log fields once per operation

Use `bound_contextvars` to attach fields such as a request ID to every event in an operation. The context manager restores the previous bindings on exit. Include `structlog.contextvars.merge_contextvars` in the application's logging processors so events pick up the bound fields.

```python
from structlog.contextvars import bound_contextvars

with bound_contextvars(request_id=request_id):
    logger.info("request_started")
    process_request()
```

## Log exceptions where they are handled

Let the handling layer log each exception once. Inside an `except` block, prefer `logger.exception("job_failed", job_id=job_id)` to capture the active exception and its traceback. Pass operation-specific context as structured fields.
