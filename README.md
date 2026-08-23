# 🚀 Sonatype Nexus Repository Manager 3 Deployment with Ansible

[![Ansible](https://img.shields.io/badge/Ansible-E00?style=for-the-badge&logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Sonatype Nexus](https://img.shields.io/badge/Sonatype_Nexus_3-3.84.1--01-green?style=for-the-badge&logo=sonatype&logoColor=white)](https://www.sonatype.com/products/sonatype-nexus-repository)
[![Java](https://img.shields.io/badge/Java_11-OpenJDK-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-Ready-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](https://docs.gitlab.com/ee/ci/)

An enterprise-ready **Ansible Automation Playbook** designed to streamline the end-to-end installation, system configuration, security permissioning, and service execution of **Sonatype Nexus Repository Manager 3** on remote Ubuntu/Debian Linux nodes.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture & Deployment Workflow](#-architecture--deployment-workflow)
- [Technologies & Tools](#-technologies--tools)
- [Repository Structure](#-repository-structure)
- [Prerequisites](#-prerequisites)
- [Configuration & Setup](#-configuration--setup)
- [Execution Guide](#-execution-guide)
- [Playbook Deep Dive](#-playbook-deep-dive)
- [Post-Installation & Accessing Nexus](#-post-installation--accessing-nexus)
- [GitLab CI/CD Pipeline Integration](#-gitlab-cicd-pipeline-integration)
- [Security & Production Hardening](#-security--production-hardening)
- [Troubleshooting & Verification](#-troubleshooting--verification)

---

## 💡 Overview

Managing package and artifact repositories manually across environments can lead to configuration drift, security vulnerabilities, and inconsistent setups. This project provides a fully automated, idempotent Infrastructure-as-Code (IaC) configuration using Ansible to install and configure **Sonatype Nexus 3** without manual intervention.

### Key Highlights:
- **Zero-Touch Provisioning:** Automatically provisions system dependencies, downloads official binaries, unpacks, configures system users, sets directory ownership, and initializes services.
- **Idempotency Built-In:** Uses Ansible guards (`creates:`, `stat:`, and conditions `when:`) to ensure plays execute safely without duplicating actions on re-runs.
- **Principle of Least Privilege:** Creates a dedicated non-login `nexus` system user and group to run the application daemon rather than running as `root`.
- **Health & Readiness Verification:** Includes post-startup checks that monitor the Java process and verify port `8081` listener status via `net-tools`.

---

## 🏗 Architecture & Deployment Workflow

```mermaid
flowchart TD
    subgraph ControlNode ["Ansible Control Node (or GitLab Runner)"]
        A[ansible-playbook deploy_nexus.yaml] --> B[ansible.cfg + hosts Inventory]
    end

    subgraph RemoteTarget ["Target Host (Ubuntu Server / AWS EC2)"]
        B -->|SSH with .pem key| C[1. Install Java 11 & net-tools]
        C --> D[2. Download & Unpack Nexus 3 Tarball to /opt]
        D --> E[3. Rename directory to /opt/nexus]
        E --> F[4. Create dedicated 'nexus' User & Group]
        F --> G[5. Assign ownership on /opt/nexus & /opt/sonatype-work]
        G --> H[6. Configure run_as_user='nexus' in bin/nexus]
        H --> I[7. Launch Nexus Service via /opt/nexus/bin/nexus start]
        I --> J[8. Pause 60s for JVM startup]
        J --> K[9. Verify Process (ps) & Listening Port 8081 (netstat)]
    end

    K --> L[Nexus UI Accessible at http://target-ip:8081]
```

---

## 🛠 Technologies & Tools

| Technology / Tool | Version / Scope | Purpose & Usage in Project |
| :--- | :--- | :--- |
| **[Ansible](https://www.ansible.com/)** | `>= 2.9` | Configuration Management and orchestration tool used to automate all deployment tasks. |
| **[Sonatype Nexus OSS](https://www.sonatype.com/)** | `3.84.1-01` | Universal artifact repository manager for hosting binaries, Maven, npm, Docker images, and PyPI packages. |
| **[OpenJDK Java](https://openjdk.org/)** | `Java 11 (JDK)` | Required runtime environment for Sonatype Nexus Repository Manager 3. |
| **[Ubuntu Linux](https://ubuntu.com/)** | `20.04 / 22.04 LTS` | Target Linux operating system environment hosting the service. |
| **[APT Package Manager](https://wiki.debian.org/Apt)** | Native | Linux package manager managed via Ansible's `apt` module for repository updates and tool installations. |
| **[net-tools](https://net-tools.sourceforge.io/)** | Latest | Networking diagnostic tools providing `netstat` to verify TCP port `8081` binding. |
| **[OpenSSH / Key-based Auth](https://www.openssh.com/)** | SSHv2 | Secure remote connection mechanism between Ansible control node and target host. |
| **[GitLab / GitLab CI](https://about.gitlab.com/)** | CI/CD Platform | Code hosting, version control, and automated continuous deployment pipeline. |

---

## 📂 Repository Structure

```text
13.ansible/03.nexus_deployment/
├── ansible.cfg          # Custom Ansible configuration (inventory path, host key checking)
├── hosts                # Static inventory defining target server IP, user, and SSH private key
├── deploy_nexus.yaml    # Main multi-play Ansible playbook for deploying Nexus 3
└── README.md            # Comprehensive GitLab project documentation
```

### File Details:
- **`ansible.cfg`**: Configures global defaults:
  - `host_key_checking = False` — Bypasses interactive SSH host key confirmation for automated headless runs.
  - `inventory = hosts` — Automatically points to the local inventory file without requiring the `-i` flag.
- **`hosts`**: Defines target inventory group `[nexus_server]` with connection parameters (`ansible_ssh_private_key_file`, `ansible_user`).
- **`deploy_nexus.yaml`**: The primary playbook divided into 5 logical stages (Dependencies, Extraction, Permissions, Startup, Verification).

---

## ⚙️ Prerequisites

### Control Node (Local Machine / CI Runner):
- **Ansible** installed (`ansible >= 2.9` or `ansible-core >= 2.14`):
  ```bash
  sudo apt update && sudo apt install -y ansible
  # or via pip
  pip install ansible
  ```
- **SSH Private Key** configured with proper permissions:
  ```bash
  chmod 400 ~/.ssh/frank-ssh-key.pem
  ```

### Target Node (Remote Server / EC2 Instance):
- **OS:** Ubuntu 20.04 LTS / 22.04 LTS or Debian-based Linux distribution.
- **Hardware Specs:**
  - Minimum: 4 GB RAM (8 GB+ recommended for production workloads)
  - Minimum: 2 vCPUs
  - Storage: 20 GB+ free disk space in `/opt`
- **Firewall / Security Group Rules:**
  - Inbound TCP `22` (SSH access for Ansible)
  - Inbound TCP `8081` (Sonatype Nexus Web UI & API)

---

## 🔧 Configuration & Setup

1. **Clone the Repository:**
   ```bash
   git clone <gitlab-repo-url>
   cd 13.ansible/03.nexus_deployment
   ```

2. **Update the Inventory (`hosts`):**
   Edit `hosts` to match your target server's IP address, SSH user, and private key location:
   ```ini
   [nexus_server]
   <YOUR_SERVER_PUBLIC_OR_PRIVATE_IP> ansible_ssh_private_key_file=~/.ssh/your-ssh-key.pem ansible_user=ubuntu
   ```

3. **Verify Connectivity:**
   Test that Ansible can reach the target node:
   ```bash
   ansible nexus_server -m ping
   ```
   *Expected output: `SUCCESS => {"changed": false, "ping": "pong"}`*

---

## 🚀 Execution Guide

### 1. Syntax Check
Before executing the playbook, validate the YAML syntax:
```bash
ansible-playbook --syntax-check deploy_nexus.yaml
```

### 2. Run the Playbook
Execute the full deployment playbook:
```bash
ansible-playbook deploy_nexus.yaml
```

### 3. Verbose Execution (Optional for Debugging)
To see detailed task execution logs:
```bash
ansible-playbook deploy_nexus.yaml -vv
```

---

## 🔍 Playbook Deep Dive

The `deploy_nexus.yaml` playbook executes 5 distinct plays in sequence:

```text
┌─────────────────────────────────────────────────────────────┐
│ Play 1: Install Java 11 and net-tools                       │
│  - Update APT repository & cache (cache_valid_time: 3600)   │
│  - Install openjdk-11-jdk                                   │
│  - Install net-tools (provides netstat)                     │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ Play 2: Download and Unpack Nexus                           │
│  - Ensure curl is present                                   │
│  - Download Nexus 3.84.1 tarball to /opt/nexus.tar.gz       │
│  - Extract archive to /opt/ (remote_src: yes)               │
│  - Rename extracted directory (nexus-3.x) to /opt/nexus      │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ Play 3: Create Nexus User and Set Permissions               │
│  - Create system group 'nexus'                              │
│  - Create system user 'nexus' (home: /opt/nexus, no login)  │
│  - Recursively chown /opt/nexus to nexus:nexus              │
│  - Recursively chown /opt/sonatype-work to nexus:nexus      │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ Play 4: Configure and Start Nexus Daemon                    │
│  - Update run_as_user="nexus" in /opt/nexus/bin/nexus       │
│  - Execute /opt/nexus/bin/nexus start                       │
│  - Guard with creates: /opt/sonatype-work/.../nexus.log     │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ Play 5: Verification & Health Check                         │
│  - ps aux | grep nexus (verify process state)               │
│  - pause: 1 minute (allow Java JVM initialization)          │
│  - netstat -lnpt (confirm TCP 8081 listening state)         │
└─────────────────────────────────────────────────────────────┘
```

### Ansible Modules Employed:

| Module | Purpose | Key Parameters Used |
| :--- | :--- | :--- |
| `apt` | Package management | `update_cache=yes`, `cache_valid_time=3600`, `force_apt_get=yes` |
| `shell` / `command` | Binary execution & file movements | `creates=...`, `curl -fsSL`, `mv`, `netstat -lnpt` |
| `find` | Locate dynamic downloaded paths & extracted directories | `paths=/opt`, `patterns=nexus-*`, `file_type=directory` |
| `stat` | Filesystem state discovery | `path=/opt/nexus`, `register=stat_result` |
| `unarchive` | Unpack tar.gz archive directly on remote node | `src=...`, `dest=/opt/`, `remote_src=yes` |
| `group` / `user` | System user and security isolation | `name=nexus`, `shell=/bin/bash`, `create_home=no` |
| `file` | Recursive permission and ownership enforcement | `owner=nexus`, `group=nexus`, `recurse=yes` |
| `lineinfile` | In-place configuration file edits | `path=/opt/nexus/bin/nexus`, `regexp=^run_as_user`, `line=run_as_user="nexus"` |
| `pause` | Graceful wait for JVM warm-up | `minutes=1` |
| `debug` | Print stdout and diagnostic data to Ansible console | `var=app_status.stdout_lines` |

---

## 🌐 Post-Installation & Accessing Nexus

### 1. Access the Web Interface
Once the playbook completes successfully, open your web browser and navigate to:
```text
http://<YOUR_SERVER_IP>:8081
```

### 2. Retrieve the Initial Admin Password
Sonatype Nexus generates an initial random password during the first boot. Retrieve it by connecting to the target server or running an ad-hoc Ansible command:

```bash
# Via SSH:
ssh -i ~/.ssh/your-key.pem ubuntu@<YOUR_SERVER_IP> "sudo cat /opt/sonatype-work/nexus3/admin.password"

# Or via Ansible Ad-Hoc command:
ansible nexus_server -b -m command -a "cat /opt/sonatype-work/nexus3/admin.password"
```

### 3. Complete First-Time Setup Wizard:
1. Click **Sign In** in the top right corner.
2. Username: `admin`
3. Password: `<retrieved-admin-password>`
4. Follow the setup wizard to set a new custom password and configure anonymous access settings according to your organization's security policy.

---

## 🦊 GitLab CI/CD Pipeline Integration

To automate this deployment using **GitLab CI/CD**, add the following `.gitlab-ci.yml` to your repository:

```yaml
stages:
  - lint
  - deploy

variables:
  ANSIBLE_HOST_KEY_CHECKING: "False"

# Lint and validate syntax
ansible-lint:
  stage: lint
  image: cytopia/ansible-lint:latest
  script:
    - ansible-playbook --syntax-check 13.ansible/03.nexus_deployment/deploy_nexus.yaml
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Automated Deployment
deploy-nexus:
  stage: deploy
  image: alpine/ansible:latest
  before_script:
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - echo "$ANSIBLE_VAULT_PASSWORD" > ~/.vault_pass.txt || true
  script:
    - cd 13.ansible/03.nexus_deployment
    - sed -i "s/35.158.26.21/$TARGET_SERVER_IP/g" hosts
    - sed -i "s|~/.ssh/frank-ssh-key.pem|~/.ssh/id_rsa|g" hosts
    - ansible-playbook deploy_nexus.yaml
  environment:
    name: production
    url: http://$TARGET_SERVER_IP:8081
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

> **Note:** Configure `SSH_PRIVATE_KEY` and `TARGET_SERVER_IP` under **Settings > CI/CD > Variables** in your GitLab repository.

---

## 🔒 Security & Production Hardening

For enterprise production deployments, consider implementing the following best practices:

1. **Systemd Service Unit:**
   Wrap the Nexus service into a `systemd` unit (`/etc/systemd/system/nexus.service`) to ensure automatic restarts on server reboot and crash recovery.
2. **Reverse Proxy with TLS/SSL:**
   Place an Nginx or HAProxy reverse proxy in front of Nexus to terminate SSL/TLS (HTTPS on port 443) and manage custom domain names.
3. **Ansible Vault for Credentials:**
   Encrypt SSH private keys, vault passwords, and sensitive inventory parameters using `ansible-vault`:
   ```bash
   ansible-vault encrypt hosts
   ```
4. **Firewall (UFW / Security Groups):**
   Restrict port `8081` access to your internal VPC, VPN, or corporate CIDR blocks rather than exposing it publicly to `0.0.0.0/0`.
5. **Dedicated Volume for Data:**
   Mount an external dedicated disk volume (e.g. AWS EBS) to `/opt/sonatype-work` to decouple application binaries from persistent repository storage and simplify snapshots/backups.

---

## 🩺 Troubleshooting & Verification

### 1. Nexus Service Fails to Start
- **Symptom:** `ps aux | grep nexus` returns no active Java process.
- **Troubleshooting:**
  Check the Nexus runtime log:
  ```bash
  sudo tail -n 100 /opt/sonatype-work/nexus3/log/nexus.log
  ```
  Check JVM memory allocation in `/opt/nexus/bin/nexus.vmoptions`. If the server has less than 4GB RAM, adjust `-Xms` and `-Xmx` values.

### 2. Port 8081 Not Listening
- **Symptom:** `netstat -lnpt` does not show `:8081` listening after 1 minute.
- **Cause:** Nexus JVM initialization can take between 60 to 120 seconds on smaller instances.
- **Solution:** Re-check port binding after waiting an additional minute:
  ```bash
  netstat -lnpt | grep 8081
  ```

### 3. File Ownership Issues
- If Nexus fails with `java.io.FileNotFoundException` or permission denied errors:
  ```bash
  sudo chown -R nexus:nexus /opt/nexus /opt/sonatype-work
  ```

---

## 👥 Authors & Maintainers

- **DevOps Team**
- **Project:** Automated Infrastructure & DevOps Ansible Repository

---

## 📄 License

This project is licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). Sonatype Nexus OSS is distributed under the Eclipse Public License.
