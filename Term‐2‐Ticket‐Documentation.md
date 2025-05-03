# Ticket ID 274 [Implement Prometheus and Grafana Monitoring System](https://rt.dataraster.com/Ticket/Display.html?id=274)

### For this ticket I have got the following tasks to achieve:

* 🔧 Prometheus Setup — Priority: High
Install Prometheus v2.53.4 on the backup server

Configure prometheus.yml with correct scrape intervals

Create a systemd service for Prometheus

Verify access to Prometheus web interface at http://<server-ip>:9090

* 🔧 Node Exporter (Local & Remote) — Priority: High
Install node_exporter v1.9.1 on backup server

Set up systemd service for node_exporter (on backup server)

Add backup server target to prometheus.yml

* 🚨 Alert Rules (Part 1) — Priority: High
Create rule1.yml:

Instance down detection

High CPU usage alert

Validate rule1.yml using promtool

* ✅ Verification (Part 1) — Priority: High
Confirm Prometheus targets are up

Ensure rule1.yml alerts are evaluating

## To achieve the following task I have taken the following steps:

* Install Prometheus in the backup server:
```
wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/prometheus-2.53.4.linux-amd64.tar.gz
```
![{D12F399C-0646-4285-A90A-95D2FE9AAB3A}](https://github.com/user-attachments/assets/fdfb56f1-0b7e-44eb-b8af-efc00b9755bc)

* Extract the tar file:
```
tar -xvf prometheus-2.53.4.linux-amd64.tar.gz
```
![{E820574B-5DFE-4613-AAF6-67CE35ECDA32}](https://github.com/user-attachments/assets/501b8154-a535-4f1a-aa42-47161a27867b)

* Now lets go and check if Prometheus is installed and has been extracted:
![{FAEF2969-308C-48E3-9310-8CBE8D076409}](https://github.com/user-attachments/assets/66a400b1-22b8-4cf9-abbb-4285273a3815)

* Now we are going to make sure that the contents of the prometheus.yml  is as following:

```
# my global config
global:
scrape_interval: 15s
evaluation_interval: 15s
# Alertmanager configuration
alerting:
alertmanagers:
- static_configs:
- targets:
# - alertmanager:9093
# Load rules once and periodically evaluate them according to the global ’evaluation_interval’.
rule_files:
# - "first_rules.yml"
# - "second_rules.yml"
# A scrape configuration containing exactly one endpoint to scrape:
# Here it’s Prometheus itself.
scrape_configs:
# The job name is added as a label ‘job=<job_name>‘ to any timeseries scraped from this config.
- job_name: ’prometheus’
# metrics_path defaults to ’/metrics’
# scheme defaults to ’http’.
static_configs:
- targets: [’localhost:9090’]
```

![{0577390C-87D3-401C-BDD9-0A4F66FB111C}](https://github.com/user-attachments/assets/445ec6e3-5bf3-4a20-a851-1f64d49bfcbc)

* Now we will start Prometheus manually as an initial test:
```
sudo ./prometheus --config.file=prometheus.yml
```
![{C70222E9-A069-46D3-8395-012889625E50}](https://github.com/user-attachments/assets/ce8f7684-5936-4360-bd91-2686e2fce867)
![{E1727C4F-6023-4DA8-A7F3-8E41399B0E6F}](https://github.com/user-attachments/assets/bf729955-b21d-4f52-b225-abbb19f72a5f)

* We will now create a Prometheus Systemd service:

we will copy the files initially by using the following command:

```
sudo cp -r . /usr/local/bin/prometheus
```
![{D9612E2C-8942-420E-A2EA-78886DF99CE3}](https://github.com/user-attachments/assets/1483684a-9d73-47a3-805b-0f2cd99021ff)

* We will create a Prometheus.service file in the /etc/systemd/system directory:
```
sudo nano /etc/systemd/system/prometheus.service
```
and we will add the following line of code in it:
```
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
ExecStart=/usr/local/bin/prometheus/prometheus \
  --config.file=/usr/local/bin/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/data \
  --web.console.templates=/usr/local/bin/prometheus/consoles

RestartSec=5s

[Install]
WantedBy=multi-user.target

```
![{10F3AF40-CEC3-4C47-A046-BEF0FFEEAE37}](https://github.com/user-attachments/assets/f1e0f558-69da-414c-a8b0-2b295023db4f)

* Now we will create the required data directory:

```
sudo mkdir -p /var/lib/prometheus/data
sudo chown -R prometheus:prometheus /var/lib/prometheus
```
