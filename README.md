# VM Provisioner

Automated provisioning of Linux virtual machines and servers:

- **Shell scripts** create Ubuntu VMs with KVM/QEMU, libvirt, cloud-init and QCOW2 backing images.
- **Ansible** configures existing Ubuntu or Debian machines over SSH.

## Features

- Ubuntu 24.04 LTS VM creation with `virt-install`
- One shared cloud image, one QCOW2 disk per VM
- SSH key authentication, no password-based SSH
- Configurable name, RAM, vCPUs, disk, storage, network, user and profile
- Composable provisioning profiles: `minimal`, `docker`, `juice-shop`
- Idempotent Ansible role for Docker CE (Ubuntu and Debian)

## Repository Structure

```text
vm-provisioner/
├── ansible/
│   ├── ansible.cfg
│   ├── galaxy.yml                  # collection metadata
│   ├── README.md
│   ├── inventory/hosts.yml.example
│   ├── playbooks/
│   │   ├── docker.yml
│   │   └── nginx.yml
│   └── roles/docker/
│       ├── defaults/main.yml
│       ├── vars/{Debian.yml,Ubuntu.yml}
│       └── tasks/{main.yml,install.yml,verify.yml}
├── profiles/ubuntu/
│   ├── minimal/setup.sh
│   ├── docker/setup.sh
│   └── juice-shop/setup.sh
├── scripts/ubuntu/create-vm.sh
├── terraform/main.tf               # work in progress
├── LICENSE
└── README.md
```

## VM Creation

### Requirements

Linux with KVM support (`/dev/kvm`), libvirt, `virt-install`, `virsh`, `qemu-img`, `cloud-localds` and `wget`.

On Arch-based systems:

```bash
sudo pacman -S qemu-desktop libvirt virt-install cloud-image-utils wget
sudo systemctl enable --now libvirtd
```

### Quick Start

```bash
git clone https://github.com/RStephanH/vm-provisioner.git
cd vm-provisioner
./scripts/ubuntu/create-vm.sh
```

The cloud image is downloaded automatically if it is missing.

### Options

| Option | Description | Default |
|---|---|---|
| `--name NAME` | VM name | `ubuntu-fresh` |
| `--ram MB` | Memory | `2048` |
| `--vcpus COUNT` | Virtual CPUs | `1` |
| `--disk SIZE` | Disk size | `20G` |
| `--username USER` | VM user | `ubuntu` |
| `--storage PATH` | Storage location | `/mnt/vm-storage` |
| `--network NAME` | libvirt network | `default` |
| `--profile NAME` | Provisioning profile | `minimal` |
| `-h, --help` | Show help | |

```bash
./scripts/ubuntu/create-vm.sh --name dev-box --ram 4096 --vcpus 2 --disk 40G
```

### Profiles

Profiles are composable: each one reuses the setup scripts of the profiles it depends on.

| Profile | Scripts applied, in order | Result |
|---|---|---|
| `minimal` | `minimal` | QEMU guest agent |
| `docker` | `minimal`, `docker` | Adds Docker CE, the Compose plugin and `docker` group membership |
| `juice-shop` | `minimal`, `docker`, `juice-shop` | Adds OWASP Juice Shop on port `3000` |

```bash
./scripts/ubuntu/create-vm.sh --name juice-shop --profile juice-shop
```

### Storage and Authentication

VM data lives in `/mnt/vm-storage/` (`images/` for the base image, `vms/<VM_NAME>/` for each VM).

The script injects `~/.ssh/id_ed25519.pub` through cloud-init and can offer to generate the key if it does not exist.

### Managing VMs

```bash
sudo virsh list --all
sudo virsh start <VM_NAME>
sudo virsh shutdown <VM_NAME>
sudo virsh domifaddr <VM_NAME>    # find the IP
ssh ubuntu@<VM_IP>
```

To delete a VM and its disk (irreversible):

```bash
sudo virsh destroy <VM_NAME>
sudo virsh undefine <VM_NAME>
sudo rm -rf /mnt/vm-storage/vms/<VM_NAME>
```

## Ansible

### Requirements

- Control machine: `ansible-core` 2.15 or later
- Target: Ubuntu or Debian, SSH access, Python 3, sudo privileges

### Usage

```bash
cd ansible
cp inventory/hosts.yml.example inventory/hosts.yml   # then edit it
ansible docker_hosts -m ping
ansible-playbook playbooks/docker.yml -K
```

### Docker Role

The role:

1. checks that the distribution is supported;
2. installs Docker CE from Docker's official repository only if a package is missing;
3. enables and starts the service;
4. verifies the Community Edition and the Compose plugin.

When an installation is needed, conflicting packages such as `docker.io` are removed first, which stops running containers. The role does not add users to the `docker` group.

### Test Status

| Scenario | Status |
|---|---|
| Ubuntu, Docker already installed | Tested (`changed=0`) |
| Ubuntu, fresh install | Not tested yet |
| Debian | Not tested yet |

### Use From Another Project

```yaml
# requirements.yml
collections:
  - name: https://github.com/RStephanH/vm-provisioner.git#/ansible/
    type: git
    version: master   # prefer a commit SHA for reproducibility
```

```bash
ansible-galaxy collection install -r requirements.yml
```

Then use the role `rstephanh.vm_provisioner.docker`.

## Security Considerations

- The VM user created by the script has passwordless sudo.
- Membership in the `docker` group is equivalent to root access.
- The real Ansible inventory is git-ignored.
- OWASP Juice Shop is intentionally vulnerable: keep it on a controlled network and test only systems you are authorized to test.

## Roadmap

- [x] Ubuntu cloud image provisioning with cloud-init
- [x] Composable profiles: minimal, Docker and Juice Shop
- [x] Ansible Docker role
- [ ] Fresh-install tests on Ubuntu and Debian
- [ ] VM deletion, status and IP discovery helpers
- [ ] Terraform provisioning

## License

See [LICENSE](LICENSE).
