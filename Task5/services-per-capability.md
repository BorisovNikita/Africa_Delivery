# Сервисы по capability — Africa Delivery MVP

Легенда источников: A1 — кик-офф; A2 — маркетинговый бриф; A3 — юридическое письмо; A4 — список функций PM; A5 — письмо CTO; A6 — письмо CFO; A7 — записка инвестора; A8 — схема системы; ADR-001–003.

| Capability (L2) | Продукт / сервис | Владелец в MVP | Внешняя зависимость |
|---|---|---|---|
| L2-01.1 Каталог и медиа | Модуль `catalog` в монолите + S3/CDN | Команда разработки (монолит) | AWS `af-south-1` S3/CloudFront |
| L2-01.2 Базовый поиск | PostgreSQL FTS/индексы в монолите | Команда разработки | Managed PostgreSQL |
| L2-01.3 Карточка товара | Модуль `catalog` (read-through Redis/CDN) | Команда разработки | Redis, CDN |
| L2-02.1 Корзина/заказ | Модуль `ordering` в монолите | Команда разработки | PostgreSQL, очередь |
| L2-02.2 Зоны/доставка | Адаптер логистики в монолите | Команда разработки | Sendbox (NG), Sendy (KE) |
| L2-03.1 Приём платежей | Модуль `payments-adapter` | Команда разработки | M-Pesa, Flutterwave, Paystack |
| L2-03.2 Сверка | Модуль `payments-adapter` + отчёт | Команда разработки / CFO | API партнёров |
| L2-03.3 Выплаты в тот же день | Адаптер выплат + ручной контроль | Команда разработки / CFO | Платёжный партнёр / банк |
| L2-04.1 Интеграция Sendbox/Sendy | Адаптер логистики | Команда разработки | Sendbox, Sendy |
| L2-04.2 Базовый трекинг | Модуль `ordering` + polling/вебхуки | Команда разработки | API логистики |
| L2-05.1 Онбординг WhatsApp | Адаптер `seller-onboarding` | Команда разработки | WhatsApp Business API |
| L2-05.2 Товары продавца | Минимальный модуль `seller-onboarding`/admin | Команда разработки | PostgreSQL, S3 |
| L2-05.3 Модерация/KYC | Модуль `admin` | Команда разработки / DPO | Локальный контур ПДн |
| L2-06.1 SMS/WhatsApp | Модуль `notifications` + очередь | Команда разработки | SMS/USSD-шлюз, WhatsApp API |
| L2-06.2 Кабинет покупателя | PWA/Android + модуль `ordering` | Команда разработки | App Store / Google Play (диплинки) |
| L2-06.3 USSD/SMS-заказ | Адаптер USSD/SMS | Команда разработки | USSD/SMS-шлюз |
| L2-07.1 Consent registry | Локальный сервис в enclave | DPO / локальный партнёр | Локальный провайдер NG/KE |
| L2-07.2 Локальные ПДн/токены | NG/KE PII Vault + Residency Adapter | DPO / локальный партнёр | Локальный private cloud/HSM |
| L2-07.3 Возвраты/споры | Модуль `admin` (ручной разбор) | Команда разработки / поддержка | Платёжный партнёр |
| L2-08.1 Аналитика CEO | Простой дашборд (1 мин refresh) | Команда разработки | PostgreSQL/read replica |
| L2-08.2 Наблюдаемость | Prometheus/Grafana/Loki/Jaeger (managed/open source) | DevOps/SRE | AWS `af-south-1` / managed |
| L2-08.3 Audit log | Immutable bucket/WORM | DevOps/SRE / DPO | AWS S3/Object Lock |