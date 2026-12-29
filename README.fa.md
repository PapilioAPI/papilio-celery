<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Celery">
  </picture>
  <h1>Papilio Celery</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

اجرای تسک، ترکیب عملیات با Canvas و مدیریت زمان‌بندی، بروکر و نتیجه در Celery.

در شروع برنامه، روترها را ثبت کنید. برای پردازشگرهای جدا به‌جای حافظهٔ یک فرایند از یک صف مشترک استفاده کنید.

## نصب از کد محلی

پایتون >=3.11 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install .
```

## نمونه

```python
from papilio_celery.brokers.memory import InMemoryApp

with InMemoryApp() as app:
    assert app.conf.broker_url == "memory://"
```

## امکانات اختیاری

`rabbit`, `memory`, `redis-list`, `sqs`, `pgmq`, `confluent`, `gcpubsub`, `zookeeper`, `azure-storage-queues`, `cli`, `gevent`, `redbeat`, `solar`, `results-sqlalchemy`, `results-s3`, `pydantic`

نمونهٔ نصب

```sh
python -m pip install ".[rabbit]"
```

## بسته‌های مرتبط

[`papilio-taskiq`](https://github.com/PapilioAPI/papilio-taskiq) · [`papilio-faststream`](https://github.com/PapilioAPI/papilio-faststream) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-celery/issues)
