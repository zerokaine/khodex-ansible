# CLAUDE.md — khodex-ansible

## Project Overview

**khodex-ansible** is a curated collection of secure, Docker-based Ansible deployment roles for self-hosting. Inspired by projects like MDAD (Matrix Docker Ansible Deploy), it provides a single repository to deploy a full suite of productive, fun, and security-focused tools on your own infrastructure.

All services run behind Traefik with automatic TLS, are protected by Authelia SSO, and are monitored by CrowdSec — secure by default.

## Services Included

### Core Infrastructure
| Role | Service | Description |
|------|---------|-------------|
| `docker` | Docker CE | Container runtime with secure daemon defaults |
| `traefik` | Traefik v3 | Reverse proxy with auto-TLS and security headers |
| `authelia` | Authelia | Single sign-on with TOTP two-factor auth |
| `security_hardening` | OS Hardening | SSH, UFW, fail2ban, kernel sysctl, auto-updates |
| `crowdsec` | CrowdSec | Collaborative intrusion detection + Traefik bouncer |
| `portainer` | Portainer CE | Docker management web UI |

### Communication & Collaboration
| Role | Service | Description |
|------|---------|-------------|
| `matrix_synapse` | Matrix Synapse + Element | Decentralized encrypted messaging |
| `nextcloud` | Nextcloud | File sync, calendar, contacts, office |
| `vaultwarden` | Vaultwarden | Bitwarden-compatible password manager |

### Productivity
| Role | Service | Description |
|------|---------|-------------|
| `gitea` | Gitea | Lightweight self-hosted Git service |
| `wikijs` | Wiki.js | Modern wiki with markdown and rich editor |
| `uptime_kuma` | Uptime Kuma | Service uptime monitoring dashboard |

### Media & Tools
| Role | Service | Description |
|------|---------|-------------|
| `jellyfin` | Jellyfin | Media streaming (movies, TV, music) |
| `immich` | Immich | Google Photos replacement with ML |
| `stirling_pdf` | Stirling PDF | All-in-one PDF toolkit |

### Network Security
| Role | Service | Description |
|------|---------|-------------|
| `wireguard` | WireGuard | Fast, modern VPN |
| `pihole` | Pi-hole | Network-wide ad and tracker blocking |

## Repository Structure

```
khodex-ansible/
├── ansible.cfg                  # Ansible configuration
├── requirements.yml             # Collection dependencies
├── .ansible-lint                # Linter config
├── .yamllint                    # YAML linter config
├── inventories/
│   ├── production/
│   │   ├── hosts                # Production inventory
│   │   └── group_vars/all.yml   # Global vars (domains, users)
│   └── staging/
│       └── hosts                # Staging inventory
├── playbooks/
│   ├── site.yml                 # Full stack deployment
│   ├── infrastructure.yml       # Core infra only
│   ├── communication.yml        # Matrix, Vaultwarden
│   ├── productivity.yml         # Nextcloud, Gitea, Wiki.js, Uptime Kuma
│   ├── media.yml                # Jellyfin, Immich, Stirling PDF
│   └── network.yml              # Pi-hole, WireGuard
└── roles/
    ├── docker/                  # Docker CE install & config
    ├── traefik/                 # Reverse proxy + TLS
    ├── authelia/                # SSO + 2FA
    ├── security_hardening/      # OS-level hardening
    ├── crowdsec/                # Intrusion detection
    ├── portainer/               # Docker management UI
    ├── matrix_synapse/          # Matrix + Element
    ├── nextcloud/               # Cloud storage
    ├── vaultwarden/             # Password manager
    ├── gitea/                   # Git hosting
    ├── wikijs/                  # Wiki
    ├── uptime_kuma/             # Monitoring
    ├── jellyfin/                # Media server
    ├── immich/                  # Photo management
    ├── stirling_pdf/            # PDF tools
    ├── wireguard/               # VPN
    └── pihole/                  # DNS ad-blocking
```

## Quick Start

```bash
# 1. Install dependencies
ansible-galaxy collection install -r requirements.yml

# 2. Edit inventory
vim inventories/production/hosts              # Set your server IPs
vim inventories/production/group_vars/all.yml  # Set your base domain

# 3. Create vault for secrets
ansible-vault create inventories/production/group_vars/vault.yml

# 4. Dry run first
ansible-playbook -i inventories/production/hosts playbooks/site.yml --check --diff

# 5. Deploy
ansible-playbook -i inventories/production/hosts playbooks/site.yml
```

## Development Conventions

### Ansible Style
- Use YAML syntax for all files (`.yml` extension)
- Use `name:` on every task — clear, imperative descriptions
- Use fully qualified collection names (FQCNs): `ansible.builtin.apt` not `apt`
- Use `become: true` only where privilege escalation is needed
- Secrets go in Ansible Vault — never commit plaintext credentials
- All vault variable references use the `vault_` prefix pattern

### Variable Naming
- `snake_case` for all variable names
- Prefix role variables with the role name (e.g., `gitea_domain`, `jellyfin_version`)
- `defaults/main.yml` for user-overridable variables; `vars/main.yml` for internal constants

### Docker Conventions
- All services share the `khodex` Docker network
- All containers use `security_opt: no-new-privileges:true`
- All containers use `restart: unless-stopped`
- Traefik labels control routing — services are not exposed directly
- Database passwords and secrets reference `vault_*` variables

### Role Structure
- Each role is self-contained with `tasks/`, `handlers/`, `templates/`, `defaults/`, `meta/`
- `meta/main.yml` declares dependencies (typically `docker` and `traefik`)
- Docker Compose templates live in `templates/docker-compose.yml.j2`
- Handlers manage restarts via `community.docker.docker_compose_v2`

### Idempotency
- All tasks must be idempotent
- Avoid `shell`/`command` when a dedicated module exists
- When `shell`/`command` is necessary, use `creates`, `removes`, or `changed_when`

## Commands

```bash
# Deploy everything
ansible-playbook -i inventories/production/hosts playbooks/site.yml

# Deploy only specific services using tags
ansible-playbook -i inventories/production/hosts playbooks/site.yml --tags "gitea,nextcloud"

# Deploy to specific hosts
ansible-playbook -i inventories/production/hosts playbooks/site.yml --limit proxy

# Syntax check
ansible-playbook playbooks/site.yml --syntax-check

# Lint
ansible-lint
yamllint .

# Vault operations
ansible-vault create inventories/production/group_vars/vault.yml
ansible-vault edit inventories/production/group_vars/vault.yml

# Install dependencies
ansible-galaxy collection install -r requirements.yml
```

## Key Guidelines for AI Assistants

1. **Never commit secrets** — passwords, API keys, tokens must use Ansible Vault (`vault_*` prefix)
2. **Always dry-run first** — use `--check --diff` before applying changes
3. **Lint before committing** — run `ansible-lint` and `yamllint`
4. **Respect inventory boundaries** — never run production playbooks without user confirmation
5. **Preserve idempotency** — every task must be safe to run repeatedly
6. **Use handlers for restarts** — never restart services directly in tasks
7. **Tag tasks** — use tags for selective execution
8. **Declare dependencies** — document role deps in `meta/main.yml`
9. **Follow the Docker pattern** — new services get a role with docker-compose template, traefik labels, khodex network, and vault-referenced secrets
10. **Keep services isolated** — each role manages its own containers, volumes, and config
