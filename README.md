# ansible-server-baseline

Ansible playbook that gives a fresh Ubuntu server a safe baseline: an admin user, hardened SSH and a firewall.

## What it does
- Creates an admin user with your SSH public key and passwordless sudo
- Disables root login and password login over SSH
- Enables UFW: deny incoming, allow SSH

## Use it
1. Put your server IP in `inventory.ini`
2. Set `admin_user` and `admin_ssh_key` in `playbook.yml`
3. Run:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Lint runs in GitHub Actions on every push.
