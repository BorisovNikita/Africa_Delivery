# Наблюдаемость - Africa Delivery

Легенда источников: A1 - кик-офф; A2 - маркетинговый бриф; A3 - юридическое письмо; A4 - список функций PM; A5 - письмо CTO; A6 - письмо CFO; A7 - записка инвестора; A8 - схема системы.

## Принцип

Наблюдаемость - не список инструментов, а связь **SLI → метрики → алерты → инцидент**. Четыре золотых сигнала: latency, traffic, errors, saturation. Плюс логи, трассировка, аудит.

## Пять ключевых НФТ (для связи с метриками)

- **NFR-01** - доступность каталога **99,95%**.
- **NFR-02** - доступность оплаты **99,9%**.
- **NFR-03** - P99 каталога на 3G **≤ 800 мс**.
- **NFR-04** - RTO/RPO: **RTO ≤ 15 мин** (платежи), **≤ 30 мин** (каталог); **RPO ≤ 5 мин** (заказы), **0** (платежи).
- **NFR-05** - локальное хранение ПДн и **100%** согласий.

## Четыре золотых сигнала

| Сигнал | Что измеряем | Метрики | Связь с НФТ / SLO |
|---|---|---|---|
| Latency | Задержка запросов | `http_request_duration_seconds` P50/P95/P99; `db_query_duration`; `payment_initiate_duration` | NFR-03, SLO каталога/платежей |
| Traffic | Нагрузка | `http_requests_total` RPS; `orders_per_minute`; `notifications_per_minute` | NFR-01, NFR-02 (ёмкость/насыщение) |
| Errors | Ошибки | `http_requests_total{status=5xx}`; `payment_failures_total`; `notification_failures_total` | NFR-01, NFR-02, SLO |
| Saturation | Насыщение | CPU/memory; `db_connections_used`; `redis_memory_used`; `queue_depth` | NFR-01, NFR-02, NFR-04 |

## Метрики по сервисам

- **Каталог:** RPS, P99, 5xx, cache hit-rate, CDN hit-rate, DB connections → NFR-01, NFR-03.
- **Платежи:** initiate RPS, success rate, P99, partner errors, reconciliation lag → NFR-02, NFR-04.
- **Уведомления:** queue depth, delivery rate, provider errors, P99, DLQ size → NFR-02 (доступность), NFR-04 (RTO/RPO).
- **Инфраструктура:** CPU/memory, Redis, PostgreSQL, CDN egress → NFR-01, NFR-02, NFR-04.
- **Комплаенс:** consent registry coverage, data residency check, audit log integrity → NFR-05.

## Логи

- Структурированные JSON-логи; корреляционный ID (`trace_id`, `order_id`, `payment_id`).
- Уровни: ERROR/WARN/INFO; PII не логируются (маскирование).
- Хранение: 30 дней операционные, 1 год аудит (NFR-05).

## Распределённая трассировка

- OpenTelemetry SDK; propagate `traceparent`.
- Покрытие ≥ 90% ключевых путей: каталог → заказ → платёж → уведомление.
- Сэмплирование: 100% ошибок, 10% успешных на MVP.
- Трассировка используется для проверки NFR-03, NFR-04 и SLO.

## Инструменты

- **Метрики:** Prometheus + Grafana (или managed-аналог).
- **Логи:** Loki / managed logging.
- **Трассировка:** Jaeger / Tempo / managed tracing.
- **Алерты:** Alertmanager / managed alerts; дежурства 24/7.

## Схема сбора

```mermaid
flowchart LR
  App[Monolith V1] -->|metrics| Prom[Prometheus]
  App -->|logs| Loki[Loki]
  App -->|traces| Jaeger[Jaeger/Tempo]
  Prom --> Graf[Grafana]
  Loki --> Graf
  Jaeger --> Graf
  Graf --> Alert[Alertmanager]
  Alert --> OnCall[Дежурный 24/7]
  Prom --> SLO[SLO-дашборды]