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

## Запуск

### На node-1 (app VM)

```bash
cd node-1
docker-compose up -d

## Проверка работы мониторинга

На скриншоте ниже показано, что все targets Prometheus находятся в состоянии **UP**, то есть метрики собираются корректно:

![metrics](img/metrics.png )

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

> Скриншот демонстрирует работу мониторинга на двух машинах: **master** (Prometheus + Grafana + Alertmanager) и **node-1** (сервисы приложения и Docker контейнеры).



wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter
tar xvf node_exporter*.tar.gz
sudo mv node_exporter*/node_exporter /usr/local/bin/
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo nano /etc/systemd/system/node_exporter.service
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target
sudo systemctl daemon-reexec
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
Шаг 6. Установить Docker (на app VM)
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
docker run hello-world
Шаг 8. Установить Prometheus (monitoring VM)
wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus
tar xvf prometheus*.tar.gz
sudo mv prometheus-*/ /opt/prometheus
sudo nano /opt/prometheus/prometheus.yml
sudo apt-get install -y adduser libfontconfig1 musl
wget https://dl.grafana.com/grafana/release/12.4.1/grafana_12.4.1_22846628243_linux_amd64.deb
sudo dpkg -i grafana_12.4.1_22846628243_linux_amd64.deb 
docker run -d \
--name postgres \
-e POSTGRES_PASSWORD=postgres \
-p 5432:5432 \
postgres
docker run -d \
--name postgres_exporter \
-p 9187:9187 \
-e DATA_SOURCE_NAME="postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable" \
quay.io/prometheuscommunity/postgres-exporter
wget https://github.com/prometheus/alertmanager/releases/latest/download/alertmanager
/opt/prometheus/alerts.yml
/opt/prometheus/alerts.yml
sudo nano nginx.conf