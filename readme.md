**Debian uses `systemd` to manage core services that keep your system running. The most essential ones handle boot, networking, logging, user sessions, and hardware.**

Here’s a breakdown of the *main categories of services* and which ones are most important for understanding how Debian works:

---

### 🧠 Core System Services

These are foundational for booting, managing users, and running the OS:

- **`systemd-journald`** — Handles system logs
- **`systemd-logind`** — Manages user logins and sessions
- **`systemd-udevd`** — Detects and manages hardware devices
- **`dbus`** — Message bus for inter-process communication
- **`polkit`** — Authorization framework for privileged actions
- **`getty@tty1`** — Provides login prompt on virtual terminals

---

### 🌐 Networking & Internet

These services manage your network connections:

- **`NetworkManager`** — User-friendly network manager (Wi-Fi, Ethernet, VPN)
- **`networking`** — Legacy service for basic network setup
- **`dnsmasq`** — Lightweight DNS and DHCP server
- **`wpa_supplicant`** — Handles Wi-Fi authentication

---

### 🔐 Security & Access

These help secure your system and manage permissions:

- **`ufw`** — Uncomplicated Firewall
- **`apparmor`** — Mandatory access control system
- **`sudo`** — Allows users to run commands as root

---

### 🖥️ Display & Desktop Environment

These are critical for graphical sessions:

- **`gdm` / `gdm3`** — GNOME Display Manager (login screen)
- **`x11-common`** — X11 system for graphical display
- **`plymouth`** — Splash screen during boot
- **`colord`** — Manages color profiles for displays

---

### 🔄 Updates & Maintenance

These automate system upkeep:

- **`apt-daily` / `apt-daily-upgrade`** — Automatic package updates
- **`fwupd` / `fwupd-refresh`** — Firmware updates
- **`logrotate`** — Rotates and compresses log files
- **`cron` / `anacron`** — Scheduled tasks

---

### 🧩 Hardware & Power Management

These handle device drivers and power states:

- **`modprobe@*`** — Loads kernel modules
- **`power-profiles-daemon`** — Manages power modes
- **`upower`** — Power management for laptops
- **`systemd-suspend` / `hibernate` / `hybrid-sleep`** — Sleep states

---

### 🧰 Optional & App-Specific Services

These depend on what you've installed:

- **`docker` / `containerd`** — Container runtime
- **`cloudflared`** — DNS over HTTPS proxy
- **`cups` / `cups-browsed`** — Printing services
- **`bluetooth`** — Bluetooth device support
- **`vmware` / `vbox*`** — Virtualization tools

---

### 🧭 How to Explore Further

You can inspect any service with:

```bash
systemctl status <service-name>
```

Or list all active services:

```bash
systemctl list-units --type=service
```

For a deeper dive into how services are structured, check out [Debian’s systemd wiki](https://wiki.debian.org/systemd/Services) or this [tutorial on managing services](https://dev.to/iaadidev/how-to-manage-services-in-linux-systemd-and-sysvinit-essentials-devops-prerequisite-8-1jop).
