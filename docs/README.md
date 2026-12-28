# Papilio Celery guide

Run Celery tasks, compose workflows with Canvas and configure schedules, brokers and result backends.

```python
from papilio_celery.brokers.memory import InMemoryApp

with InMemoryApp() as app:
    assert app.conf.broker_url == "memory://"
```

## Guides

- [Choose a Celery broker](celery/brokers.md)
- [Run and inspect Celery processes](celery/cli.md)
- [Celery quickstart with feature modules](celery/quickstart.md)
- [Schedule Celery tasks with Beat](celery/scheduling.md)
- [Send tasks, run workflows, and read results](celery/tasks.md)
- [Broker compatibility](compatibility.md)

## Optional dependencies

- `rabbit` — Uses the base installation.
- `memory` — Uses the base installation.
- `redis-list` — `celery[redis]>=5.7,<5.8`
- `sqs` — `celery[sqs]>=5.7,<5.8`
- `pgmq` — `kombu[pgmq]>=5.7,<5.8`
- `confluent` — `kombu[confluentkafka]>=5.7,<5.8`
- `gcpubsub` — `celery[gcpubsub]>=5.7,<5.8`
- `zookeeper` — `kombu[zookeeper]>=5.7,<5.8`
- `azure-storage-queues` — `kombu[azurestoragequeues]>=5.7,<5.8`
- `cli` — `papilio-cli==0.1.0.dev0`
- `gevent` — `celery[gevent]>=5.7,<5.8`
- `redbeat` — `celery-redbeat>=2.4.2,<2.5`
- `solar` — `celery[solar]>=5.7,<5.8`
- `results-sqlalchemy` — `celery[sqlalchemy]>=5.7,<5.8`
- `results-s3` — `celery[s3]>=5.7,<5.8`
- `pydantic` — `celery[pydantic]>=5.7,<5.8`

## Commands

- `papilio-celery` → `papilio_celery.cli._main:main`
