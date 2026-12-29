<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Celery">
  </picture>
  <h1>Papilio Celery</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Run Celery tasks, compose workflows with Canvas and configure schedules, brokers and result backends.

Register task routers on the app at startup. The memory transport works in one process. Choose a shared broker for separate workers.

## Install from a checkout

Python >=3.11 · Run from the repository root in a virtual environment.

```sh
python -m pip install .
```

## Example

```python
from papilio_celery.brokers.memory import InMemoryApp

with InMemoryApp() as app:
    assert app.conf.broker_url == "memory://"
```

## Optional features

`rabbit`, `memory`, `redis-list`, `sqs`, `pgmq`, `confluent`, `gcpubsub`, `zookeeper`, `azure-storage-queues`, `cli`, `gevent`, `redbeat`, `solar`, `results-sqlalchemy`, `results-s3`, `pydantic`

Example installation

```sh
python -m pip install ".[rabbit]"
```

## Related packages

[`papilio-taskiq`](https://github.com/PapilioAPI/papilio-taskiq) · [`papilio-faststream`](https://github.com/PapilioAPI/papilio-faststream) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-celery/issues)
