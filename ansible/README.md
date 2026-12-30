# vm_provisioner

Reusable Ansible roles.

- `docker`: installs Docker CE and the Compose plugin on Debian and Ubuntu.
- `n8n`: deploys a single n8n instance with Docker Compose.

Setup: `cp inventory/hosts.yml.example inventory/hosts.yml`, then edit it.

Usage: `ansible-playbook playbooks/docker.yml -K`

## n8n

Status: not tested yet.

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
|---|---|
| `n8n_version` | `3.7.7` |
| `n8n_project_dir` | `/opt/n8n` |
| `n8n_bind_address` | `127.0.0.1` |
| `n8n_port` | `5678` |
| `n8n_timezone` | `Etc/UTC` |
| `n8n_encryption_key` | none (required) |
