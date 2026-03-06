# CLAUDE.md — khodex-ansible

## Project Overview

This is an Ansible automation project (`khodex-ansible`). It is used for infrastructure provisioning, configuration management, and deployment automation.

## Repository Structure

This project follows the standard Ansible directory layout:

```
khodex-ansible/
├── inventories/          # Inventory files (hosts, group vars, host vars)
│   ├── production/
│   └── staging/
├── roles/                # Reusable Ansible roles
│   └── <role_name>/
│       ├── tasks/
│       ├── handlers/
│       ├── templates/
│       ├── files/
│       ├── vars/
│       ├── defaults/
│       └── meta/
├── playbooks/            # Top-level playbooks
├── group_vars/           # Variables applied to host groups
├── host_vars/            # Variables applied to individual hosts
├── library/              # Custom modules (if any)
├── filter_plugins/       # Custom filter plugins (if any)
├── ansible.cfg           # Ansible configuration
├── requirements.yml      # Role/collection dependencies
└── CLAUDE.md             # This file
```

## Development Conventions

### Ansible Style

- Use YAML syntax for all playbooks, roles, and variable files (`.yml` extension)
- Use `name:` on every task — descriptions should be clear and imperative (e.g., "Install nginx packages")
- Prefer fully qualified collection names (FQCNs) for modules (e.g., `ansible.builtin.apt` instead of `apt`)
- Use `become: true` only where privilege escalation is needed, not globally
- Keep secrets in Ansible Vault — never commit plaintext credentials

### Variable Naming

- Use `snake_case` for all variable names
- Prefix role variables with the role name (e.g., `nginx_port`, `nginx_worker_processes`)
- Use `defaults/main.yml` for variables meant to be overridden; `vars/main.yml` for internal constants

### File Organization

- One logical concern per playbook
- Roles should be self-contained and reusable
- Use `import_tasks` for static includes, `include_tasks` for dynamic/conditional includes
- Place Jinja2 templates in `templates/` with `.j2` extension

### Idempotency

- All tasks must be idempotent — running a playbook multiple times should produce the same result
- Avoid `shell` and `command` modules when a dedicated module exists
- When `shell`/`command` is necessary, always use `creates`, `removes`, or `changed_when` to ensure idempotency

## Commands

### Running Playbooks

```bash
# Syntax check
ansible-playbook playbooks/<playbook>.yml --syntax-check

# Dry run (check mode)
ansible-playbook playbooks/<playbook>.yml --check --diff

# Run a playbook
ansible-playbook -i inventories/<env>/hosts playbooks/<playbook>.yml

# Run with verbose output
ansible-playbook -i inventories/<env>/hosts playbooks/<playbook>.yml -vvv

# Limit to specific hosts
ansible-playbook -i inventories/<env>/hosts playbooks/<playbook>.yml --limit <host_or_group>
```

### Linting

```bash
# Lint all playbooks and roles
ansible-lint

# Lint a specific file
ansible-lint playbooks/<playbook>.yml

# YAML lint
yamllint .
```

### Vault

```bash
# Encrypt a file
ansible-vault encrypt <file>

# Edit an encrypted file
ansible-vault edit <file>

# Decrypt a file (avoid — prefer edit)
ansible-vault decrypt <file>
```

### Dependencies

```bash
# Install role/collection dependencies
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

## Key Guidelines for AI Assistants

1. **Never commit secrets** — passwords, API keys, tokens, or private keys must use Ansible Vault or be referenced from external secret stores
2. **Always use `--check --diff` first** — validate changes in dry-run mode before applying
3. **Test with `--syntax-check` and `ansible-lint`** before committing
4. **Respect inventory boundaries** — never run production playbooks without explicit user confirmation
5. **Preserve idempotency** — every task must be safe to run repeatedly
6. **Use handlers for service restarts** — never restart services directly in tasks; notify handlers instead
7. **Tag tasks appropriately** — use tags to allow selective execution of playbook sections
8. **Document role dependencies** in `meta/main.yml`
