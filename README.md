# 🌐 Network Hub — OpenWrt Network Operations Center

A lightweight, self-hosted Network Operations Center (NOC) dashboard for monitoring and managing your OpenWrt home network.

Network Hub provides a centralized overview of your gateway, access points, connected clients, WAN connectivity, network traffic, firewall rules and device health — all through a modern, responsive web interface.

Designed for homelabs, home networks and Proxmox environments.

## 📸 Dashboard Preview

\<p align="center">
&#x20; \<img src="[https://raw.githubusercontent.com/PacoSLO/openWRT-NOC-/main/dashboard.png](https://raw.githubusercontent.com/PacoSLO/openWRT-NOC-/main/dashboard.png)" alt="Network Hub Dashboard" width="900">
\</p>

## ✨ Features

- **Real-Time WAN Monitoring** — Internet connectivity, public IP, WAN IP and PPPoE session uptime.
- **Network Traffic** — Live WAN download and upload graphs.
- **Hardware Monitoring** — Gateway CPU, RAM and uptime statistics.
- **Fast WAN Watcher** — Checks gateway WAN status every 30 seconds.
- **DHCP Client Statistics** — Searchable and sortable list of connected devices and DHCP leases.
- **Wi-Fi Monitoring** — Wireless clients grouped by access point and SSID, including signal strength.
- **Network Map** — Visual overview of Internet → Gateway → Access Points → Clients.
- **Firewall Overview** — Read-only firewall rules and port forwarding information.
- **Device Management** — Add and remove routers and access points.
- **Remote Actions** — Restart devices and restart DHCP (`dnsmasq`).
- **Latency Monitoring** — Track response times to public DNS servers.
- **Speedtest Integration** — Run internet speed tests directly from the dashboard.
- **Network History** — WAN downtime, device uptime and recent events.
- **Mobile Friendly** — Responsive interface with light and dark themes.
- **PWA Support** — Installable web application for mobile and desktop.
- **Secure Login** — Password-protected dashboard with persistent sessions.

## 🖥️ Screenshots

\<p align="center">   \<img src="docs/screenshots/clients.png" width="49%" alt="DHCP Clients">   \<img src="docs/screenshots/map.png" width="49%" alt="Network Map"> \</p>

\<p align="center">   \<img src="docs/screenshots/firewall.png" width="49%" alt="Firewall">   \<img src="docs/screenshots/devices.png" width="49%" alt="Device Management"> \</p>

\<p align="center">   \<img src="docs/screenshots/dashboard-light.png" width="98%" alt="Light Theme"> \</p>

## 🛠️ Technology Stack

| Component       | Technology                      |
| --------------- | ------------------------------- |
| Backend         | Node.js                         |
| Web Framework   | Express.js                      |
| Frontend        | HTML5, CSS3, Vanilla JavaScript |
| Charts          | Chart.js                        |
| Icons           | Lucide                          |
| Router API      | OpenWrt LuCI / ubus             |
| Speedtest       | speedtest-net                   |
| Process Manager | PM2                             |

No frontend build process is required.

## 📋 Requirements

- Node.js 18 or newer.
- OpenWrt routers with LuCI installed.
- Network access to the gateway and access points.
- LuCI administrator credentials.
- A Linux server, Proxmox LXC, VM or Raspberry Pi.

Developed against OpenWrt 19.07–25.12.

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/PacoSLO/network-hub.git
cd network-hub
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start Network Hub

```bash
node server.js
```

### 4. Open the dashboard

Navigate to:

```text
http://SERVER-IP:3000
```

On first startup, a configuration file is automatically generated.

**Default login password:**

```text
noc1234
```

Change the default password immediately after logging in.

### 5. Configure your network

Open the **Devices** page and add your OpenWrt gateway and access points.

For each device, configure:

- Device IP address
- Device role (Gateway or Access Point)
- LuCI username
- LuCI password

Network Hub will begin collecting network information automatically.

## ⚙️ Running with PM2

For persistent operation after reboots:

```bash
npm install -g pm2

pm2 start server.js --name network-hub

pm2 save

pm2 startup
```

Check application status:

```bash
pm2 status
```

View application logs:

```bash
pm2 logs network-hub
```

## 🔄 Monitoring Intervals

| Function                  | Interval   |
| ------------------------- | ---------- |
| Full network refresh      | 10 minutes |
| Gateway WAN watcher       | 30 seconds |
| Browser dashboard refresh | 10 seconds |

The dashboard reads cached information from the Network Hub server instead of querying routers directly.

## 🔐 Security

- Network Hub stores router credentials in local JSON configuration files.
- Configuration files contain sensitive information and must be protected.
- Use strong, unique passwords.
- Restrict access to the dashboard to trusted LAN/VPN devices.
- Do not expose port 3000 directly to the public internet.
- Use HTTPS through a reverse proxy if remote access is required.

Protect sensitive configuration files:

```bash
chmod 600 config.json devices.json
```

## ⚠️ Limitations

- Firewall information is currently read-only.
- Full network information refreshes every 10 minutes.
- WAN status is checked every 30 seconds.
- Device restart actions depend on the configured OpenWrt rpcd permissions.
- Hardware compatibility may vary between OpenWrt devices.

## 📦 Project Structure

```text
network-hub/
├── server.js
├── package.json
├── config.example.json
├── devices.example.json
├── public/
│   └── index.html
├── docs/
│   ├── GETTING_STARTED.md
│   └── screenshots/
└── README.md
```

## 📜 Disclaimer

Network Hub is an independent, community-driven hobby project.

It is not affiliated with, endorsed by or sponsored by the OpenWrt project, Ookla, GL.iNet, TP-Link or any other networking manufacturer.

OpenWrt is a trademark of its respective owners.

Use this software at your own discretion.

## 📄 License

This project is open-source and free to use. Feel free to fork it, modify it, and customize it to fit your personal homelab or home network setup.

---

**Developed for home networks, homelabs and OpenWrt enthusiasts.**

⭐ If you find Network Hub useful, consider giving the project a star on GitHub.
