# web-price-tracker

ETL-пайплайн для периодического мониторинга цен на товары с маркетплейсов. Собирает данные через Scrapy-пауков, сохраняет историю в PostgreSQL и отправляет уведомления при значительном падении цены.

## Описание

Проект реализует полный цикл обработки данных: сбор (Scrapy), хранение (PostgreSQL) и мониторинг (Python-скрипт по расписанию). Пауки поддерживают ротацию User-Agent и настраиваемые задержки между запросами для обхода базовой антибот-защиты.

По сравнению с исходной реализацией на Scrapy Cloud, хранилище данных переведено на локальный PostgreSQL — это исключает зависимость от внешнего сервиса и даёт полный контроль над схемой данных.

## Стек технологий

- **Python 3.10+**
- **Scrapy** — сбор данных
- **PostgreSQL** — хранение истории цен
- **psycopg2** — коннектор к БД
- **APScheduler** — запуск по расписанию

## Поддерживаемые площадки

```bash
$ scrapy list
amazon.com
bestbuy.com
ebay.com
```

Добавить новую площадку:

```bash
$ scrapy genspider wildberries.ru wildberries.ru
$ scrapy edit wildberries.ru
```

## Быстрый старт

### Требования

- Python 3.10+
- PostgreSQL 13+

### Установка

```bash
git clone https://github.com/jlobsterino/web-price-track.git
cd web-price-tracker
pip install -r requirements.txt
```

### Настройка базы данных

```sql
CREATE TABLE price_history (
    id SERIAL PRIMARY KEY,
    product_key TEXT NOT NULL,
    retailer TEXT NOT NULL,
    price NUMERIC(10, 2),
    url TEXT,
    scraped_at TIMESTAMP DEFAULT NOW()
);
```

В `settings.py` укажи параметры подключения:

```python
DB_HOST = "localhost"
DB_PORT = 5432
DB_NAME = "price_tracker"
DB_USER = "postgres"
DB_PASSWORD = "your_password"
```

### Добавление товаров для отслеживания

В файле `resources/urls.json` добавь нужные URL:

```json
{
    "iphone_15": [
        "https://www.amazon.com/.../B0CHX1W1XY/",
        "https://www.bestbuy.com/.../6525409.p"
    ],
    "your_product": [
        "http://url.retailer.x",
        "http://url.retailer.y"
    ]
}
```

### Запуск

Запуск конкретного паука:

```bash
scrapy crawl amazon.com
```

Запуск мониторинга (сравнивает цены за последние 7 дней):

```bash
python bin/monitor.py --days 7 --threshold 50
```

## Параметры монитора

| Параметр | Описание |
|---|---|
| `--days` | За сколько дней сравнивать цены |
| `--threshold` | Минимальная разница в рублях для уведомления |

## Структура проекта

```
web-price-tracker/
├── price_monitor/
│   ├── spiders/
│   │   ├── amazon.py
│   │   ├── bestbuy.py
│   │   └── ebay.py
│   ├── pipelines.py       # Сохранение в PostgreSQL
│   └── settings.py
├── bin/
│   └── monitor.py         # Скрипт сравнения цен
├── resources/
│   └── urls.json          # Список отслеживаемых товаров
└── requirements.txt
```

## Лицензия

MIT
