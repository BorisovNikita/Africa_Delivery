# Africa Delivery — проектная документация

Кейс: запуск мультикатегорийного маркетплейса в Нигерии и Кении 15.10.2026, затем ЮАР и 15 стран. Архитектурный стиль — **V1: модульный монолит + managed-сервисы**, партнёрские платежи/логистика, локальное хранение персональных данных (NDPR/POPIA/KICA), бюджет облака ≤ $5 тыс./мес.

## Содержание по заданиям

### Task1 — Карта стейкхолдеров и Architecture Canvas
- [README Task1](./Task1/README.md)
- [stakeholder-matrix.md](./Task1/stakeholder-matrix.md) — матрица стейкхолдеров
- [stakeholder-matrix.png](./Task1/stakeholder-matrix.png) — диаграмма «Влияние / интерес»
- [architecture-canvas.md](./Task1/architecture-canvas.md) — Architecture Canvas
- [contradictions.md](./Task1/contradictions.md) — реестр противоречий
- [open-questions.md](./Task1/open-questions.md) — открытые вопросы стейкхолдерам

### Task2 — Архитектурное видение и выбор архитектурного стиля
- [README Task2](./Task2/README.md)
- [options-comparison.md](./Task2/options-comparison.md) — сравнение V1/V2/V3
- [tco-model.xlsx](./Task2/tco-model.xlsx) — модель TCO на 5 лет
- [adr-001-architecture-style.md](./Task2/adr-001-architecture-style.md) — ADR №1
- [architecture-vision.md](./Task2/architecture-vision.md) — Architecture Vision
- [c4-context.puml](./Task2/c4-context.puml) / [c4-context.png](./Task2/c4-context.png) — C4 Context
- [use-cases.puml](./Task2/use-cases.puml) / [use-cases.png](./Task2/use-cases.png) — Use Case Diagram
- [nairobi-slide.pptx](./Task2/nairobi-slide.pptx) — слайд для Найроби
- [nairobi-script.md](./Task2/nairobi-script.md) — транскрипт выступления

### Task3 — Нефункциональные требования и стратегия доступности
- [README Task3](./Task3/README.md)
- [nfr-registry.md](./Task3/nfr-registry.md) — реестр 5 ключевых НФТ
- [quality-attribute-scenarios.md](./Task3/quality-attribute-scenarios.md) — Quality Attribute Scenarios
- [fmea.md](./Task3/fmea.md) — FMEA
- [adr-002-caching-strategy.md](./Task3/adr-002-caching-strategy.md) — ADR №2: кеширование
- [observability.md](./Task3/observability.md) — наблюдаемость
- [observability.png](./Task3/observability.png) — схема сбора метрик/логов/трейсов
- [slo/catalog.md](./Task3/slo/catalog.md) — SLO-контракт каталога
- [slo/payments.md](./Task3/slo/payments.md) — SLO-контракт оплаты
- [slo/notifications.md](./Task3/slo/notifications.md) — SLO-контракт уведомлений

### Task4 — Регуляторные ограничения и стратегия данных
- [README Task4](./Task4/README.md)
- [data-residency-map.md](./Task4/data-residency-map.md) — Data Residency Map
- [cloud-regions-comparison.md](./Task4/cloud-regions-comparison.md) — сравнение cloud-регионов
- [adr-003-data-residency.md](./Task4/adr-003-data-residency.md) — ADR №3: размещение данных
- [c4-container.puml](./Task4/c4-container.puml) / [c4-container.png](./Task4/c4-container.png) — C4 Container
- [deployment-diagram.puml](./Task4/deployment-diagram.puml) / [deployment-diagram.png](./Task4/deployment-diagram.png) — Deployment Diagram
- [failover-plan.md](./Task4/failover-plan.md) — план отказоустойчивости и переключения

### Task5 — MVP Roadmap и Build/Buy/Partner решения
- [README Task5](./Task5/README.md)
- [capability-map.md](./Task5/capability-map.md) — Capability Map (L1/L2, Build/Buy/Partner)
- [value-stream.puml](./Task5/value-stream.puml) / [value-stream.png](./Task5/value-stream.png) — Value Stream
- [services-per-capability.md](./Task5/services-per-capability.md) — сервисы по capability
- [roadmap.md](./Task5/roadmap.md) / [roadmap.png](./Task5/roadmap.png) — MVP Roadmap (Mermaid Gantt)
- [adr-004-payment-provider.md](./Task5/adr-004-payment-provider.md) — ADR №4: платёжный провайдер
- [transition-architecture.md](./Task5/transition-architecture.md) — Transition Architecture
- [risk-register.md](./Task5/risk-register.md) — реестр рисков

## Ключевые артефакты одним списком

- Architecture Vision — [Task2/architecture-vision.md](./Task2/architecture-vision.md)
- ADR-1 (стиль) — [Task2/adr-001-architecture-style.md](./Task2/adr-001-architecture-style.md)
- ADR-2 (кеш) — [Task3/adr-002-caching-strategy.md](./Task3/adr-002-caching-strategy.md)
- ADR-3 (данные) — [Task4/adr-003-data-residency.md](./Task4/adr-003-data-residency.md)
- ADR-4 (платежи) — [Task5/adr-004-payment-provider.md](./Task5/adr-004-payment-provider.md)
- TCO-модель — [Task2/tco-model.xlsx](./Task2/tco-model.xlsx)
- Data Residency Map — [Task4/data-residency-map.md](./Task4/data-residency-map.md)
- FMEA — [Task3/fmea.md](./Task3/fmea.md)
- Roadmap — [Task5/roadmap.md](./Task5/roadmap.md)
- Risk Register — [Task5/risk-register.md](./Task5/risk-register.md)