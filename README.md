# AWS Multi-Tier Infrastructure Automation with Ansible

Automates provisioning, configuration, and deployment of a 3-tier app
(Load Balancer -> App Servers -> PostgreSQL DB) on AWS EC2, across
dev / staging / prod environments.

## Features
- **Dynamic inventory** via the `aws_ec2` plugin (tag-based grouping)
- **Role-based structure** (common, nginx_lb, app_server, postgres_db, monitoring)
- **Ansible Vault** for secrets (DB passwords, API keys)
- **Zero-downtime rolling deployments** (`serial`, health checks, LB drain/re-add)
- **Patch management** with `block/rescue/always` rollback safety
- **Molecule** role testing + **ansible-lint** in CI
- **GitHub Actions** CI pipeline

## Prerequisites

```bash
pip install ansible boto3 botocore ansible-lint --break-system-packages
ansible-galaxy collection install amazon.aws community.general
```

Configure AWS credentials (any of these work):
```bash
aws configure
# or
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=xxx
export AWS_DEFAULT_REGION=us-east-1
```

## EC2 tagging convention (required for dynamic inventory)

Tag your EC2 instances like this so the inventory plugin can group them:

| Tag Key       | Example Value |
|---------------|---------------|
| `Environment` | `dev` / `staging` / `prod` |
| `Role`        | `web` / `app` / `db` |

## Verify dynamic inventory

```bash
ansible-inventory -i inventories/dev/aws_ec2.yml --graph
```

## Run a full site configuration (dry run first!)

```bash
ansible-playbook -i inventories/dev/aws_ec2.yml playbooks/site.yml --check --diff
ansible-playbook -i inventories/dev/aws_ec2.yml playbooks/site.yml --ask-vault-pass
```

## Deploy app (zero-downtime rolling)

```bash
ansible-playbook -i inventories/dev/aws_ec2.yml playbooks/deploy_app.yml \
  --ask-vault-pass -e "app_version=v1.4.2"
```

## Patch servers safely

```bash
ansible-playbook -i inventories/dev/aws_ec2.yml playbooks/patch_servers.yml
```

## DB backup

```bash
ansible-playbook -i inventories/dev/aws_ec2.yml playbooks/db_backup.yml --ask-vault-pass
```

## Secrets (Ansible Vault)

```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
```

## Testing a role with Molecule (Docker driver)

```bash
cd roles/nginx_lb
molecule test
```

## Project layout

```
inventories/<env>/aws_ec2.yml   # dynamic inventory per environment
group_vars/                     # variables per group (all/webservers/dbservers/appservers)
roles/                          # common, nginx_lb, app_server, postgres_db, monitoring
playbooks/                      # site.yml, deploy_app.yml, patch_servers.yml, db_backup.yml
.github/workflows/               # CI pipeline (lint + molecule)
```
