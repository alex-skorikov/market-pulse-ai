# 📈 Market Pulse AI

[![Java](https://shields.io)](https://openjdk.org)
[![Spring Boot](https://shields.io)](https://spring.io)
[![Spring AI](https://shields.io)](https://spring.io)
[![Python](https://shields.io)](https://tiangolo.com)
[![Kafka](https://shields.io)](https://apache.org)
[![PostgreSQL](https://shields.io)](https://postgresql.org)

**Market Pulse AI** — Event-Driven платформа реального времени для мониторинга биржевых аномалий и автономного AI-анализа причин движения рынка.

Проект демонстрирует паттерны построения **Enterprise AI Backend**: интеграцию LLM в высоконагруженную JVM-архитектуру, гибридный RAG-поиск, оркестрацию ИИ-агентов (ReAct / MCP), семантическое кэширование, защиту от утечек данных (PII Masking) и AI Observability.

---

## 🏗 Архитектура системы (High-Level)

Платформа построена на полиглотной микросервисной архитектуре: ядро обработки потоков и оркестрация агентов реализованы на **Java 21 (Spring Boot / Spring AI)**, а вычислительно тяжелый реранкинг документов вынесен в отдельный сервис на **Python (FastAPI)**.

```mermaid
flowchart TB
    subgraph External ["Внешние источники и клиенты"]
        WS["Crypto/Stock WebSocket API"]
        RSS["Финансовые новости (RSS/API)"]
        LLM_Cloud["Cloud LLM API (OpenRouter / GigaChat)"]
        LLM_Local["Ollama (Local Fallback)"]
        TG["Telegram Bot / SSE Client"]
    end

    subgraph Ingestion ["Слой приёма и первичной обработки"]
        ING["ingestion-service<br/>(Java 21 / Virtual Threads)"]
        CORE["market-core-service<br/>(Java 21 / Anomaly Detector)"]
    end

    subgraph Broker ["Событийная шина (Apache Kafka - Protobuf)"]
        T_TICKS(["topic: raw-ticks"])
        T_NEWS(["topic: raw-news"])
        T_ANOM(["topic: market-anomalies"])
    end

    subgraph Storage ["Слой данных и кэширования"]
        PG[("PostgreSQL 16<br/>TimescaleDB + pgvector")]
        ES[("Elasticsearch<br/>BM25 Full-Text")]
        REDIS[("Redis<br/>Semantic Cache, Rate Limit, Dedup")]
    end

    subgraph AI_Layer ["AI & Orchestration Layer"]
        ORCH["ai-orchestrator-service<br/>(Spring AI, Agents, Guardrails, MCP)"]
        RERANK["reranker-service<br/>(Python / FastAPI / Cross-Encoder)"]
        GW["notification-gateway<br/>(Spring WebFlux / SSE)"]
    end

    subgraph Obs ["Observability"]
        PROM["Prometheus + Grafana<br/>(TTFT, Token Usage, Kafka Lag)"]
    end

    %% Потоки данных
    WS --> ING
    RSS --> ING
    ING --> T_TICKS
    ING --> T_NEWS

    T_TICKS --> CORE
    CORE -->|Свечи (Time-Series)| PG
    CORE -->|Всплеск цены/объема| T_ANOM

    T_NEWS --> ORCH
    T_ANOM --> ORCH

    %% Работа AI Orchestrator
    ORCH <-->|Дедупликация / Semantic Cache / Token Budget| REDIS
    ORCH <-->|Hybrid Search (Vector + BM25)| PG
    ORCH <-->|Hybrid Search (BM25)| ES
    ORCH <-->|Re-ranking Top-20 -> Top-5| RERANK
    ORCH <-->|Structured Output / ReAct Tools| LLM_Cloud
    ORCH -.->|Fallback| LLM_Local

    ORCH --> GW
    GW <-->|Алерты и стриминг ответов| TG

    %% Метрики
    CORE -.-> PROM
    ORCH -.-> PROM
    RERANK -.-> PROM
```

---

## 🧩 Компоненты платформы

| Сервис / Модуль | Стек | Зона ответственности |
| :--- | :--- | :--- |
| **`ingestion-service`** | Java 21, Virtual Threads, WebFlux | Подключение к биржевым WebSocket и новостным лентам, нормализация данных, публикация событий в Kafka в формате Protobuf. |
| **`market-core-service`** | Java 21, Spring Boot, TimescaleDB | Агрегация тиков в свечи, хранение временных рядов, детекция ценовых и объемных аномалий на скользящем окне. |
| **`ai-orchestrator-service`** | Java 21, Spring AI, Resilience4j | Скоринг новостей (Structured Outputs), автономный AI-агент (ReAct + MCP-инструменты), гибридный RAG, PII-маскирование и контроль бюджета токенов. |
| **`reranker-service`** | Python 3.12, FastAPI, Sentence-Transformers | Локальный Cross-Encoder (`bge-reranker`) для переранжирования найденных фрагментов документов и снижения галлюцинаций RAG. |
| **`notification-gateway`** | Java 21, Spring WebFlux, Telegram API | Доставка алертов об аномалиях и интерактивный чат с AI-аналитиком со стримингом токенов через Server-Sent Events (SSE). |

---

## 🛠 Ключевые инженерные решения (Enterprise AI Patterns)

1. **Единое хранилище Time-Series + Vectors:** Использование PostgreSQL 16 с одновременно установленными расширениями `timescaledb` и `pgvector` (HNSW-индексы) упрощает инфраструктуру и позволяет делать гибридные запросы (фильтрация векторов по временным окнам).
2. **Гибридный поиск с реранкингом (Hybrid RAG):** Объединение векторного поиска (`pgvector`) и полнотекстового поиска BM25 (`Elasticsearch`) через алгоритм Reciprocal Rank Fusion (RRF) с последующей дооценкой через Python Cross-Encoder.
3. **FinOps и контроль расходов на LLM:**
   * Дедупликация входящих новостей по хэшу в Redis до вызова модели.
   * **Semantic Caching** в Redis: типовые вопросы пользователей отдаются за ~10 мс без обращения к LLM.
   * **Token Budget Limiter:** жесткие квоты на расход токенов в сутки + автоматический fallback на локальную модель (Ollama).
4. **AI Security & Governance:**
   * Маскирование чувствительных данных (PII Redaction) перед отправкой контекста во внешние облачные LLM.
   * Защита от Prompt Injection и ограничение максимального числа итераций агента (`max-steps`).
5. **AI Observability:** Дашборды в Grafana отслеживают не только стандартные метрики JVM/Kafka, но и **TTFT** (Time To First Token), скорость генерации (`tokens/sec`), процент попаданий в семантический кэш и стоимость запросов.

---

## 🚀 Быстрый старт (Local Development)

### Предварительные требования
* Docker & Docker Compose
* JDK 21+
* Python 3.12+ (для локального запуска `reranker-service` вне Docker)

### Запуск инфраструктуры
1. Скопируйте файл с переменными окружения и укажите API-ключ LLM-провайдера:
   ```bash
   cp .env.example .env
   ```
2. Поднимите базовую инфраструктуру (Kafka, PostgreSQL, Elasticsearch, Redis, Prometheus, Grafana):
   ```bash
   docker-compose -f deploy/docker-compose.yml up -d
   ```
3. Проверьте доступность сервисов:
   * **Grafana:** `http://localhost:3000` (admin / admin)
   * **Prometheus:** `http://localhost:9090`
   * **Kafka UI:** `http://localhost:8080`

---

## 🗺 Roadmap разработки

- [x] **Этап 0:** Инициализация репозитория, проектирование архитектуры и ADR.
- [ ] **Этап 1:** Инфраструктура (`docker-compose`), ingestion котировок в Kafka, TimescaleDB и детектор аномалий.
- [ ] **Этап 2:** Базовый AI-оркестратор (Spring AI), Structured Outputs для новостей, PII-маскирование и Token Budget.
- [ ] **Этап 3:** Гибридный RAG (`pgvector` + Elasticsearch), Python `reranker-service` и автотесты качества (Ragas / Golden Dataset).
- [ ] **Этап 4:** Автономный AI-агент расследования аномалий (ReAct + протокол MCP).
- [ ] **Этап 5:** Семантический кэш в Redis, WebFlux SSE-стриминг и Telegram-бот.
- [ ] **Этап 6:** Kubernetes (Helm-чарты), DevSecOps CI/CD (Trivy, Gitleaks) и дашборды AI Observability в Grafana.

---

## 📂 Структура репозитория

```text
market-pulse-ai/
├── .github/workflows/          # CI/CD: сборка, Testcontainers, Trivy, Gitleaks
├── deploy/
│   ├── docker-compose.yml      # Локальная инфраструктура
│   ├── k8s/                    # Helm-чарты и манифесты Kubernetes
│   └── monitoring/             # Конфиги Prometheus и JSON-дашборды Grafana
├── docs/
│   ├── adr/                    # Architecture Decision Records
│   └── screenshots/            # Скриншоты работы системы и дашбордов
├── common/
│   └── market-events/          # Protobuf-схемы событий Kafka
└── services/
    ├── ingestion-service/      # Java 21: сбор котировок и новостей
    ├── market-core-service/    # Java 21: расчет индикаторов и поиск аномалий
    ├── ai-orchestrator-service/# Java 21: Spring AI, RAG, агенты, Guardrails
    ├── reranker-service/       # Python: FastAPI + Cross-Encoder
    └── notification-gateway/   # Java 21: WebFlux SSE + Telegram Bot
```
