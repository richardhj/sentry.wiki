# Set up a self-hosted Sentry instance on a Hetzner cloud server

## Hetzner cloud configuration

Log in to Hetzner cloud and create a server of type "CX21" (>2GB RAM are required).

When configuring the new server, tick the box "User data" and add the following config:

```yml
#cloud-config
users:
  - name: sentry
    groups: users, admin
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - 'ssh-rsa AAA'
apt:
  sources:
    docker.list:
      source: 'deb [arch=amd64] https://download.docker.com/linux/ubuntu $RELEASE stable'
      keyid: 0EBFCD88 # GPG key ID published on a key server
packages:
  - apt-transport-https
  - bash-completion
  - ca-certificates
  - command-not-found
  - curl
  - debian-archive-keyring
  - dnsutils
  - fail2ban
  - docker-ce
  - docker-compose
  - golang-go
  - git-core
  - htop
  - lshw
  - lsof
  - ltrace
  - make
  - software-properties-common
  - sysstat
  - tar
  - ufw
  - unattended-upgrades
  - vim
package_update: true
package_upgrade: true
runcmd:
  - printf "[sshd]\nenabled = true\nbanaction = iptables-multiport" > /etc/fail2ban/jail.local
  - systemctl enable fail2ban
  - ufw allow OpenSSH
  - ufw allow ssh
  - ufw enable
  - sed -i -e '/^PermitRootLogin/s/^.*$/PermitRootLogin no/' /etc/ssh/sshd_config
  - sed -i -e '/^PasswordAuthentication/s/^.*$/PasswordAuthentication no/' /etc/ssh/sshd_config
  - sed -i -e '/^X11Forwarding/s/^.*$/X11Forwarding no/' /etc/ssh/sshd_config
  - sed -i -e '/^#MaxAuthTries/s/^.*$/MaxAuthTries 2/' /etc/ssh/sshd_config
  - sed -i -e '/^#AllowTcpForwarding/s/^.*$/AllowTcpForwarding no/' /etc/ssh/sshd_config
  - sed -i -e '/^#AllowAgentForwarding/s/^.*$/AllowAgentForwarding no/' /etc/ssh/sshd_config
  - sed -i -e '/^#AuthorizedKeysFile/s/^.*$/AuthorizedKeysFile .ssh/authorized_keys/' /etc/ssh/sshd_config
  - sed -i '$a AllowUsers sentry' /etc/ssh/sshd_config
  - reboot
```

Important: Do not modify the comment in the first line. Provide your SSH key.

This will provide a server that has all the required packages, a simple firewall, and a hardened SSH. Then boot the cloud server. After the server is created, go to Graphs using the Cloud Console and wait until CPU usage shrinks to zero. All commands have been executed and the server has rebooted.

## Add domain

Add a DNS entry for your domain, i.e. sentry.example.org, to point to the new server.

## Installation

1. Log in to the server with `ssh sentry@sentry.example.org`.
2. Switch to root user: `sudo su`
3. Clone the repository: `git clone https://github.com/richardhj/sentry.git /opt/sentry/setup`
4. Switch to `cd /opt/sentry/setup`
5. Copy the configuration file `cp sentry/config.example.yml sentry/config.yml`, then modify the config: `nano sentry/config.yml`
6. Provide the SMTP config and GitHub App config.
7. To create a GitHub app (this is required to link to GitHub) follow https://docs.github.com/en/developers/apps/creating-a-github-app (steps 1-4) and https://develop.sentry.dev/integrations/github/. Tip: You can keep your app private when all repositories you mantain in Sentry are under one organization.
8. Also, change the domain name in the traefik.toml: `nano traefik/traefik.toml`
9. `cp traefik/acme.json.dist traefik/acme.json` and `chmod 0600 traefik/acme.json`

As final steps:
1. Run `./install.sh`. The script will ask you to create a user.
2. Run `ufw allow 'Nginx Full'` to tell the firewall to expose ports 80/443.
3. Run `docker-compose up -d` once the installation succeeded.

## Installation completed

Open your Sentry instance by hitting `https://sentry.example.org`.

## Updates and maintenance

The `install.sh` script is idempotent, meaning you can and should run `./install.sh` to upgrade to the latest version available. You have to run `docker-compose up -d` after successful update though.