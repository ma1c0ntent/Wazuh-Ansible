# Wazuh Ansible Deployment

Ansible project for deploying and managing a [Wazuh](https://wazuh.com) SIEM stack on remote hosts. Supports offline all-in-one server installation (indexer + manager + dashboard on a single node) and agent deployment to Linux (RedHat/RPM) and Windows hosts.

---

## Table of Contents

- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
  - [Inventory](#inventory)
  - [Server Variables](#server-variables)
  - [Agent Variables](#agent-variables)
- [Roles](#roles)
  - [deploy\_server](#deploy_server)
  - [remove\_server](#remove_server)
  - [deploy\_agent](#deploy_agent)
  - [remove\_agent](#remove_agent)
- [Playbooks](#playbooks)
- [Offline Packages](#offline-packages)

---

## Requirements

**Controller (the machine running Ansible):**
- Ansible 2.9+
- SSH key at `~/.ssh/id_rsa` with access to all target hosts
- `firewalld` must be installed on target Linux hosts

**Before running any playbook:**
- Create an `./inventory` file (see [Inventory](#inventory))
- Place the Wazuh offline installer bundle in `roles/deploy_server/files/` (see [Offline Packages](#offline-packages))
- Place the Wazuh agent installer(s) in `roles/deploy_agent/files/`

---

## Project Structure

```
.
├── ansible.cfg                          # Ansible configuration
├── inventory                            # Host inventory (not committed)
├── playbook.yml                         # Main playbook (deploys agents)
├── playbooks/
│   └── generate_password.yml            # Change Wazuh admin password
└── roles/
    ├── deploy_server/
    │   ├── defaults/main.yml            # Node name/IP variables
    │   ├── files/
    │   │   ├── wazuh-install.sh         # Wazuh installer script
    │   │   └── wazuh-offline.tar.gz     # Offline package bundle
    │   ├── handlers/main.yml            # firewalld reload handler
    │   ├── tasks/main.yml               # Server installation tasks
    │   └── templates/config.yml.j2      # Wazuh node configuration template
    ├── remove_server/
    │   ├── handlers/main.yml
    │   └── tasks/main.yml               # Server uninstallation tasks
    ├── deploy_agent/
    │   ├── defaults/main.yml            # Wazuh manager address
    │   ├── files/
    │   │   ├── wazuh-agent-*.x86_64.rpm # Linux agent package
    │   │   └── wazuh-agent-*.msi        # Windows agent package
    │   ├── handlers/main.yml            # Service start handlers
    │   └── tasks/main.yml               # Agent installation tasks
    └── remove_agent/
        └── tasks/main.yml               # Agent uninstallation tasks
```

---

## Quick Start

**1. Create an inventory file:**

```ini
[servers]
wazuh-server ansible_host=192.168.1.10 ansible_user=admin

[linux_agents]
linux-host-1 ansible_host=192.168.1.20 ansible_user=admin

[windows_agents]
win-host-1 ansible_host=192.168.1.30 ansible_user=Administrator ansible_connection=winrm
```

**2. Add offline packages** (see [Offline Packages](#offline-packages))

**3. Deploy agents:**

```bash
ansible-playbook playbook.yml
```

**4. Deploy the server** (add a play targeting your `[servers]` group):

```bash
ansible-playbook -i inventory site.yml
```

---

## Configuration

### Inventory

The `ansible.cfg` expects an `./inventory` file in the project root. This file is not committed. Group your hosts as needed — the roles use `ansible_facts['os_family']` to detect Linux vs Windows automatically.

SSH is configured to use `~/.ssh/id_rsa` with `StrictHostKeyChecking=no`.

### Server Variables

Defined in `roles/deploy_server/defaults/main.yml`. All default to `127.0.0.1` for single-node loopback deployments.

| Variable | Default | Description |
|---|---|---|
| `wazuh_indexer_name` | `node-1` | OpenSearch node name |
| `wazuh_indexer_ip` | `127.0.0.1` | OpenSearch node IP |
| `wazuh_manager_name` | `wazuh-1` | Wazuh manager node name |
| `wazuh_manager_ip` | `127.0.0.1` | Wazuh manager node IP |
| `wazuh_dashboard_name` | `dashboard` | Dashboard node name |
| `wazuh_dashboard_ip` | `127.0.0.1` | Dashboard node IP |

Override these in inventory host/group vars for real deployments:

```ini
# inventory
[servers]
wazuh-server ansible_host=192.168.1.10 wazuh_indexer_ip=192.168.1.10 wazuh_manager_ip=192.168.1.10 wazuh_dashboard_ip=192.168.1.10
```

### Agent Variables

Defined in `roles/deploy_agent/defaults/main.yml`.

| Variable | Default | Description |
|---|---|---|
| `wazuh_manager_address` | `172.16.1.3` | IP/hostname agents register with |

Override in inventory or group vars:

```ini
[all:vars]
wazuh_manager_address=192.168.1.10
```

---

## Roles

### deploy_server

Installs all three Wazuh components (indexer, manager, dashboard) on a single host using Wazuh's offline bundled installer.

**Tasks:**
1. Open firewall ports 1514/tcp, 1515/tcp, 443/tcp via `firewalld`
2. Copy `wazuh-install.sh` and `wazuh-offline.tar.gz` to `/opt/wazuh/` on the target
3. Render `config.yml.j2` → `/opt/wazuh/config.yml`
4. Extract the offline tarball and generate TLS certificates (`wazuh-install.sh -g`)
5. Extract `wazuh-install-files.tar` and run the full installation (`wazuh-install.sh --offline-installation -a`)

**Required files** (place in `roles/deploy_server/files/` before running):
- `wazuh-install.sh` — Wazuh installer script
- `wazuh-offline.tar.gz` — offline package bundle

---

### remove_server

Reverses the server deployment.

**Tasks:**
1. Run `wazuh-install.sh --uninstall`
2. Remove `/opt/wazuh`
3. Close firewall ports 1514/tcp, 1515/tcp, 443/tcp

> This role is not included in `playbook.yml` by default. Add a dedicated play to invoke it.

---

### deploy_agent

Installs the Wazuh agent on Linux (RPM) or Windows (MSI) hosts. The OS is detected automatically via `ansible_facts['os_family']`.

**Tasks:**
1. Locate the `.rpm` or `.msi` package in `roles/deploy_agent/files/` on the controller
2. Copy the package to `/tmp/` (Linux) or `C:\Temp\` (Windows) on the target
3. Install the package, registering the agent against `wazuh_manager_address`
4. Enable and start the `wazuh-agent` service

**Required files** (place in `roles/deploy_agent/files/` before running):
- `wazuh-agent-<version>.x86_64.rpm` — for RedHat/CentOS/Rocky hosts
- `wazuh-agent-<version>.msi` — for Windows hosts

Use `--tags` to target a specific OS:

```bash
ansible-playbook playbook.yml --tags redhat   # Linux only
ansible-playbook playbook.yml --tags windows  # Windows only
```

---

### remove_agent

Stops and uninstalls the Wazuh agent.

**Linux** — stops and disables the service, then removes the package via `rpm -e`.

**Windows** — stops the service, disables it, then runs `msiexec /x` to uninstall.

> The Windows uninstall task contains a hardcoded MSI version path (`C:\Program Files (x86)\ossec-agent\wazuh-agent-<version>.msi`). Update `roles/remove_agent/tasks/main.yml` if the agent version changes.

```bash
ansible-playbook -i inventory playbooks/remove_agent.yml --tags redhat
ansible-playbook -i inventory playbooks/remove_agent.yml --tags windows
```

---

## Playbooks

### `playbook.yml`

Main entry point. Runs the `deploy_agent` role against all hosts.

```bash
ansible-playbook playbook.yml
ansible-playbook playbook.yml --tags redhat    # Linux agents only
ansible-playbook playbook.yml --tags windows   # Windows agents only
ansible-playbook playbook.yml --check          # Dry run
```

### `playbooks/generate_password.yml`

Changes the Wazuh admin user password on an already-deployed server. Prompts for a new password (with confirmation) and updates both the indexer and Filebeat keystore.

Password requirements: 8–64 characters, at least one uppercase letter, one lowercase letter, one number, and one symbol from `.*+?-`.

```bash
ansible-playbook playbooks/generate_password.yml
```

---

## Offline Packages

The server role requires Wazuh's offline installation bundle. Download it from the [Wazuh documentation](https://documentation.wazuh.com) for your target version and place the files in `roles/deploy_server/files/`:

```
roles/deploy_server/files/wazuh-install.sh
roles/deploy_server/files/wazuh-offline.tar.gz
```

The agent role requires the installer package(s) for your target platforms. Place them in `roles/deploy_agent/files/`:

```
roles/deploy_agent/files/wazuh-agent-<version>.x86_64.rpm   # Linux
roles/deploy_agent/files/wazuh-agent-<version>.msi           # Windows
```

The roles use `ansible.builtin.find` to auto-discover whichever package is present, so only the packages needed for your environment are required.
