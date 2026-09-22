# NEXORA

### Modern Network Client for Windows

<p align="center">
  <img src="assets/nexora-banner.png" alt="NEXORA Banner" width="900">
</p>

<p align="center">
  <strong>Connect. Control. Monitor.</strong><br>
  A modern, powerful and beautifully designed desktop network client.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows">
  <img src="https://img.shields.io/badge/Version-1.0.0-7C3AED?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Active-22C55E?style=for-the-badge">
</p>

---

## ✦ About

**NEXORA** is a modern desktop network client designed to provide a clean, fast and intuitive experience for managing network configurations.

Instead of hiding everything behind complicated menus, NEXORA brings your connection status, servers, latency, traffic and configuration management into one beautiful interface.

> **Simple on the surface. Powerful underneath.**

---

## 🖥️ Interface

<p align="center">
  <img src="assets/screenshots/dashboard.png" alt="NEXORA Dashboard" width="850">
</p>

### Dashboard

The main dashboard gives you an instant overview of your connection:

* Current connection status
* Active server
* Ping / latency
* Download speed
* Upload speed
* Traffic usage
* Connection duration
* Current IP
* Core status

Everything important is visible without opening multiple windows.

---

## 🌐 Server Management

<p align="center">
  <img src="assets/screenshots/servers.png" alt="Server Management" width="850">
</p>

Manage your servers and configurations from one place.

### Supported workflow

* Add configuration from URL
* Import configuration from file
* Add subscription links
* Organize configurations
* Search configurations
* Filter servers
* Rename configurations
* Remove unused configurations
* Test server latency

---

## ⚡ Connection

<p align="center">
  <img src="assets/screenshots/connection.png" alt="NEXORA Connection" width="850">
</p>

The connection screen focuses on the things that matter most.

### Connection information

**Status**

Connected / Disconnected / Connecting

**Latency**

Real-time server ping.

**Speed**

Download and upload monitoring.

**Traffic**

Track data usage during the active session.

**IP**

Display the current public IP address.

**Core**

Show the status of the networking engine.

---

## 📊 Network Monitor

<p align="center">
  <img src="assets/screenshots/monitor.png" alt="Network Monitor" width="850">
</p>

NEXORA includes a dedicated monitoring interface for observing network activity.

### Monitoring

* Download speed
* Upload speed
* Ping
* Traffic usage
* Connection duration
* Network status
* DNS testing
* Connection diagnostics

The interface is designed to make network behavior understandable without overwhelming the user with technical information.

---

## 🛡️ Privacy & Security

NEXORA is designed with privacy as an important part of the application architecture.

### Principles

* No unnecessary telemetry
* Local configuration management
* Secure configuration storage
* Clear connection state
* No hidden background behavior
* User-controlled configurations

NEXORA does not attempt to hide what the application is doing. The goal is transparency and user control.

---

## 🚫 Ad & Tracker Blocking

<p align="center">
  <img src="assets/screenshots/adblock.png" alt="NEXORA Ad Blocker" width="850">
</p>

NEXORA can include network-level filtering features for blocking unwanted advertising and tracking domains.

### Filtering

* Advertisement domains
* Tracking domains
* Custom blocklists
* Allowlist
* Filtering statistics
* DNS-based filtering

---

## 🎨 Design System

NEXORA follows a modern desktop-first design language.

### Visual principles

**Dark Interface**

A dark interface designed for comfortable long sessions.

**Glass UI**

Subtle transparency and depth without sacrificing readability.

**Minimal**

No unnecessary controls or visual noise.

**Responsive**

The interface adapts to different window sizes.

**Micro Interactions**

Small animations provide feedback without slowing down the workflow.

---

## 🧩 Architecture

```text
                    ┌──────────────────────┐
                    │       NEXORA UI      │
                    │   Desktop Interface  │
                    └──────────┬───────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
          Configuration     Monitor       Settings
             Manager        Engine          Core
                │              │              │
                └──────────────┼──────────────┘
                               ▼
                    ┌──────────────────────┐
                    │    Network Engine    │
                    └──────────┬───────────┘
                               │
                    ┌──────────┴───────────┐
                    │                      │
                    ▼                      ▼
                 Servers                DNS / Filter
```

---

## 📁 Project Structure

```text
NEXORA/
│
├── assets/
│   ├── icons/
│   ├── screenshots/
│   │   ├── dashboard.png
│   │   ├── servers.png
│   │   ├── connection.png
│   │   ├── monitor.png
│   │   └── adblock.png
│   │
│   └── nexora-banner.png
│
├── core/
├── config/
├── network/
├── ui/
├── services/
└── README.md
```

---

## 🚀 Core Features

| Feature              | Status |
| -------------------- | :----: |
| Modern Dashboard     |    ✅   |
| Server Management    |    ✅   |
| Configuration Import |    ✅   |
| Subscription URLs    |    ✅   |
| Ping Testing         |    ✅   |
| Speed Monitoring     |    ✅   |
| Traffic Monitoring   |    ✅   |
| IP Detection         |    ✅   |
| DNS Testing          |    ✅   |
| Ad Blocking          |    ✅   |
| Custom Blocklists    |    ✅   |
| Dark UI              |    ✅   |
| Auto Update          |   🔄   |
| Multi-language       |   🔄   |

---

## 📸 Screenshots

### Dashboard

<p align="center">
  <img src="assets/screenshots/dashboard.png" width="900">
</p>

### Server Manager

<p align="center">
  <img src="assets/screenshots/servers.png" width="900">
</p>

### Network Monitor

<p align="center">
  <img src="assets/screenshots/monitor.png" width="900">
</p>

### Settings

<p align="center">
  <img src="assets/screenshots/settings.png" width="900">
</p>

---

## 🧠 Philosophy

NEXORA follows three simple principles:

### Fast

The application should feel instant.

### Clear

Users should always understand what is happening.

### Powerful

Advanced functionality should remain available without making the interface complicated.

---

## 🛠️ Development

NEXORA is designed as a modular desktop application so networking, configuration management, monitoring and UI components can evolve independently.

The project structure is intended to make future features easier to integrate without turning the codebase into a monolithic application.

---

## 🗺️ Roadmap

### Version 1.0

* [x] Modern desktop UI
* [x] Configuration management
* [x] Server selection
* [x] Ping testing
* [x] Connection monitoring
* [x] Traffic statistics
* [x] DNS tools
* [x] Filtering

### Version 1.1

* [ ] Automatic subscription refresh
* [ ] Connection history
* [ ] Advanced statistics
* [ ] Custom themes
* [ ] More filtering controls

### Future

* [ ] macOS support
* [ ] Linux support
* [ ] Mobile companion
* [ ] Cloud synchronization
* [ ] Advanced diagnostics

---

## ❤️ Built for people who care about their connection

NEXORA is not designed to make networking complicated.

It is designed to make powerful networking tools feel simple.

<p align="center">

### NEXORA

**Connect. Control. Monitor.**

</p>

---

## 📄 License

See the `LICENSE` file for license information.

---

<p align="center">
  Made with care for the NEXORA project.
</p>
