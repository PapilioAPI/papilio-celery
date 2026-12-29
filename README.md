<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Celery">
  </picture>
  <h1>Papilio Celery</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/papilio-celery/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-celery?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-celery/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-celery/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Run Celery tasks, compose workflows with Canvas and configure schedules, brokers and result backends.

Register task routers on the app at startup. The memory transport works in one process. Choose a shared broker for separate workers.

## Installation

```sh
python -m pip install papilio-celery
```

## Quickstart

Run a registered task locally with apply. Replace apply with delay once a worker is connected to a shared broker.

```python
from papilio_celery.brokers.memory import InMemoryApp, InMemoryRouter

billing = InMemoryRouter(queue="billing")


@billing.task()
def total(unit: int, count: int) -> int:
    return unit * count


with InMemoryApp() as app:
    app.include_router(billing)
    assert total.apply(args=(125, 3)).get() == 375
```

## Optional features

`rabbit`, `memory`, `redis-list`, `sqs`, `pgmq`, `confluent`, `gcpubsub`, `zookeeper`, `azure-storage-queues`, `cli`, `gevent`, `redbeat`, `solar`, `results-sqlalchemy`, `results-s3`, `pydantic`

```sh
python -m pip install "papilio-celery[rabbit]"
```

## Guides

- [Choose a Celery broker](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/brokers.md)
- [Run and inspect Celery processes](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/cli.md)
- [Celery quickstart with feature modules](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/quickstart.md)
- [Schedule Celery tasks with Beat](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/scheduling.md)
- [Send tasks, run workflows, and read results](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/tasks.md)

## Related packages

[`papilio-taskiq`](https://github.com/PapilioAPI/papilio-taskiq) · [`papilio-faststream`](https://github.com/PapilioAPI/papilio-faststream) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

This project is distributed under the [MIT License](https://github.com/PapilioAPI/papilio-celery/blob/main/LICENSE).

---

[Architecture](https://github.com/PapilioAPI/papilio-celery/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/papilio-celery/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/papilio-celery/blob/main/SECURITY.md)
