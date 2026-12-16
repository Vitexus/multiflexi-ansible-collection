# Demo Role

This role demonstrates the MultiFlexi Ansible Collection functionality by installing all available addon packages and creating sample data and configurations.

## Description

The demo role:
1. Verifies MultiFlexi is installed and running
2. Installs all available MultiFlexi addon packages from the apt repository (dynamically discovered, skiplist applied)
3. Creates a demo user with login credentials
4. Creates a demo company with basic information
5. Creates a sample application configuration
6. Creates a run template for automated execution
7. Schedules a job
8. Connects AbraFlexi applications to the public `demo.flexibee.eu` server and activates those that need only AbraFlexi and Mail
9. Keeps all e-mail on the host (local-only Postfix catch-all and outbound SMTP block)

> **Warning:** `demo.flexibee.eu` is shared with everybody and some applications write to it. Never point the role at real data.

Caught e-mail is stored in `/home/demomail/Maildir`.

The package installation step mirrors the logic from the `multiflexi-all` project: it runs `apt-cache search multiflexi` and excludes the following packages:

**Optional (infrastructure/database backends):** `multiflexi-all`, `multiflexi-mysql`, `multiflexi-pgsql`, `multiflexi-sqlite`, `multiflexi-podman`

**Blocked:** `multiflexi-pohoda-client-config`, `php-vitexsoftware-multiflexi-core`, `php-vitexsoftware-multiflexi-core-dev`, `php-vitexsoftware-multiflexi-server`, `php-vitexsoftware-multiflexi-server-dev`

**Regional bundles:** `multiflexi-eu`

**Alternative MCP server packaging:** `mcp-server-multiflexi`, `mcprack-mcp-server-multiflexi`, `python3-multiflexi-mcp-server` (conflict with `multiflexi-mcp-server`). Debug symbol packages (`*-dbgsym`) are always skipped.

**Conflicting or optional testing stacks:** `multiflexi-docker` (conflicts with `multiflexi-executor-docker`), `multiflexi-zabbix-selenium` (Selenium testing; not installed by default)

The skiplist is defined in `defaults/main.yml` as `demo_package_skiplist` and can be extended in your playbook. New packages published to the repository are picked up automatically without any changes to the role.

## Requirements

- MultiFlexi server must be installed and running
- `multiflexi-cli` must be available in PATH
- Appropriate permissions to create users, companies, and applications

## Role Variables

The role uses default values but can be customized:

- `demo_package_skiplist`: Package names excluded from bulk install (see `defaults/main.yml`)
- `demo_company_id`: Company identifier (default: "DEMO")
- `demo_app_id`: Application UUID (default: "78fa718c-7ca2-4a38-840e-8e5f0db06432")
- `scheduled`: Job scheduling (default: "now")
- `executor`: Execution engine (default: "native")
- `demo_disable_csrf_protection`: Disable CSRF token check in MultiFlexi web login, so a stale/shared demo session cannot lock visitors out with "Invalid security token" (default: true)

- `demo_abraflexi_url`, `demo_abraflexi_login`, `demo_abraflexi_password`, `demo_abraflexi_company`: AbraFlexi demo server access
- `demo_abraflexi_interval`: RunTemplate interval code for activated AbraFlexi apps (default: `d`)
- `demo_mail_sink_enabled`: install the local mail sink and block outbound SMTP (default: true). When false, apps requiring Mail stay inactive.
- Price Fixer: the role runs `abraflexi-pricefixer-init`, which creates the goods group `SADA` and the supplier `PRICEFIXER` in the demo company when missing.
- `demo_unscheduled_app_uuids`: AbraFlexi apps left inactive because a scheduled run cannot succeed (they need a document ID, own configuration, or their package is broken)
- `demo_mail_from`: sender address of the Mail credential

## Dependencies

- `multiflexi_server` APT tasks (`tasks/apt.yml`) are imported automatically before package installation to configure the VitexSoftware repository and upgrade `multiflexi-migrations`.

## Example Playbook

```yaml
- hosts: multiflexi_servers
  become: true
  roles:
    - vitexus.multiflexi.demo
```

## License

MIT

## Author Information

Created by Vítězslav Dvořák (vitex@vitexsoftware.com) for the MultiFlexi project.