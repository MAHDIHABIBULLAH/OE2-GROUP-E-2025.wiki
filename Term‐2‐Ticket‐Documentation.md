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