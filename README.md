# benchpc

Ansible playbook that provisions a lab machine: Ubuntu 24.04 on x86_64 or arm64 (Raspberry Pi).

## Local (on the machine itself)

```
sudo apt install -y git ansible-core
git clone <this repo> && cd benchpc
ansible-playbook -c local -i localhost, site.yml -K
```

## Remote (from another PC, e.g. headless machine on Wi-Fi)

```
ansible-playbook -i <ip or hostname>, -u <login user> site.yml -K
```

Variables (`-e name=value`): `target_user`, `extra_apt_packages`, `install_udev_rules`.

## Headless install

- PC: Ubuntu Server ISO with `autoinstall/user-data` (copy from `user-data.example`, which sets Wi-Fi and SSH key). Find the IP with `sudo arp-scan -l`.
- Raspberry Pi: write the image with Wi-Fi and SSH preconfigured, then run the remote playbook above.

After the playbook: log out and in again for group changes, then `sudo tailscale up`.

## Files

- `site.yml`: packages, Tailscale apt repo, uv, groups, udev rules, gitconfig
- `files/udev/`: udev rules for instruments (Keysight DSO, Tektronix AFG)
