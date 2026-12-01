# labpc-bootstrap

Ansible playbook that provisions a lab machine: Ubuntu 24.04 on x86_64 or arm64 (Raspberry Pi).

## Experiment PC (Wi-Fi only)

1. Install Ubuntu Server 24.04 with a display and keyboard. In the installer set up Wi-Fi, OpenSSH server, and import SSH keys from GitHub.
2. Log in and run:

```
sudo apt install -y git ansible-core
sudo ansible-pull -U https://github.com/asann3/labpc-bootstrap.git -i localhost, -e target_user=$USER site.yml
```

3. Log out and in again for group changes, then `sudo tailscale up`.
4. Unplug the display and keyboard, and connect over SSH via Tailscale.

## Raspberry Pi (Ubuntu, headless)

1. Write the Ubuntu image to a microSD card with Raspberry Pi Imager. In its settings, set hostname, user, Wi-Fi, and SSH public key.
2. Boot the Pi, find its IP with `sudo arp-scan -l`.
3. From another PC:

```
ansible-playbook -i <ip>, -u <login user> -e install_udev_rules=false site.yml -K
```

4. `sudo tailscale up` on the Pi.

## Variables (`-e name=value`)

`target_user`, `extra_apt_packages`, `install_udev_rules`

## Files

- `site.yml`: packages, Tailscale apt repo, uv, groups, udev rules, gitconfig
- `files/udev/`: udev rules for instruments (Keysight DSO, Tektronix AFG)
