# Papilio Celery architecture

Run Celery tasks, compose workflows with Canvas and configure schedules, brokers and result backends.

## Usage boundary

Register task routers on the app at startup. The memory transport works in one process. Choose a shared broker for separate workers.

## Package boundary

The repository builds `papilio_celery` from the directory of the same name at the repository root. Start at [the public API](papilio_celery/__init__.py).

The package groups its public code under `brokers`, `canvas`, `cli`, `schedules`.

## Family dependencies

```mermaid
graph LR

    papilio-celery -. optional .-> papilio-cli
```

## Import migration

This project owns the `celery` functionality extracted from `papilio-tasks`. Import it through `papilio_celery`. [See usage](docs/README.md).
