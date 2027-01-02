# vm_provisioner

Reusable Ansible roles.

- `docker`: installs Docker CE and the Compose plugin on Debian and Ubuntu.
- `n8n`: deploys a single n8n instance with Docker Compose.
- `jenkins`: deploys Jenkins LTS with Docker Compose.
- `glpi`: deploys GLPI and MySQL with Docker Compose.

Setup: `cp inventory/hosts.yml.example inventory/hosts.yml`, then edit it.

Usage: `ansible-playbook playbooks/docker.yml -K`

## n8n

### Requirements

```bash
ansible-galaxy collection install 'community.docker:>=3.10.0,<5.0.0'
```

### Secrets

```bash
cp inventory/group_vars/n8n_hosts.yml.example inventory/group_vars/n8n_hosts.yml
openssl rand -hex 32   # paste as n8n_encryption_key
ansible-vault encrypt inventory/group_vars/n8n_hosts.yml
```

Keep the key and the Vault password safe. The key is required to decrypt
the credentials stored in n8n.

### Deploy

```bash
ansible-playbook playbooks/n8n.yml -K --ask-vault-pass
```

### Access

n8n listens on `127.0.0.1:5678` of the target. From another machine,
open an SSH tunnel, then browse to `http://localhost:5678`:

```bash
ssh -L 5678:localhost:5678 <user>@<host>
```

### Variables

| Variable | Default |
| --- | --- |
| `n8n_version` | `3.7.7` |
| `n8n_project_dir` | `/opt/n8n` |
| `n8n_bind_address` | `127.0.0.1` |
| `n8n_port` | `5678` |
| `n8n_timezone` | `Etc/UTC` |
| `n8n_encryption_key` | none (required) |

## Jenkins and GLPI

Requires the `community.docker` collection (see the n8n section).

```bash
cp inventory/group_vars/glpi_hosts.yml.example inventory/group_vars/glpi_hosts.yml
openssl rand -hex 24   # paste as glpi_db_password
ansible-vault encrypt inventory/group_vars/glpi_hosts.yml

ansible-playbook playbooks/jenkins.yml -K --ask-vault-pass
ansible-playbook playbooks/glpi.yml -K --ask-vault-pass
```

Both listen on `127.0.0.1` of the target:

```bash
ssh -N -L 8080:localhost:8080 -L 8081:localhost:8081 <user>@<host>
```

- Jenkins, first login:
  `sudo docker compose -f /opt/jenkins/compose.yml exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword`
- GLPI ships with public default accounts (`glpi/glpi`, `tech/tech`,
  `normal/normal`, `post-only/postonly`). Change or disable them at first login.
- Changing `glpi_db_password` after the first start does not change the
  password stored in the MySQL volume.
