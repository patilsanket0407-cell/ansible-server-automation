# Ansible Server Automation

Automated deployment of a two-tier web + database stack on AlmaLinux 9 using Ansible roles.
One command builds both servers from scratch, keeps **SELinux enforcing**, configures **firewalld**,
schedules **database backups**, and is **idempotent** (a second run changes nothing).

## Architecture

```mermaid
flowchart LR
    C["Control node<br/>Ansible + Git"] -- "SSH (key-based)" --> W
    C -- "SSH (key-based)" --> D
    U(("Browser")) -- "HTTP :80" --> W["web1<br/>Apache or Nginx"]
    W -- "MySQL :3306<br/>(only this IP allowed)" --> D["db1<br/>MariaDB + nightly backup"]
```

| Host | Role | What it gets |
|---|---|---|
| all | `common` | base packages, SELinux enforcing, firewalld + chrony running |
| web1 | `webserver` | Apache/Nginx, templated index page, HTTP open, SELinux boolean |
| db1 | `database` | MariaDB, app DB + user, port 3306 limited to web1, cron backup |

## Tech used

Ansible, AlmaLinux 9, Apache/Nginx, MariaDB, SELinux, firewalld, Jinja2, cron, KVM/VirtualBox, Git.

## Prerequisites

- Control node with `ansible-core` 2.15+ and Git
- Two AlmaLinux 9 VMs reachable over SSH (or use the included Vagrant lab)
- Install the collections: `ansible-galaxy collection install -r requirements.yml`

## Quick start

### Option A: Vagrant lab (fastest)

```bash
vagrant up                                  # creates web1 and db1
ansible all -i inventory-vagrant.ini -m ping
ansible-playbook -i inventory-vagrant.ini site.yml
```

### Option B: your own VMs

1. Create two AlmaLinux 9 VMs, each with a sudo user named `ansible`
   (`echo 'ansible ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ansible`).
2. Copy your SSH key: `ssh-copy-id ansible@<web1-ip>` and `ssh-copy-id ansible@<db1-ip>`.
3. Edit the IPs in `inventory.ini`.
4. Test and deploy:

```bash
ansible all -m ping
ansible-playbook site.yml
```

## Verify

```bash
ansible-playbook verify.yml        # SELinux, firewalld, HTTP 200, DB reachable, cron present
ansible-playbook site.yml          # run again: expect changed=0 on every host (idempotency)
curl http://192.168.56.11
```

Idempotency proof (second run):

```
PLAY RECAP
web1 : ok=11 changed=0 unreachable=0 failed=0
db1  : ok=17 changed=0 unreachable=0 failed=0
```

> Replace the numbers above with a screenshot of your own second run.

## Configuration

Edit `group_vars/all/vars.yml`:

| Variable | Purpose | Default |
|---|---|---|
| `web_server` | `apache` or `nginx` | `apache` |
| `db_name`, `db_user` | application database and user | `appdb`, `appuser` |
| `backup_hour`/`backup_minute` | cron time | 02:30 |
| `backup_retention_days` | old backups deleted after | 7 |

The DB password lives in `group_vars/all/vault.yml`. Encrypt it before publishing:

```bash
ansible-vault encrypt group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

## Project structure

```
.
├── ansible.cfg
├── inventory.ini / inventory-vagrant.ini
├── site.yml                 # main playbook
├── verify.yml               # post-deploy checks
├── requirements.yml         # collections
├── Vagrantfile              # optional lab
├── group_vars/all/{vars.yml,vault.yml}
└── roles/
    ├── common/      tasks
    ├── webserver/   tasks, handlers, templates, vars
    └── database/    tasks, handlers, templates
```

## Design decisions

- **SELinux stays enforcing.** The web role sets the `httpd_can_network_connect_db` boolean instead of disabling SELinux.
- **Least-privilege network.** MariaDB's port is opened with a firewalld rich rule for the web server's IP only, and the DB user is restricted to that host.
- **Handlers** restart services only when configuration actually changes.
- **Secrets** are kept in Ansible Vault, and the DB task uses `no_log`.
- **Backups** use a templated script with retention, scheduled via cron.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ping` fails | Check IPs in the inventory, `ssh ansible@<ip>`, and the VM network mode |
| SELinux module error | Ensure `python3-libselinux` is installed on the target (the `common` role does this) |
| Web page not reachable | `firewall-cmd --list-all` on web1, and `systemctl status httpd` |
| MySQL module error | Confirm MariaDB is running and `python3-PyMySQL` is installed |

## Possible improvements

GitHub Actions running `ansible-lint`, a Molecule test suite, TLS with a self-signed certificate, and a restore playbook.
