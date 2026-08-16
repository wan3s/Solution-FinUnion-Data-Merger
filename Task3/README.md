# Task 3 — Целевая архитектура данных и аналитическая платформа

Кейс: слияние FinUnion Group и RetailBank. Задание 3 спринта «Архитектура данных».

## Структура

| Файл | Содержимое |
| --- | --- |
| [target-data-architecture.md](target-data-architecture.md) | Архитектура To-Be (12 мес.): слои, компоненты, модель управления данными |
| [architecture-options.md](architecture-options.md) | Сравнение DWH на PostgreSQL / Data Lakehouse / Data Mesh, выбор гибрида |
| [dwh-lakehouse.md](dwh-lakehouse.md) | DWH vs Lakehouse для кейса, роль Iceberg и Trino, что где хранится, ограничения |
| [data-pipelines.md](data-pipelines.md) | 5 пайплайнов (включая простой PostgreSQL-пайплайн на 3 мес.) + 2 сценария больших данных |
| [analytical-model.md](analytical-model.md) | Схема «звезда» для анализа операций: факты, измерения, обоснование для OLAP |
| [data-products.md](data-products.md) | 5 доменных data-продуктов с привязкой к BIAN, владельцами и потребителями |
| [diagrams/](diagrams/) | Целевая архитектура и star schema (PlantUML + PNG) |
