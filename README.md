<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Celery">
  </picture>
  <h1>Papilio Celery</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Run Celery tasks, compose workflows with Canvas and configure schedules, brokers and result backends.

Register task routers on the app at startup. The memory transport works in one process. Choose a shared broker for separate workers.

## Install from source

Development build • Python >=3.11. Run in a virtual environment from the repository root.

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

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-celery/issues)
