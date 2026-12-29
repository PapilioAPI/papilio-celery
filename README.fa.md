<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Celery">
  </picture>
  <h1>Papilio Celery</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CHANGELOG.md"><img alt="Repository version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-2458B8"></a>
    <a href="https://pypi.org/project/papilio-celery/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-celery?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-celery/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-celery/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-celery/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

اجرای تسک، ترکیب عملیات با Canvas و مدیریت زمان‌بندی، بروکر و نتیجه در Celery.

در شروع برنامه، روترها را ثبت کنید. برای پردازشگرهای جدا به‌جای حافظهٔ یک فرایند از یک صف مشترک استفاده کنید.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-celery
```

</div>

## نمونهٔ استفاده

با apply تسک ثبت‌شده را در همین فرایند اجرا کنید. پس از اتصال Worker به کارگزار مشترک از delay استفاده کنید.

<div dir="ltr">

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

</div>

## امکانات اختیاری

`rabbit`, `memory`, `redis-list`, `sqs`, `pgmq`, `confluent`, `gcpubsub`, `zookeeper`, `azure-storage-queues`, `cli`, `gevent`, `redbeat`, `solar`, `results-sqlalchemy`, `results-s3`, `pydantic`

<div dir="ltr">

```sh
python -m pip install "papilio-celery[rabbit]"
```

</div>

## راهنماهای کاربردی

- [Choose a Celery broker](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/brokers.md)
- [Run and inspect Celery processes](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/cli.md)
- [Celery quickstart with feature modules](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/quickstart.md)
- [Schedule Celery tasks with Beat](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/scheduling.md)
- [Send tasks, run workflows, and read results](https://github.com/PapilioAPI/papilio-celery/blob/main/docs/celery/tasks.md)

## بسته‌های مرتبط

[`papilio-taskiq`](https://github.com/PapilioAPI/papilio-taskiq) · [`papilio-faststream`](https://github.com/PapilioAPI/papilio-faststream) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-celery/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-celery/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-celery/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-celery/blob/main/SECURITY.md)

</div>
