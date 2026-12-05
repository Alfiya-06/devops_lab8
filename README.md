# Лабораторная работа П08 — Мониторинг и визуализация метрик (Prometheus, Blackbox Exporter, Grafana)

## Что сделано

В каталоге `~/devops9prom` развёрнут стек мониторинга на базе Docker Compose (`prometheus`, `blackbox`, `grafana`).

Проверена работа контейнеров и проброс портов (`9090`, `9115`, `3000`).

Проверена доступность приложения `Flask-Redis-App` на порту `8000` (HTTP `200`).

Проверен экспорт пользовательской метрики `view_count{service="Flask-Redis-App"}` на эндпоинте `/metrics` (зафиксировано значение `565`).

В Grafana импортирован дашборд **Blackbox Exporter (HTTP prober)** (`13659`).

Проверены результаты зондирования целей в таблице `HTTP Probe Overview`:
- `http://host.docker.internal:8000` — `UP`, код `200`, длительность `0.03 s`, DNS `0.015 s`;
- `https://student.psu.ru` — `UP`, код `200`, `SSL OK`, `TLS 1.3`, сертификат на `132` дня, длительность `1.08 s`, DNS `0.014 s`;
- `https://etis.psu.ru` — `DOWN`, длительность `2.50 s`, DNS `0.025 s`.

На дашборд добавлена пользовательская панель **Visits per second** (источник данных — **Prometheus**) с запросом:

```promql
rate(view_count{service="Flask-Redis-App"}[30s])
```

Удалена лишняя пустая панель `New panel`, проверено отображение графиков `HTTP Probe Duration` и `Visits per second`.

Проверены состав каталога `~/devops9prom` и состояние Git перед инициализацией репозитория и отправкой на GitHub.

## Структура проекта

`compose.yaml` — описание сервисов и портов стека мониторинга.

`prometheus/` — конфигурация Prometheus.

`grafana/` — конфигурация и материалы Grafana.

`screenshots/` — директория с графическими доказательствами выполнения этапов лабораторной работы.

## Запуск и проверка

```bash
docker compose up -d
docker compose ps
```

```bash
curl -s -o /dev/null -w "app status: %{http_code}\n" [http://127.0.0.1:8000](http://127.0.0.1:8000)
curl -s [http://127.0.0.1:8000/metrics](http://127.0.0.1:8000/metrics) | grep -E "view_count|#" | head -n 8
```

Веб-интерфейсы:
- Prometheus Targets: `http://127.0.0.1:9090/targets`
- Grafana: `http://127.0.0.1:3000`

## Скриншоты выполнения

Состояние контейнеров стека мониторинга (`docker compose ps`):

![Состояние контейнеров стека мониторинга](screenshots/01-compose-ps.png)

Проверка HTTP-статуса приложения и метрики `view_count`:

![Проверка HTTP-статуса приложения и метрики view_count](screenshots/02-curl-metrics.png)

Таблица результатов HTTP-проверок (`HTTP Probe Overview`):

![Таблица результатов HTTP-проверок](screenshots/03-http-probe-overview.png)

Графики длительности проверок и пользовательская панель `Visits per second`:

![Графики длительности проверок и панель Visits per second](screenshots/04-visits-per-second.png)

Содержимое каталога проекта и статус Git:

![Содержимое каталога проекта и статус Git](screenshots/05-dir-git.png)

## Вывод

В ходе лабораторной работы был развёрнут и проверен стек мониторинга в среде WSL с помощью Docker Compose: проверены доступность приложения и экспорт метрики `view_count`, проанализированы HTTP/HTTPS-проверки через Blackbox Exporter в Grafana и настроена пользовательская панель `Visits per second` на базе PromQL-запроса `rate(...)`.
