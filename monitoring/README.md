# Monitoring stack

Проект содержит конфигурацию системы мониторинга виртуальной машины
с использованием Docker Compose, Prometheus, Grafana, Node Exporter
и cAdvisor.

## Состав файлов

- compose.yml — описание контейнеров и Docker volumes.
- prometheus.yml — конфигурация сбора метрик Prometheus.
- datasources.yml — настройка источника данных Grafana.
- dashboard.json — экспортированный Grafana Dashboard.

## Запуск

Установить Docker Engine и Docker Compose.

Перейти в каталог monitoring:

```bash
cd monitoring
```

Запустить сервисы:
```bash
docker compose up -d
```

Проверить состояние:
```bash
docker compose ps
```

Остановка:
```bash
docker compose down
```

## Доступ к сервисам

- Prometheus: http://127.0.0.1:9090
- Grafana: http://127.0.0.1:3000

## Внимание

Именованные Docker volumes сохраняют данные Prometheus и Grafana
между перезапусками стека. Не используйте docker compose down -v,
если необходимо сохранить исторические метрики и настройки.