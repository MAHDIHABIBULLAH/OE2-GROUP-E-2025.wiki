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
* After the following commands we will run the following command to reload all the service :
```
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl status prometheus
```
![{7A168192-9D09-4BE2-BE1D-E025CD635AAF}](https://github.com/user-attachments/assets/29dd4599-08f8-4ece-b3af-38107f0ec88d)

* Now lets check the web page for prometheus again:
```
http://back-up server ip:9090/targets
```
![{A9070578-D480-442E-8777-E759A1D2B6A8}](https://github.com/user-attachments/assets/8c03363f-8f9c-43ad-a52f-f7af405bdc36)

## Setting up node exporter:

We will install the node exporter by using the following command:

```
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
node_exporter-1.9.1.linux-amd64.tar.gz
```
![{BDF3D747-7A6F-4FEA-9118-D3C66DF326DC}](https://github.com/user-attachments/assets/b7a61fe3-39fe-499d-94fc-b5a10e11e0b5)

* Now we will extract it and for doing that we will use the following command:

```
tar -xvf node_exporter-1.9.1.linux-amd64.tar.gz
cd node_exporter-1.9.1.linux-amd64
```
![{B63AF4B8-BDE7-4D42-8DF1-33D176D70127}](https://github.com/user-attachments/assets/ea117527-3bd5-41db-a01a-18cb6272e958)

* Now we are gonna run the following command in the extracted directory:
```
./node_exporter
```
![{9742B757-CC56-4986-9D7E-574A986147A2}](https://github.com/user-attachments/assets/ab9c6dff-71e6-4b45-9138-52197bafafec)

![{66948C17-0E82-4634-B901-71F02D7A6074}](https://github.com/user-attachments/assets/0e7f3878-2b11-4e7c-b54c-a0092eb357d0)

* Now we will copy the node_exporter into the following file with the following command:
```
cp node_exporter /usr/local/bin/
```
![{EC5BF4C2-D0AC-485A-B74A-F8E10502214C}](https://github.com/user-attachments/assets/10c5c75d-73c5-41cf-bce8-9b7eae533cc8)

* Now we will create a systemd file for node_exporter as we did for Prometheus:

```
sudo nano /etc/systemd/system/node_exporter.service
```
and add the following line of code in it:
```
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target

```
![{3740F216-4D3E-4C26-9E4F-FE2530483A79}](https://github.com/user-attachments/assets/867992c0-88e4-4107-9fb2-9d7f033cc1ef)

* Now we will start and enable using the following commands:
```
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
sudo ufw allow 9100/tcp
```

![{8DEB841C-C7A1-4FDC-9FC6-6892BA69AD9E}](https://github.com/user-attachments/assets/55ebf907-ddc5-4b4d-9df1-b7e7d904d599)

* Now lets check if we can start, stop or check the status of node exporter using systemctl commands:
```
sudo systemctl status node_exporter.service
```
![{696282C2-33C3-41FB-A4A5-ADCBB4702522}](https://github.com/user-attachments/assets/168a2107-eb06-422e-a0bc-f158aee85a59)

* To get Prometheus to use the exporter, we need to configure the new target in its configuration file, prometheus.yml.
You can see that currently, we only have one job specified in our config file, we need to add the exporter as the second
job.
Add the following under the scrape_configs section:
```
- job_name: ’node-exporter’
static_configs:
- targets: [’localhost:9100’]
```
![{66583800-C525-49C3-9D69-10F98192500F}](https://github.com/user-attachments/assets/a94049cd-edb5-4b90-9f1d-cce7b6ecbae3)

# TICKET ID 296 [Develop Comprehensive Backup Strategy for Server Infrastructure](https://rt.dataraster.com/Ticket/Display.html?id=296)

# 📦 Backup and Recovery Plan for Azure Environment

## 🔐 Threat Modeling & Data Identification

### Critical Data Catalog

| Server       | Data Type                      | Storage Format             | Location                          |
|--------------|--------------------------------|-----------------------------|-----------------------------------|
| app-x        | ownCloud files, configs        | Filesystem, PHP configs     | `/var/www/html/owncloud`          |
|              | SSL certs, Apache configs      | `.crt`, `.conf`             | `/etc/ssl`, `/etc/apache2`        |
| db-x         | ownCloud DB                    | MariaDB SQL database        | `/var/lib/mysql`                  |
|              | DB configs                     | `.cnf`                      | `/etc/mysql`                      |
| backup-x     | Backup archives                | `.tar.gz`, `.sql`, `.zip`   | `/srv/backups`                    |
| mgmt-x       | Puppet configs, scripts        | `.pp`, `.sh`, `.yaml`       | `/etc/puppet`, `/opt/scripts`     |

---

## 💾 Backup Strategy Development

### Backup Matrix

| Asset Type             | Server     | Frequency   | Tool/Method             | Retention |
|------------------------|------------|-------------|-------------------------|-----------|
| ownCloud user data     | app-x      | Daily       | `rsync`, `tar`          | 14 days   |
| ownCloud config        | app-x      | Daily       | `rsync`, `tar`          | 14 days   |
| ownCloud DB dump       | db-x       | Daily       | `mysqldump`             | 14 days   |
| System configs         | all        | Weekly      | `etckeeper`, `tar`      | 30 days   |
| SSL certs              | app-x      | Weekly      | `cp` + version control  | Until expiry |
| Puppet manifests       | mgmt-x     | Daily       | `git`, `tar`            | 30 days   |

> Backups stored on `backup-x`, replicated to Azure Blob Storage with versioning enabled.

---

## 🔁 Restoration Procedures

### General Server Restoration Checklist

1. Isolate affected server  
2. Reinstall OS or restore base image  
3. Restore configs from backup archive  
4. Reinstall required packages  
5. Restore data/app files  
6. Recheck services, logs, and permissions  

### ownCloud-Specific Restoration

| Step                                  | Command/Action |
|---------------------------------------|----------------|
| Restore ownCloud directory            | `tar -xvzf owncloud-app.tar.gz -C /var/www/html` |
| Restore config & SSL certs            | `cp -r backup/etc/* /etc/` |
| Restore ownCloud DB                   | `mysql -u root -p owncloud < owncloud.sql` |
| Run integrity check                   | `sudo -u www-data php occ integrity:check-core` |
| Set permissions                       | `chown -R www-data:www-data /var/www/html/owncloud` |

---

## 🛠 Implementation & Verification

### Automated Jobs Setup

- Use `cron` or `systemd timers` for:
  - `mysqldump` → `/srv/backups/db-$(date).sql`
  - `rsync` + `tar` → `/srv/backups/app-config.tar.gz`

### Validation Tasks

- **Weekly Restore Tests**
  - Use test VM to restore random backup
  - Validate functionality of apps/services

- **ownCloud Validation**
  - `occ` commands:
    - Check users, shares, file metadata
    - Validate external storage
    - Verify app enablement

---

## 📋 Acceptance Criteria Checklist

- [x] Backup matrix completed  
- [x] All backup methods configured & automated  
- [x] Weekly restore drills scheduled  
- [x] ownCloud restore tested & verified  
- [x] Documentation complete & reviewed  
- [x] Daily backup logs in place  
- [x] DNS/IP recovery plan documented  

---

## 📅 Review & Drill Schedule

| Activity                 | Frequency      |
|--------------------------|----------------|
| Backup Job Verification  | Daily @ 2AM    |
| Restore Drill            | Weekly (Sunday)|
| Plan Review              | 6th May, 2025  |

---

# Ticket 303 

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧰 Group-E Backup Automation Using Puppet</h1>
<p>This guide documents the full setup of automated backups using <code inline="">rsync</code> and Puppet for Group-E. It includes SSH setup, script distribution, cron automation, and restore verification.</p>
<hr>
<h2>✅ Overview</h2>

Step | Task
-- | --
1️⃣ | Set up SSH access to the backup server
2️⃣ | Organize backup folders on the backup server
3️⃣ | Prepare rsync scripts for app, db, and mgmt
4️⃣ | Create a Puppet module to deploy scripts
5️⃣ | Automate cron jobs using Puppet
6️⃣ | Apply Puppet on each server
7️⃣ | Verify backups and test restore


<hr>
<h2>🔐 Step 1: Set Up SSH Access</h2>
<p>Run on each of your servers (<code inline="">app</code>, <code inline="">db</code>, <code inline="">mgmt</code>):</p>
<pre><code class="language-bash">ssh-keygen -t rsa -b 4096 -C "group-e"
cat ~/.ssh/id_rsa.pub | ssh group-e@20.40.64.18 "mkdir -p ~/.ssh &amp;&amp; cat &gt;&gt; ~/.ssh/authorized_keys"
</code></pre>
<hr>
<h2>🗂️ Step 2: Create Backup Folder Structure</h2>
<p>On the backup server:</p>
<pre><code class="language-bash">ssh group-e@20.40.64.18
mkdir -p ~/storage/app ~/storage/db ~/storage/mgmt
passwd  # change your password
</code></pre>
<hr>
<h2>💻 Step 3: Prepare Backup Scripts</h2>
<h3>backup-app.sh</h3>
<pre><code class="language-bash">#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /var/www/html/owncloud/ group-e@20.40.64.18:/home/group-e/storage/app/app-owncloud-$TIMESTAMP/
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/apache2/ group-e@20.40.64.18:/home/group-e/storage/app/app-apache2-$TIMESTAMP/
</code></pre>
<h3>backup-db.sh</h3>
<pre><code class="language-bash">#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
mysqldump -u root -p'[your_password]' owncloud &gt; /tmp/owncloud.sql
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /tmp/owncloud.sql group-e@20.40.64.18:/home/group-e/storage/db/db-owncloudsql-$TIMESTAMP.sql
</code></pre>

### Updated db Script
<pre><code
#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
mysqldump -u owncloud -p'your_secure_password' owncloud > /tmp/owncloud.sql
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /tmp/owncloud.sql group-e@20.40.64.18:/home/group-e/storage/db/db-owncloudsql-$TIMESTAMP.sql
</code></pre>
<h3>backup-mgmt.sh</h3>
<pre><code class="language-bash">#!/bin/bash
TIMESTAMP=$(date +%F_%H-%M)
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /etc/puppet/ group-e@20.40.64.18:/home/group-e/storage/mgmt/mgmt-puppet-$TIMESTAMP/
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /opt/scripts/ group-e@20.40.64.18:/home/group-e/storage/mgmt/mgmt-scripts-$TIMESTAMP/
</code></pre>
<hr>
<h2>📦 Step 4: Puppet Module Setup</h2>
<p>Create module:</p>
<pre><code class="language-bash">cd /etc/puppetlabs/code/environments/production/modules
puppet module generate group-e-backup
</code></pre>
<p>Directory structure:</p>
<pre><code>backup/
├── files/
│   ├── backup-app.sh
│   ├── backup-db.sh
│   └── backup-mgmt.sh
├── manifests/
│   └── init.pp
</code></pre>
<h3><code inline="">init.pp</code></h3>
<pre><code class="language-puppet">class backup (
  String $role,
) {

  $script_file = $role ? {
    'app'  =&gt; 'backup-app.sh',
    'db'   =&gt; 'backup-db.sh',
    'mgmt' =&gt; 'backup-mgmt.sh',
    default =&gt; fail("Unknown role: ${role}"),
  }

  file { '/opt/scripts':
    ensure =&gt; directory,
    owner  =&gt; 'root',
    group  =&gt; 'root',
    mode   =&gt; '0755',
  }

  file { '/opt/scripts/backup.sh':
    source =&gt; "puppet:///modules/backup/${script_file}",
    owner  =&gt; 'root',
    group  =&gt; 'root',
    mode   =&gt; '0755',
  }

  cron { 'backup-cron':
    command =&gt; '/opt/scripts/backup.sh',
    user    =&gt; 'root',
    hour    =&gt; $role ? {
      'app'  =&gt; ['0', '6', '12', '18'],
      'db'   =&gt; ['1', '7', '13', '19'],
      'mgmt' =&gt; ['2', '8', '14', '20'],
    },
    minute  =&gt; '0',
    ensure  =&gt; present,
  }
}
</code></pre>
<hr>
<h2>🧩 Step 5: Assign Puppet Class in site.pp</h2>
<pre><code class="language-puppet">node 'app.e.internal' {
  class { 'backup':
    role =&gt; 'app',
  }
}

node 'db.e.internal' {
  class { 'backup':
    role =&gt; 'db',
  }
}

node 'mgmt.e.internal' {
  class { 'backup':
    role =&gt; 'mgmt',
  }
}
</code></pre>
<hr>
<h2>🚀 Step 6: Apply the Puppet Module</h2>
<p>On each node:</p>
<pre><code class="language-bash">sudo puppet agent -t
</code></pre>
<hr>
<h2>✅ Step 7: Test &amp; Verify</h2>
<p>Check the file and cron job:</p>
<pre><code class="language-bash">ls -l /opt/scripts/backup.sh
crontab -l
</code></pre>
<p>Run backup manually:</p>
<pre><code class="language-bash">sudo /opt/scripts/backup.sh
</code></pre>
<p>Verify files on the backup server:</p>
<pre><code class="language-bash">ssh group-e@20.40.64.18
ls ~/storage/app/
ls ~/storage/db/
ls ~/storage/mgmt/
</code></pre>
<hr>
<h2>🔁 Manual Restore Example</h2>
<pre><code class="language-bash">rsync -avz group-e@20.40.64.18:/home/group-e/storage/app/app-owncloud-2025-05-12_00-00/ /var/www/html/owncloud/
</code></pre>
<hr>
<blockquote>
<p>✅ Be sure to complete all setup before password authentication is disabled on the backup server.</p>
</blockquote></body></html><!--EndFragment-->

# 327: Implement Automated MySQL Backups Using mysqldump -sophie

### Created a user
`CREATE USER 'owncloud'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON owncloud.* TO 'owncloud'@'localhost';
FLUSH PRIVILEGES;
`

### Updated db script
Before

![7ed620fc-1014-44a2-8d17-8b4a6ca55cab](https://github.com/user-attachments/assets/5c0dc35c-355e-4d47-ac88-ebf785fcc388)

After

![3e42d1c7-1900-4c1e-8853-32e084ae1091](https://github.com/user-attachments/assets/f5f3fa58-a037-4158-91ad-6699dab7d958)

### Code for Updated db script
`TIMESTAMP=$(date +%F_%H-%M)
mysqldump -u owncloud -p'your_secure_password' owncloud > /tmp/owncloud.sql
rsync -avz -e "ssh -i ~/.ssh/id_rsa" /tmp/owncloud.sql group-e@20.40.64.18:/home/group-e/storage/db/db-owncloudsql-$TIMESTAMP.sql
`

I gave the backup-db.sh executable permissions so that i could test it 

![057f73b3-dbc5-42ae-90d9-645eeccccbba](https://github.com/user-attachments/assets/f865a589-647a-44c3-8b20-ca95bd59c13a)

Here it is in the off shore server 

![fcc42211-24c8-45cc-a933-2cfeadfbb4d9](https://github.com/user-attachments/assets/3685aa24-2720-4456-9565-e90525bc4040)

</body>
</html>



# TICKET NO 333 [Puppet-Managed OwnCloud User Creation for Client Onboarding](https://rt.dataraster.com/Ticket/Display.html?id=333)

### Objective

Automate the provisioning of OwnCloud user accounts for client onboarding using Puppet. This ensures:

* Consistent and secure user creation
* Enforced password policies
* Secure credential handling
* Reduced manual administrative effort

---

### Puppet Module Structure

The module `owncloud_users` is organized as follows:

```
owncloud_users/
├── files/
│   └── create_oc_users.sh
├── manifests/
│   ├── init.pp
│   └── config.pp
└── templates/
    └── user_list.csv.erb
```

* `files/create_oc_users.sh`: Bash script for bulk user creation.
* `manifests/init.pp`: Entry point for the module.
* `manifests/config.pp`: Handles script deployment and execution.
* `templates/user_list.csv.erb`: CSV format for credentials.

---

### Bash Script: `create_oc_users.sh`

This script automates the creation of 20 OwnCloud users with secure passwords.

**Features:**

* Uses `/dev/urandom` for password generation
* Leverages `occ` command for user creation
* Stores credentials in a secure CSV

```bash
#!/bin/bash
CSV_OUTPUT="/var/www/owncloud/user_list.csv"

if [ ! -f "$CSV_OUTPUT" ]; then
  echo "username,password" > "$CSV_OUTPUT"
fi

for i in $(seq -w 01 20); do
  username="ocuser$i"
  password=$(< /dev/urandom tr -dc 'a-zA-Z0-9' | head -c10)
  sudo -u www-data env OC_PASS="$password" php /var/www/owncloud/occ user:add --password-from-env "$username"
  echo "$username,$password" >> "$CSV_OUTPUT"
done

chmod 600 "$CSV_OUTPUT"
echo "Created users saved in $CSV_OUTPUT"
```

---

### Enforcing Password Reset

To force users to reset their password on first login:

1. Log in to OwnCloud as an admin
2. Go to **Apps** and enable **Password Policy**
3. Navigate to **Settings > Security**
4. Enable: **"Enforce password change on first login"**

---

### Puppet Configuration

#### `init.pp`

```puppet
class owncloud_users {
  include owncloud_users::config
}
```

#### `config.pp`

```puppet
class owncloud_users::config {
  file { '/usr/local/bin/create_oc_users.sh':
    ensure  => file,
    mode    => '0750',
    owner   => 'root',
    group   => 'root',
    source  => 'puppet:///modules/owncloud_users/create_oc_users.sh',
  }

  exec { 'create_owncloud_users':
    command     => '/usr/local/bin/create_oc_users.sh',
    path        => ['/usr/bin', '/usr/local/bin'],
    refreshonly => true,
    subscribe   => File['/usr/local/bin/create_oc_users.sh'],
  }
}
```

---

### Delivering Credentials

* Credentials are stored in: `/var/www/owncloud/user_list.csv`
* Permissions: `600` (read/write root only)
* Delivery: Secure channel (e.g., encrypted email, shared vault)
* Clean-up: Delete the CSV after secure delivery is confirmed

---

### Summary

This solution automates the secure creation of OwnCloud accounts using Puppet. It reduces manual errors, enforces security policies, and streamlines onboarding for new clients.

# #338: Self-Healing NRPE Service Implementation

### Define Event Handler Command in commands.cfg
In /etc/nagios4/objects/commands.cfg:

```
define command {
  command_name    restart-nrpe-handler
  command_line    sudo -u group-a /usr/local/bin/restart_nrpe.sh "$HOSTNAME$" "$SERVICESTATE$" "$STATETYPE$" "$SERVICEATTEMPT$"
}
```

![{A18207CE-341E-4AA5-AF72-C7AA77690304}](https://github.com/user-attachments/assets/2f4481b0-5be5-43ac-93bf-e00a18c79f5e)

### Create the Event Handler Script
Path: /usr/local/bin/restart_nrpe.sh on mgmt-e:

```
#!/bin/bash

REMOTE_HOST="$1"
SERVICE_STATE="$2"
STATE_TYPE="$3"
SERVICE_ATTEMPT="$4"

REMOTE_CMD="sudo systemctl restart nagios-nrpe-server.service"

if [[ "$SERVICE_STATE" == "CRITICAL" ]]; then
    echo "$(date): Restarting NRPE on $REMOTE_HOST due to CRITICAL state..."
    ssh -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=no group-a@"$REMOTE_HOST" "$REMOTE_CMD"

    if [ $? -eq 0 ]; then
        echo "NRPE restarted successfully on $REMOTE_HOST"
        exit 0
    else
        echo "Failed to restart NRPE on $REMOTE_HOST"
        exit 2
    fi
else
    echo "$(date): No restart needed for state $SERVICE_STATE"
    exit 0
fi
```

![{4A5C99C3-B2DC-4028-9222-E0344AEA4F92}](https://github.com/user-attachments/assets/5fdd8b87-a90f-4e87-a4ff-bc8c4e49cede)

### Define nrpe alive 

![{CA7D108B-1060-4DAD-ADBC-FF1B376A6021}](https://github.com/user-attachments/assets/1db31086-22d5-482d-9117-95920ab41150)

### Ownership and permissions:

```
sudo chown nagios:nagios /usr/local/bin/restart_nrpe.sh
sudo chmod 755 /usr/local/bin/restart_nrpe.sh
```



## Malware attack on db and apps 26/05/25 -sophie
I ran the `sudo /opt/puppetlabs/bin/puppet agent –test` and got this error 

![image](https://github.com/user-attachments/assets/9d237489-c0b5-412d-b4e8-be8e06b3b6b4)

So I ran this command `sudo du -sh /* 2>/dev/null | sort -h`
`du -sh /*` du stands for disk usage.
`-s` means summarize, so it gives only the total size of each item instead of listing every file.
`-h` means human-readable, so it shows sizes like K, M, or G (e.g., 5.2G instead of 5274323423 bytes).
`/*` means look at everything in the root directory (/) — all top-level folders like /etc, /home, /var, etc.
`2>/dev/null`
This part suppresses error messages.
Some directories (like /proc or /sys) can’t be read fully, so du might print errors.
`2>` redirects stderr (error messages) to `/dev/null`, which is like a "black hole" that discards the output.
`| sort -h`
The `|` pipes the output of du into sort.
sort `-h` sorts by human-readable size (i.e., understands K, M, G).
So the output will be sorted from smallest to largest folder.

![image](https://github.com/user-attachments/assets/12408cdc-552e-4660-a084-910107b5b2f5)

`sudo du -sh /var/* 2>/dev/null | sort -h`

![image](https://github.com/user-attachments/assets/f8914b86-3e68-4654-9a1e-980a72c5996f)

![image](https://github.com/user-attachments/assets/bb657729-6440-4f62-97ac-6b53abc10625)

Then i removed the diskbomb using `sudo rm -rf /var/tmp/diskbomb` and ran `df -h` to make sure the issue was gone 

![image](https://github.com/user-attachments/assets/dad492eb-1f2a-48ce-bad2-b26c5f1787e1)

I followed the same steps on the apps server 

back on the db server I then had an issue with maria where it has permission issues

I tried this command `sudo chown -R mysql:mysql /var/lib/mysql` the error was still there
Then I tried `sudo chmod 750 /var/lib/mysql` and the issue still persisted so I ran this 
`sudo chown -R mysql:mysql /var/lib/mysql
sudo find /var/lib/mysql -type d -exec chmod 750 {} \;
sudo find /var/lib/mysql -type f -exec chmod 640 {} \;
`
And the started it with `sudo systemctl start mysql`
And checked with `sudo systemctl status mysql`

It then worked but the stopped which made my think there must be a something going on and I then checked process using `pstree -p`  and saw this 

![image](https://github.com/user-attachments/assets/4c0418ed-fc35-47be-8a43-4824e7102a3f)

![image](https://github.com/user-attachments/assets/adf809c0-6401-4b09-a2e4-2f882a2e4b1e)

I then looked used `ps aux | grep attack` and found that the attacks where in `/usr/local/bin/tmp` I then removed them using sudo rm <file name>`

![image](https://github.com/user-attachments/assets/f28c2b9c-7809-4559-a797-17d77f06765d)

Then I killed the processes and using `sudo kill -9 <file id num>

![image](https://github.com/user-attachments/assets/5d26d010-f0c8-4966-a280-fc188d8f94ca)

Ran `pstree -p` again 

![image](https://github.com/user-attachments/assets/f2f4c567-6ce1-4705-af05-c5cc02482428)

The malware is now dead 
Then I redid the commands to give permissions
`sudo find /var/lib/mysql -type d -exec chmod 750 {} \; && \
sudo find /var/lib/mysql -type f -exec chmod 660 {} \; && \
sudo chown -R mysql:mysql /var/lib/mysql 
`

![image](https://github.com/user-attachments/assets/a2a05bb0-1e65-402c-8bee-d1a7563f84ed)

I restated mariadb 
Using `sudo systemctl restart mariadb`

![image](https://github.com/user-attachments/assets/355aa8ef-d88b-448f-a0c1-af51cf40e042)










#### 344 - Investigate Possible Security Breach – Service Outage on Multiple Servers


 

### For This Ticket I have to achieve: 

✅ Any commands, tools, or scripts used for detection and/or resolution 

✅ Steps to mitigate current issues and prevent future reoccurrence 

✅ Communication trail with stakeholders 

### MY NOTES 


# Checking system resources and current state of vm 
<img width="528" alt="Screenshot 2025-05-27 at 1 36 35 PM" src="https://github.c
<img width="398" alt="Screenshot 2025-05-27 at 1 37 08 PM" src="https://github.com/user-attachments/assets/c29b762b-bbcd-4ff3-ae33-da35bf29cd75" />
om/user-attachments/assets/8d3619e4-bb7a-4a6e-b575-97fde690bec3" />
Port is down. Investigating further. The primary issue seems to be that MariaDB can’t create a test file, resulting it being unable to start. This causes ownCloud to not be able to connect. There also seems to be networking problems between the puppet master and puppet nodes?.  

<img width="548" alt="Screenshot 2025-05-27 at 1 37 43 PM" src="https://github.com/user-attachments/assets/f5cbcdf6-e04c-417c-88b8-ab3bb03edf1c" />

There appears to be issues with the permissions of mysql.



<img width="514" alt="Screenshot 2025-05-27 at 1 38 35 PM" src="https://github.com/user-attachments/assets/0e7750a7-ecb0-47bf-beeb-d2679be49986" />

There are still issues.
<img width="619" alt="Screenshot 2025-05-27 at 1 39 37 PM" src="https://github.com/user-attachments/assets/2c28db6d-451f-49c9-b614-69054949bc10" />

I stopped the simulated attack. We now need to rebuild the database. It appears to have been corrupted due to the attack. I need to reinstall it. 

Here are some of the commands I ran;
sudo systemctl stop mariadb.service 
sudo mv /var/lib/mysql /var/lib/mysql.corrupt 
sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql 
sudo systemctl start mariadb.service 
sudo systemctl status mariadb.service 

The configuration is now Successful.

### Trigger/Root Cause(s): 

Permissions Error with mysql (at first i thought it was this? So I ran all that chmod stuff). Not sure if this was needed to be fixed. 

The main thing I found was that well owncloud was not starting.  

### Impact (List impacted systems/services and how operations/users were affected) 

OwnCloud was unable to start. Mariadb/mysql was fully down.  

 

### Detection: (Describe how the issue was identified (e.g., monitoring alerts, manual reports, log analysis).) 

Nagios picked up a critical error, saying ownCloud was down.  

### Resolution Steps; 

(MORE IN DEPTH ABOVE)... 

Owncloud was down. This was because the mariadb could not create a test fiel d(or initilise).  

It could not initilise due to the fact that there was a simulated attack script running. I disabled it.  

Then I tried to restart but it seemed like the mysql(db) thing was corrupt. From here, I moved the corrupt files into a temp directory for backup and reinstalled it. (Took a bit of tweaking) but this did seem to work. I restart the services then it all worked. 

### CORRESPONDANCE; 
Sophie had alaerted me as to the ticket, and delegated it to me, I (Zac) spent a while and fix it and it manged to work. Mahdi, Chimmed in at the right time and was there for support if need be, but it did all seem to be operational. Mahdi ran some tests of the ticket to confirm it was operational. Sophie was doing another ticket at the time. Mahdi also ran and configured fail2ban


### ERROR MESSAGE
“CRITICAL 	05-26-2025 01:21:44 	0d 10h 36m 30s 	3/3 	HTTP CRITICAL: HTTP/1.1 599 Broken - string 'ownCloud' not found on 'https://group-e.op-bit.nz:443/index.php/login' - 342 bytes in 0.035 second response time” 

This has been solved.


### Subtickets
??


### Time Taken
Zac - 2 hours to fix issue, 2 hours for documentation
Mahdi - ???


### Lessons Learned
Zac – I have a deeper understanding on how these vms are configured, the interplay between puppetmaster, how nagios works and what steps to take. As well as how to document properly.  

### Mahdis Documentation
<img width="624" alt="Screenshot 2025-05-27 at 1 44 41 PM" src="https://github.com/user-attachments/assets/34e711b6-508a-4331-b715-1a0709cf0253" />
<img width="425" alt="Screenshot 2025-05-27 at 1 45 02 PM" src="https://github.com/user-attachments/assets/716f4de3-8b8f-45e9-ab26-395b1f9c5407" />


# TICKET NO 350 [System Hardening & Patch Management Implementation](https://rt.dataraster.com/Ticket/Display.html?id=350)



# 📌 Puppet + Nagios SSH Monitoring & System Hardening (Assessment 2 Resolution)

## 🎯 Objective

Resolve two critical tickets as part of Assessment 2 – Team Operations:

1. **Monitor and alert on SSH login failures** using a custom NRPE plugin and Nagios alerting.
2. **Harden all servers and automate package updates using Puppet**, including:
   - Security patches
   - SSH config hardening
   - Fail2Ban protection
   - Centralized Nagios monitoring

## 🖥️ Assigned Servers

- `mgmt-e` (Nagios + Puppet Master)
- `apps-e`
- `backup-e`
- `db-e`

## 📂 Puppet Module Directory Used

```bash
/etc/puppetlabs/code/modules/
```

Modules created:
- `nrpe`
- `ssh_hardening`
- `fail2ban`
- `update`

## ✅ Puppet NRPE Monitoring for SSH Login Failures

### 🔧 1. Puppet Module: `nrpe/init.pp`

```puppet
class nrpe {
  package { 'nagios-nrpe-server':
    ensure => installed,
  }

  file { '/usr/local/nagios/libexec':
    ensure => directory,
    owner  => 'nagios',
    group  => 'nagios',
    mode   => '0755',
  }

  file { '/usr/local/nagios/libexec/check_syslog_errors.sh':
    ensure => file,
    owner  => 'nagios',
    group  => 'nagios',
    mode   => '0755',
    source => 'puppet:///modules/nagios/check_syslog_errors.sh',
  }

  file { '/etc/nagios/nrpe.cfg':
    ensure  => file,
    owner   => 'root',
    group   => 'root',
    mode    => '0644',
    source  => 'puppet:///modules/nrpe/nrpe.cfg',
  }

  service { 'nagios-nrpe-server':
    ensure    => running,
    enable    => true,
    subscribe => File['/etc/nagios/nrpe.cfg'],
  }
}
```

### 🧠 2. Custom NRPE Commands (`nrpe.cfg`)

```ini
allowed_hosts=mgmt-e,13.75.182.196

command[check_nrpe_daemon]=/usr/lib/nagios/plugins/check_procs -c 1:1 -C nrpe
command[check_ssh_failures]=/usr/lib/nagios/plugins/check_ssh_failures.sh
```

### 📜 3. SSH Failure Script (`check_ssh_failures.sh`)

```bash
#!/bin/bash
FAILS=$(grep "Failed password" /var/log/auth.log | wc -l)
THRESHOLD=4

if [ "$FAILS" -gt "$THRESHOLD" ]; then
  echo "CRITICAL - $FAILS failed SSH logins"
  exit 2
else
  echo "OK - $FAILS failed SSH logins"
  exit 0
fi
```

Location: `/usr/lib/nagios/plugins/check_ssh_failures.sh`  
Permissions: `chmod +x`

### 🧪 4. Validation for SSH Alerts

Simulated brute-force attempts:
```bash
for i in {1..6}; do ssh invaliduser@localhost; done
```

Nagios returned:
```
CRITICAL - 17295 failed SSH logins
```

### ❌ 5. Fixed NRPE Daemon Process CRITICAL

Problem:
```
PROCS CRITICAL: 3 processes with command name 'nrpe'
```

Fix:
```bash
sudo pkill -f nrpe
sudo systemctl restart nagios-nrpe-server
```

Validated:
```bash
ps aux | grep nrpe
# Only 1 NRPE process should remain
```

## 🛡️ Puppet System Hardening (SSH + Fail2Ban + Updates)

### 🔁 6. Package Update Module (`update/init.pp`)

```puppet
exec { 'apt-update':
  command     => '/usr/bin/apt-get update',
  path        => ['/usr/bin', '/usr/sbin'],
}

exec { 'apt-upgrade':
  command     => '/usr/bin/DEBIAN_FRONTEND=noninteractive apt-get upgrade -yq',
  path        => ['/usr/bin', '/usr/sbin'],
  environment => ['DEBIAN_FRONTEND=noninteractive'],
  require     => Exec['apt-update'],
}
```

Validation:
```bash
apt list --upgradable
# No packages should be shown
```

### ⚙️ 7. Enable Auto Updates

```puppet
file { '/etc/apt/apt.conf.d/20auto-upgrades':
  ensure  => file,
  content => "APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
",
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
}
```

### 🔐 8. SSH Hardening Puppet Code (`ssh_hardening/init.pp`)

```puppet
file_line { 'Disable Root Login':
  path  => '/etc/ssh/sshd_config',
  line  => 'PermitRootLogin no',
  match => '^PermitRootLogin',
  notify => Service['ssh'],
}

file_line { 'Set Login Grace Time':
  path  => '/etc/ssh/sshd_config',
  line  => 'LoginGraceTime 30s',
  match => '^LoginGraceTime',
  notify => Service['ssh'],
}

file_line { 'Set MaxAuthTries':
  path  => '/etc/ssh/sshd_config',
  line  => 'MaxAuthTries 4',
  match => '^MaxAuthTries',
  notify => Service['ssh'],
}

service { 'ssh':
  ensure => running,
  enable => true,
}
```

### 🚫 9. Fail2Ban Setup via Puppet (`fail2ban/init.pp`)

```puppet
package { 'fail2ban':
  ensure => installed,
}

file { '/etc/fail2ban/jail.local':
  ensure  => file,
  content => "[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 4
bantime = 1800
findtime = 900
",
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
  notify  => Service['fail2ban'],
}

service { 'fail2ban':
  ensure => running,
  enable => true,
}
```

## ✅ Validation Table

| Item                                | Validation                                   | Status |
|-------------------------------------|----------------------------------------------|--------|
| Puppet agent ran without error      | `puppet agent --test`                        | ✅ OK  |
| Packages up-to-date                 | `apt list --upgradable`                      | ✅ OK  |
| SSH Root login disabled             | `grep Root /etc/ssh/sshd_config`             | ✅ OK  |
| LoginGraceTime and MaxAuthTries     | `sshd -T`                                    | ✅ OK  |
| Fail2Ban jail active                | `fail2ban-client status sshd`                | ✅ OK  |
| NRPE Daemon Process monitored       | Nagios alert returns `OK`                    | ✅ OK  |
| SSH Login Failures detected         | Custom NRPE script returns correct status    | ✅ OK  |

## 📄 Summary

- All tasks defined in both tickets are **fully completed**.
- All Puppet manifests are **modular, idempotent, and documented**.
- All alerts are functional in **Nagios via NRPE**.
- Security hardening and auto-updates are **enforced via Puppet**.

## 🧑‍💻 Prepared By

- **Group:** group-e  
- **Assessment:** Year 3 – Assessment 2: Team Operations Exercise  
- **Submission Date:** ✅ Before 30th May 2025  

# #356: Data Recovery & Password Reset for Ocusers 01 & 03
### Password Reset

Passwords were reset using the OwnCloud OCC command-line tool:
```
sudo -u www-data php /var/www/owncloud/occ user:resetpassword ocuser01
sudo -u www-data php /var/www/owncloud/occ user:resetpassword ocuser03
```

![283ab767-dd93-46bb-ae88-d962f173de45](https://github.com/user-attachments/assets/f62a62aa-16dc-40df-a360-b074cb0ab551)

Password hashes were also generated and checked for audit purposes:

```
php -r "echo password_hash('alejtPw6GU', PASSWORD_BCRYPT) . PHP_EOL;"
php -r "echo password_hash('T07AREJjCi', PASSWORD_BCRYPT) . PHP_EOL;"
```

![53511896-1a9a-4a4a-9020-6f383fc23043](https://github.com/user-attachments/assets/e6f52375-650a-41c9-a13a-8067b169f6e4)

The new passwords were updated and put into the owncloud database 


### Restore User Files
Recovered data was restored from the backup directory and permissions were corrected:

```
sudo chown -R www-data:www-data /var/www/owncloud/data/ocuser01
sudo chown -R www-data:www-data /var/www/owncloud/data/ocuser03
```

Once restored, each user's files were re-indexed:
```
sudo -u www-data php /var/www/owncloud/occ files:scan --path="ocuser01/files"
sudo -u www-data php /var/www/owncloud/occ files:scan --path="ocuser03/files"
```

![1d090daf-e969-4f0c-94bb-8ae2f773907f](https://github.com/user-attachments/assets/b74b9dc1-a5ff-4dbb-ba71-ce8dd0711687)


![965189c5-d1b3-4b29-8b3c-e55b90c61559](https://github.com/user-attachments/assets/ac8c2128-cf17-430a-be53-bb9d2db4623c)


