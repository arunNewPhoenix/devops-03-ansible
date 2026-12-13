# DevOps Project 03 — Ansible Configuration Management

## Overview

A small, production-oriented Ansible project demonstrating
Linux configuration management, reusable roles, Jinja2
templates, handlers, and idempotent deployments.

## Technology Stack

- Ubuntu 24.04
- Ansible Core 2.16.3
- Nginx 1.24
- YAML
- Jinja2

## Project Structure

```text
devops-03-ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       └── local.yml
├── playbooks/
│   ├── system-info.yml
│   ├── install-nginx.yml
│   ├── configure-nginx.yml
│   └── deploy-nginx-role.yml
├── roles/
│   └── nginx/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── orders-api.conf.j2
└── README.md

## AWS EC2 Remote Configuration Management

Configured and managed an Ubuntu 24.04 AWS EC2 instance using Ansible over SSH.

### Implementation
- Provisioned an EC2 instance using Ubuntu Server 24.04 LTS.
- Configured SSH key-based authentication.
- Added the EC2 host to the Ansible inventory.
- Verified remote connectivity and system facts.
- Installed and started Nginx using Ansible.
- Reused the existing Nginx role and Jinja2 template.
- Configured a custom Nginx virtual host on port 8080.
- Added an HTTP health endpoint.
- Validated configuration and reloaded Nginx using an Ansible handler.

### Verification
- Ansible connectivity: Successful
- Nginx installation: Successful
- Application endpoint: Verified
- Health endpoint: Verified
- Idempotency: Second playbook execution returned `changed=0`.
- Failed tasks: 0

### Technologies
Ansible, AWS EC2, Ubuntu 24.04, SSH, Nginx, YAML, Jinja2.
