# benchpc

Ansible playbook that provisions the lab PC (Ubuntu 24.04) right after OS install.

```
sudo apt install -y git ansible-core
git clone <this repo> && cd benchpc
ansible-playbook -c local -i localhost, site.yml -K
```

- `site.yml`: packages, Tailscale apt repo, uv, groups, udev rules, gitconfig
- `files/udev/`: udev rules for instruments (Keysight DSO, Tektronix AFG)
- Log out and in again for group changes, then `sudo tailscale up`
