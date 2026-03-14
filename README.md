# Prometheus + Grafana Monitoring Lab (Local)

Демонстрационный проект для двух VM:

- **master** — мониторинг и визуализация
  - Prometheus
  - Grafana
  - Alertmanager
- **node-1** — сервисы приложения
  - PostgreSQL + postgres_exporter
  - Nginx + nginx_exporter
  - cadvisor (Docker metrics)


## Проверка работы мониторинга

На скриншоте ниже показано, что все targets Prometheus находятся в состоянии **UP**, то есть метрики собираются корректно:

![](img/1.png "metrics")


**Состояние сервисов:**

| Сервис | Endpoint | Статус |
|--------|----------|--------|
| cadvisor | 192.168.122.102:8080 | up |
| nginx_exporter | 192.168.122.102:9113 | up |
| node_exporter (master) | 192.168.122.101:9100 | up |
| node_exporter (node-1) | 192.168.122.102:9100 | up |
| node_exporter (backup VM) | 192.168.122.103:9100 | up |
| postgres_exporter | 192.168.122.102:9187 | up |
| Prometheus self | localhost:9090 | up |





