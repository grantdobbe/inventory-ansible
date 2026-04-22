# Ansible Playbooks

Configuration management playbooks for the Hacker Haus infrastructure. This repo is hosted on the Hacker Haus Gitea server, with a mirror at GitHub.

## Inventory

| Host | Group | IP | Description |
| :--- | :--- | :--- | :--- |
| `pi-core` | raspbian | `10.10.10.10` | Core services (Raspberry Pi 5) |
| `pi-telemetry` | raspbian | `10.10.10.15` | Monitoring stack (Raspberry Pi 5) |
| `asimov` | manjaro | localhost | Primary workstation |
| `htpc` | manjaro | `10.10.10.139` | Home theater PC |
| `sandbox` | ubuntu | `10.10.10.218` | Test/sandbox host |

## Playbooks

- **[docker.yml](docker.yml):** Installs Docker CE and manages docker group membership (including LDAP-based membership). Supports Debian and Arch.
- **[pam-ldap.yml](pam-ldap.yml):** Configures SSSD for LDAP authentication, SSH public key lookup, automatic home directory creation, and LDAP-to-local group synchronization.
- **[update.yml](update.yml):** Updates system packages and installs common tools (zsh). Supports both apt and pacman.

## Roles

- **`docker`** — Installs Docker from official repos, enables the service, and adds users to the docker group (both explicit users and LDAP group members).
- **`sssd_ldap`** — Configures SSSD as an LDAP client against `auth.hacker-haus.org`, sets up NSS/PAM integration, SSH key lookup via `sss_ssh_authorizedkeys`, and PAM-based local group sync from LDAP groups.

## Configuration Structure

### Repository Layout

- **`*.yml`**: Playbooks.
- **`inventory.yml`**: Host inventory and per-host variables.
- **`group_vars/all.yml`**: Global variables (LDAP URI, base DN, group mappings).
- **`roles/`**: Reusable roles (`docker`, `sssd_ldap`).

### LDAP Group Mappings

| LDAP Group | Local Group |
| :--- | :--- |
| `docker-users` | `docker` |
| `linux-admins` | `sudo` |
