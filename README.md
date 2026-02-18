1️⃣ System Update
sudo apt update && sudo apt upgrade -y

2️⃣ Install Node Exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.10.2/node_exporter-1.10.2.linux-amd64.tar.gz
tar -xvf node_exporter-1.10.2.linux-amd64.tar.gz
cd node_exporter-1.10.2.linux-amd64
./node_exporter &


Node Exporter exposes system metrics on:

http://localhost:9100

3️⃣ Install Prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
tar -xvf prometheus-2.52.0.linux-amd64.tar.gz
cd prometheus-2.52.0.linux-amd64


Edit prometheus.yml:

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']


Start Prometheus:

./prometheus --config.file=prometheus.yml


Runs on:

http://localhost:9090

4️⃣ Install Grafana
sudo apt install grafana -y
sudo systemctl start grafana-server
sudo systemctl enable grafana-server


Runs on:

http://localhost:3000

📊 Dashboard Queries
CPU Usage
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

Memory Usage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) 
/ node_memory_MemTotal_bytes * 100

Disk Usage
(node_filesystem_size_bytes{fstype!="tmpfs"} 
- node_filesystem_free_bytes{fstype!="tmpfs"}) 
/ node_filesystem_size_bytes{fstype!="tmpfs"} * 100

🔥 Load Testing

To simulate CPU load:

sudo apt install stress -y
stress --cpu 2 --timeout 60


Observed spike in CPU usage on Grafana dashboard.
