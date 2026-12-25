# vm_provisioner

Reusable Ansible roles.

- `docker`: installs Docker CE and the Compose plugin on Debian and Ubuntu.

Setup: `cp inventory/hosts.yml.example inventory/hosts.yml`, then edit it.

Usage: `ansible-playbook playbooks/docker.yml -K`
