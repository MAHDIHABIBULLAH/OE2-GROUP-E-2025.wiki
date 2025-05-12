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

> 📌 **Due Date:** 7th May, 2025  
> **Priority:** High  
> **Lab Reference:** Lab 10.2 – MS Teams
