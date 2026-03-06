# khodex-ansible

A curated collection of secure, Docker-based Ansible roles for self-hosting everything you need. Deploy a full suite of productive, fun, and privacy-respecting tools on your own infrastructure with a single command.

Inspired by [MDAD (Matrix Docker Ansible Deploy)](https://github.com/spantaleev/matrix-docker-ansible-deploy) — but for your entire homelab.

## What's Included

### Core Infrastructure
- **Traefik v3** — Reverse proxy with automatic Let's Encrypt TLS
- **Authelia** — Single sign-on portal with TOTP two-factor authentication
- **CrowdSec** — Collaborative intrusion detection with Traefik bouncer
- **Portainer** — Docker management web UI
- **Security Hardening** — SSH lockdown, UFW firewall, fail2ban, kernel hardening, auto-updates

### Communication
- **Matrix Synapse + Element** — Decentralized, end-to-end encrypted messaging
- **Vaultwarden** — Bitwarden-compatible password manager

### Productivity
- **Nextcloud** — File sync, calendar, contacts, collaborative editing
- **Gitea** — Lightweight self-hosted Git with issue tracking
- **Wiki.js** — Beautiful wiki with markdown, rich editor, and full-text search
- **Uptime Kuma** — Monitoring dashboard for all your services

### Media & Tools
- **Jellyfin** — Stream your movies, TV shows, and music
- **Immich** — Google Photos replacement with machine learning
- **Stirling PDF** — All-in-one PDF toolkit (merge, split, convert, OCR)

### Network Security
- **WireGuard** — Fast, modern VPN tunnel
- **Pi-hole** — Network-wide ad and tracker blocking

## Architecture

```
Internet → Traefik (TLS) → Authelia (SSO/2FA) → Services
                ↑
            CrowdSec (IDS)

All services run as Docker containers on a shared "khodex" network.
Traefik handles routing, TLS termination, and security headers.
Authelia protects dashboards with SSO and two-factor authentication.
CrowdSec monitors logs and blocks malicious IPs.
```

## Quick Start

### Prerequisites
- Ubuntu 22.04+ or Debian 12+ target server(s)
- Ansible 2.14+ on your control machine
- SSH key access to target server(s)

### 1. Clone and install dependencies
```bash
git clone https://github.com/zerokaine/khodex-ansible.git
cd khodex-ansible
ansible-galaxy collection install -r requirements.yml
```

### 2. Configure your inventory
```bash
# Set your server IP(s)
vim inventories/production/hosts

# Set your domain and preferences
vim inventories/production/group_vars/all.yml
```

### 3. Create secrets vault
```bash
ansible-vault create inventories/production/group_vars/vault.yml
```

Add your secrets (passwords, API keys):
```yaml
vault_matrix_synapse_db_password: "your-secure-password"
vault_nextcloud_admin_password: "your-secure-password"
vault_nextcloud_db_password: "your-secure-password"
vault_nextcloud_redis_password: "your-secure-password"
vault_vaultwarden_admin_token: "your-secure-token"
vault_gitea_db_password: "your-secure-password"
vault_gitea_secret_key: "your-secure-key"
vault_wikijs_db_password: "your-secure-password"
vault_immich_db_password: "your-secure-password"
vault_pihole_password: "your-secure-password"
vault_authelia_jwt_secret: "your-secure-secret"
vault_authelia_session_secret: "your-secure-secret"
vault_authelia_storage_encryption_key: "your-secure-key"
vault_crowdsec_bouncer_key: "your-secure-key"
```

### 4. Deploy

```bash
# Dry run first (always!)
ansible-playbook -i inventories/production/hosts playbooks/site.yml --check --diff

# Deploy everything
ansible-playbook -i inventories/production/hosts playbooks/site.yml --ask-vault-pass

# Or deploy specific service groups
ansible-playbook -i inventories/production/hosts playbooks/infrastructure.yml
ansible-playbook -i inventories/production/hosts playbooks/communication.yml
ansible-playbook -i inventories/production/hosts playbooks/productivity.yml
ansible-playbook -i inventories/production/hosts playbooks/media.yml
ansible-playbook -i inventories/production/hosts playbooks/network.yml

# Or deploy individual services with tags
ansible-playbook -i inventories/production/hosts playbooks/site.yml --tags "gitea,nextcloud"
```

## Single Server vs Multi-Server

**Single server**: Put the same host in every group in your inventory file. All services will deploy to one machine.

**Multi-server**: Distribute host groups across different servers for better isolation and performance.

## Adding a New Service

1. Create a role: `mkdir -p roles/myapp/{tasks,handlers,templates,defaults,meta}`
2. Add `defaults/main.yml` with `myapp_version`, `myapp_domain`, `docker_network_name`
3. Create `templates/docker-compose.yml.j2` with Traefik labels and khodex network
4. Add tasks to create dirs, deploy template, start containers
5. Add handler for restarts via `community.docker.docker_compose_v2`
6. Declare dependencies in `meta/main.yml`
7. Add the role to the appropriate playbook

## Security Model

- **TLS everywhere** — Traefik auto-provisions Let's Encrypt certificates
- **SSO + 2FA** — Authelia protects all dashboards with TOTP
- **No exposed ports** — Services only accessible through Traefik (except DNS/VPN)
- **Container isolation** — `no-new-privileges`, unprivileged containers where possible
- **Intrusion detection** — CrowdSec monitors and blocks malicious activity
- **OS hardening** — SSH lockdown, firewall, fail2ban, kernel sysctl tuning
- **Secrets management** — All credentials stored in Ansible Vault

## License

MIT
