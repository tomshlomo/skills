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

## Log errors only where they are handled

Log each exception once, at the layer that decides how to respond to the failure.
Let the exception propagate when a caller is responsible for handling it.
Avoid logging just before re-raising, since the caller may log the same failure
again.

**Don't do this.**

```python
try:
    run_job(job_id)
except JobError:
    logger.exception("job_failed", job_id=job_id)
    raise
```

## Use `logger.exception` inside an `except` block

When logging a caught exception, use `logger.exception` to capture the active
exception and its traceback. Pass operation-specific context as structured
fields. Use `logger.error` for error events that have no exception to capture.

```python
try:
    run_job(job_id)
except JobError:
    logger.exception("job_failed", job_id=job_id)
    mark_job_failed(job_id)
```
