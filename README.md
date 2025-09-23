**Prometheus Installer for Linux**
This repository provides a lightweight Bash script that installs Prometheus on Linux, configures a dedicated system user, sets up directories and permissions, and registers Prometheus as a systemd service that starts automatically on boot. Write your wish version in the block $VERSION

Features
One‑command installation of Prometheus from official releases.

Creates a non‑login prometheus user and secure directory layout for configs and data.

Installs binaries to /usr/local/bin and sets proper ownership and permissions.

Generates a production‑ready systemd unit with Restart=on-failure and boot autostart.

Idempotent: safe to re‑run for upgrades or repairs.

Quick start
Clone the repo and run the installer:

chmod +x install.sh

sudo ./install.sh.

After completion, Prometheus will be reachable on http://localhost:9090 and managed by systemd.

What the script does
Downloads the latest Prometheus tarball for the detected CPU architecture.

Creates /etc/prometheus for configs and /var/lib/prometheus for TSDB data.

Installs prometheus and promtool to /usr/local/bin.

Writes /etc/systemd/system/prometheus.service and enables it on boot.

Reloads systemd, starts the service, and verifies status.



Common commands all
Reload units after changes: sudo systemctl daemon-reload.

Enable on boot: sudo systemctl enable prometheus.

Start/Restart: sudo systemctl start prometheus | sudo systemctl restart prometheus .

Status and logs: sudo systemctl status prometheus; sudo journalctl -u prometheus -f.

