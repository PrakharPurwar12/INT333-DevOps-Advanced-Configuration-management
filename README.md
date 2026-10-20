# 🔧 INT333 - DevOps Advanced Configuration Management

This repository contains my practical work and hands-on learning for **INT333: DevOps Advanced Configuration**, covering **Puppet**, **Nagios**, **Terraform**, and **Ansible** for configuration management, monitoring, automation, and infrastructure provisioning on **AWS**.

---

## 📚 Practicals

### 1️⃣ Puppet Master-Agent Setup & Certificate Signing
📄 [Puppet Practical 1](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Puppet%20practical%201.pdf)

Sets up the foundational Puppet infrastructure on AWS:
- Provisioning EC2 instances for Puppet **Master** and **Agent**
- Installing Puppet Server and Puppet Agent packages
- Configuring the agent to point to the master
- Generating and submitting the agent's SSL certificate signing request (CSR)
- Signing the certificate on the master (`puppet cert sign`)
- Verifying successful Master–Agent communication

**Tools:** Puppet, AWS


---

### 2️⃣ Creating and Applying Puppet Manifests
📄 [Puppet Practical 2](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Puppet%20Practical%202.pdf)

Builds on the Master-Agent setup by writing and applying Puppet manifest (`.pp`) files:
- Writing resource declarations (files, directories, packages, services) directly in manifests
- Applying manifests from the Puppet Master to the Agent node
- Understanding the Puppet catalog compilation and application process
- Verifying resource state changes on the agent node

**Tools:** Puppet, AWS

---

### 3️⃣ Implementation of Puppet Classes for Reusable Configuration Management
📄 [Puppet Practical 3](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Puppet%20Practical%203.pdf)

Refactors raw manifest logic into a reusable **Puppet class** to demonstrate scalable configuration management:
- **Problem:** Managing an `myapp` application directory setup directly inside `site.pp` becomes hard to maintain as infrastructure grows
- **Solution:** Encapsulate all related resources into a custom class `myapp`
- Class defines:
  - `/home/Man` directory
  - `/home/Man/myapp` directory (dependent on the parent directory)
  - `/home/Man/myapp/config.txt` file with managed content
- Uses `require` metaparameters to enforce correct resource ordering (directories before file)
- Class is invoked from `site.pp` using `include myapp`
- Verified using `puppet agent --test` on the agent, confirming the catalog applies successfully and the config file content is managed by Puppet

**Tools:** Puppet, AWS

---

### 4️⃣ Implementation of Puppet Modules
📄 [Puppet Practical 4](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Puppet%20Practical%204.pdf)

Converts the standalone `myapp` class from Practical 3 into a proper, reusable **Puppet Module**, so the same configuration can be shared across multiple servers and environments:
- **Problem:** The `myapp` class lives directly in `site.pp`/`myapp.pp`, limiting reuse across environments
- **Solution:** Restructure it into the standard Puppet module layout
- Creates module directory: `production/modules/myapp/manifests/`
- Moves the class definition into `modules/myapp/manifests/init.pp` (the module's entry point)
- `site.pp` continues to invoke it simply via `include myapp`
- Module manages the same resources as before:
  - `/home/Man` directory
  - `/home/Man/myapp` directory
  - `/home/Man/myapp/config.txt` with managed content
- Verified using `puppet agent --test` on the agent — catalog compiles and applies successfully from the module path, confirming the file and directory structure and config content are correctly managed
- Final structure follows Puppet's standard module convention:
  ```
  /etc/puppetlabs/code/environments/production/
  ├── manifests/
  │   └── site.pp
  └── modules/
      └── myapp/
          └── manifests/
              └── init.pp
  ```

**Tools:** Puppet, AWS

---

### 5️⃣ Deploying a Web Server with Puppet (Assessment — Set A)
📄 [prakhar12323770SetA](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/prakhar12323770SetA.pdf)

Assessment task that uses Puppet to install, configure, and manage a live **Apache2 web server**, serving a custom personalized page:
- **`package['apache2']`** — ensures Apache2 is installed
- **`service['apache2']`** — ensures the service is running and enabled on boot
- **`file['/var/www/site_770']`** — creates a dedicated site directory, dependent on the Apache2 package
- **`file['/var/www/site_770/index.html']`** — creates a custom `index.html` with defined `mode`, `owner`, and `group` (`www-data`), containing personalized content (name and registration number)
- Manifest applied from the Master and verified on the Agent via `puppet agent --test`, confirming Apache2 starts successfully and the page is served correctly
- Content later **updated** (name, reg. no. and faculty name added) directly in `site.pp` and re-applied, demonstrating Puppet's idempotent re-convergence — the running agent picks up and applies only the changed resource (`index.html` content) without disrupting the rest of the catalog

**Tools:** Puppet, AWS

---

### 6️⃣ Nagios Core Deployment, Service Monitoring, Custom Plugins & Email Alerting
📄 [Nagios Part 1](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Nagios-Part-1.pdf)

Sets up end-to-end infrastructure monitoring with **Nagios Core 4.5.10** on Ubuntu/AWS EC2:
- **Nagios Core & Apache2 Setup:** Compiles and installs Nagios Core from source (`./configure --with-httpd-conf=/etc/apache2/sites-enabled`, `make all`, `install-init`, `install-commandmode`, `install-config`, `install-webconf`), configures `nagiosadmin` basic auth (`htpasswd`) and `nagios-vhost.conf`, and validates configuration with `nagios -v`
- **Service Monitoring, State Transitions & Email Alerts:** Installs `nagios-plugins-2.5`, tests `SOFT`/`HARD` state transitions (`max_check_attempts 3`) via `check_dummy` (`State Transition Test`), and configures **Postfix** with **Amazon SES** SMTP relay (`[email-smtp.ap-south-1.amazonaws.com]:587`, SASL + TLS) along with `contacts.cfg` and `commands.cfg` (`notify-host-by-email`, `notify-service-by-email`)
- **Custom Plugin & Nginx HTTP Check:** Implements a custom Bash process-check plugin (`/usr/local/nagios/libexec/vishnus_app`) and Nginx HTTP endpoint monitoring (`check_nginx_http` on `http://localhost:8080`), verifying live `PROBLEM` and `RECOVERY` email alerts

**Tools:** Nagios Core, Apache2, Postfix, Amazon SES, Bash, AWS

---

### 7️⃣ Advanced Custom Nagios Plugins (Python & Bash) with Thresholds & `$ARG$` Integration
📄 [Nagios Part 2](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/Nagios-Part-2.pdf)

Builds production-style custom Nagios monitoring plugins with configurable thresholds and Amazon SES email notifications:
- **Python HTTP Monitoring Plugin (`check_nginx_http.py`):** Uses `requests` to validate HTTP 200 responses and response-time thresholds (`WARNING` / `CRITICAL`), returning standard Nagios exit codes (`0`, `1`, `2`)
- **Bash Disk Usage Plugin (`check_disk_usage`):** Parses `df -P` for target filesystems with dynamic warning and critical thresholds (`exit 0/1/2/3`)
- **Python `systemd` Service Check (`check_service.py`):** Monitors `nginx` via `systemctl is-active`, handling `active`, `inactive`, `failed`, `activating`, and `unknown` states and triggering `PROBLEM`/`RECOVERY` alerts
- **Bash Load Average Plugin (`check_load_simple`):** Parses `-w` and `-c` flags using `getopts` against `/proc/loadavg` with Nagios `$ARG$` macro integration (`check_load_simple!-w!0.01!-c!0.02`), verified under simulated load

**Tools:** Nagios Core, Python (`requests`, `subprocess`), Bash, Postfix, Amazon SES, AWS

---

### 8️⃣ Terraform Fundamentals, AWS EC2 Provisioning & Parameterized Infrastructure
📄 [Terraform Part 1](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/terraform-part-1.pdf)

Covers Terraform state lifecycle management and declarative AWS EC2 provisioning:
- **Local Resource Lifecycle & State:** Installs Terraform `v1.16.3` on Windows and walks through `terraform init`, `plan`, `apply`, `terraform.tfstate` inspection, and `destroy` using the `hashicorp/local` (`local_file`) provider
- **AWS EC2 Provisioning:** Configures AWS CLI v2 (`aws login`, `aws sts get-caller-identity` via STS) with IAM user `tf-admin`, `providers.tf` (`hashicorp/aws` in `ap-south-1`), `data.tf` (`aws_ami` for Ubuntu 22.04 Jammy), and `main.tf` (`aws_instance` `t3.micro`)
- **Parameterized Multi-File Infrastructure:** Organizes `versions.tf`, `providers.tf`, `variables.tf`, `terraform.tfvars`, `locals.tf`, `data.tf`, `security.tf`, `main.tf`, and `outputs.tf` to provision an `aws_key_pair`, SSH `aws_security_group`, and tagged `aws_instance`, verified via `terraform validate`, outputs, and SSH

**Tools:** Terraform, AWS CLI, AWS EC2, IAM, STS

---

### 9️⃣ Production-Grade Multi-AZ AWS VPC Networking with Terraform
📄 [Terraform Part 2](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/terraform-part-2.pdf)

Provisions a custom multi-AZ AWS VPC network architecture from scratch using Terraform (`terraform-vpc-production`):
- **Multi-AZ VPC & Subnets:** Creates `aws_vpc` (`10.0.0.0/16` with DNS resolution and DNS hostnames enabled) with 2 public subnets (`10.0.1.0/24`, `10.0.2.0/24`) and 2 private subnets (`10.0.5.0/24`, `10.0.6.0/24`) across `ap-south-1a` and `ap-south-1b`
- **Internet Gateway & Route Tables:** Configures `aws_internet_gateway`, separate public (`0.0.0.0/0` → IGW) and private `aws_route_table` resources, and `aws_route_table_association` for all four subnets
- **Secure Compute & Outputs:** Deploys `aws_key_pair`, a least-privilege `aws_security_group` allowing SSH (port 22) only from the operator's IP (`/32`), and an Ubuntu 22.04 EC2 instance in the public subnet, verified via `terraform output`, AWS Console VPC Resource Map, and SSH

**Tools:** Terraform, AWS VPC, AWS EC2, AWS CLI

---

### 🔟 Ansible Control Node Setup, SSH Key Auth, Inventory & Ad-Hoc Commands
📄 [Ansible Part 1](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/ansible-part-1.pdf)

Establishes an Ansible control node and manages a remote Ubuntu EC2 instance:
- **Control Node Setup:** Installs `uv`, Python `3.12.15`, and `ansible` (`ansible-core 2.21.5`) inside a `.venv` virtual environment on Ubuntu 22.04, configuring `ansible.cfg` and `inventory.ini`
- **SSH Key-Based Authentication:** Generates an `ed25519` key pair (`ansible_lab_key`), deploys the public key to `managed-node1`, and manages passphrases with `ssh-agent`
- **Ad-Hoc Commands, Facts & Privilege Escalation:** Executes `ansible.builtin.ping` and `ansible.builtin.command` (`hostname`, `uptime`), gathers/filters system facts (`ansible.builtin.setup` with `filter=ansible_distribution`), and runs privileged commands with `-b` (`become`)

**Tools:** Ansible, Python (`uv`), SSH, AWS EC2

---

### 1️⃣1️⃣ Ansible Playbooks: Idempotency, Nginx Handlers, File/User Management & Error Handling
📄 [Ansible Part 2](https://github.com/PrakharPurwar12/INT333-DevOps-Advanced-Configuration-management/blob/main/ansible-part-2.pdf)

Implements production Ansible playbook patterns against `managed-node1`:
- **Playbook Fundamentals & Jinja2:** Uses `first_playbook.yml` (`ping`, `command` with `changed_when: false`, and `debug` with `{{ inventory_hostname }}`)
- **Idempotency & Drift Enforcement:** Demonstrates `changed=0` on repeated runs of `file_state_playbook.yml` (`ansible.builtin.copy`) and automatic remediation after manual file edits
- **Nginx Deployment & Handlers:** Installs and enables Nginx (`package_service_playbook.yml`) and uses `handler_playbook.yml` (`notify: reload-nginx`) to manage `/var/www/html/index.html` and reload Nginx on change or drift
- **File, User & Error Management:** Manages directories/files (`file_management_playbook.yml`), groups/users (`user_management_playbook.yml` creating group `vishteam` and user `Vishnu`), and structured error handling (`error_handling_playbook.yml` using `block` / `rescue` / `always` with `/bin/false`, reporting `rescued=1`, `failed=0`)

**Tools:** Ansible, YAML, Jinja2, Nginx, AWS EC2

---

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| ![Puppet](https://img.shields.io/badge/Puppet-FFAE1A?style=flat&logo=puppet&logoColor=black) | Configuration Management & Automation |
| ![Nagios](https://img.shields.io/badge/Nagios-000000?style=flat&logo=nagios&logoColor=white) | Infrastructure & Service Monitoring |
| ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white) | Infrastructure as Code (IaC) |
| ![Ansible](https://img.shields.io/badge/Ansible-black?style=flat&logo=ansible) | Automation & Configuration Management |
| ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white) | Cloud Infrastructure |

---

## 📌 Course Information

**Course Code:** INT333  
**Course:** DevOps Advanced Configuration

> 🚧 More practicals, configurations, and implementations will be added as the course progresses.

---

## 👤 Author

**Prakhar Purwar**
