# 📊 Prometheus & Grafana Monitoring and Alerting Project

This project demonstrates the complete setup of a centralized **monitoring and alerting system** using:

- **Prometheus**
- **Node Exporter**
- **Grafana (v12+)**
- **Ubuntu Server**

The project goes beyond dashboards and focuses on **real-world alerting**, including:

- CPU alerting
- Disk alerting
- Memory alerting
- Evaluation groups
- Pending periods
- Alert recovery validation
- Debugging Grafana Alerting requirements

This was built and tested step-by-step as part of a hands-on DevOps learning journey.

---

# 🏗 Architecture Overview


---

# 🛠 Tools & Technologies Used

- Ubuntu Server
- Prometheus
- Node Exporter
- Grafana (Grafana 12+ Alerting)
- systemd
- PromQL
- stress (for alert testing)

---

# 🚀 Installation & Setup Process

## 1️⃣ Install Node Exporter

- Downloaded and extracted Node Exporter
- Created a systemd service
- Verified metrics endpoint:


---

# 🛠 Tools & Technologies Used

- Ubuntu Server
- Prometheus
- Node Exporter
- Grafana (Grafana 12+ Alerting)
- systemd
- PromQL
- stress (for alert testing)

---

# 🚀 Installation & Setup Process

## 1️⃣ Install Node Exporter

- Downloaded and extracted Node Exporter
- Created a systemd service
- Verified metrics endpoint:

Started as systemd service
Verified targets:
http://<adebiyi05@realserver-192.168.0.142>:9090/targets

3️⃣ Install Grafana

Installed via apt repository

Changed default port to avoid conflict

Verified service status:

sudo systemctl status grafana-server
Added Prometheus as data source

Imported Node Exporter dashboard

Dashboard Configuration

Prometheus configured as Grafana data source

Node Exporter dashboard imported

Verified metrics for:

CPU usage

Memory usage

Disk usage

System load

Network activity

🚨 Alerting Implementation (Core of This Project)

All alerts were created using Grafana Alerting (Grafana 12+).

Shared Alert Configuration

Folder: cpu alert

Evaluation group interval: 1m

Pending period: 5m

Keep firing for: 5m

Contact point: default (Grafana managed alerts)

🔴 CPU Usage Alert
Alert Name
High CPU Usage

Trigger Condition

CPU usage > 80% for 5 minutes

PromQL Query

100 - (
  avg by (instance) (
    node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} /
    node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
  ) * 100
)



Alert Testing & Validation
CPU Alert Testing Procedure

CPU load was generated using:

stress --cpu $(nproc) --timeout 420

Observed Alert Lifecycle

Normal – CPU below threshold

Pending – CPU above 80%, waiting 5 minutes

Firing (if sustained)

Recovery (Normal) – CPU load stopped

This validated:

Correct PromQL logic

Evaluation interval enforcement

Pending period behavior

Alert recovery

No alert flapping


Troubleshooting & Lessons Learned

During setup, several real-world issues were resolved:

dpkg was interrupted error fixed using:

sudo dpkg --configure -a
sudo apt --fix-broken install


Grafana Alerting required:

Explicit evaluation groups

Folder assignment

Contact points

Notification policies

UI error messages may not clearly indicate root cause


Key DevOps Takeaways

Monitoring is easy — alerting requires deeper understanding

Alerts must be tested, not just configured

Pending periods prevent false positives

Proper recovery behavior is essential

Understanding PromQL is critical for reliability

Debugging is part of real DevOps engineering



Built and tested by Adebiyi as part of a practical DevOps engineering journey focused on monitoring, alerting, and troubleshooting.
