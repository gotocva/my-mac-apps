# my-mac-apps

# Nila Cleaner

<p align="center">
A lightweight, privacy-first macOS cleaner built with Electron, React and TypeScript.
<br/>
Safely reclaim disk space by uninstalling applications completely and cleaning unnecessary cache and junk files.
</p>

<p align="center">

![Platform](https://img.shields.io/badge/macOS-13%2B-black)
![Electron](https://img.shields.io/badge/Electron-Latest-blue)
![React](https://img.shields.io/badge/React-18-61DAFB)
![License](https://img.shields.io/badge/License-MIT-green)

</p>

---

## ✨ Features

### 🧹 Complete Application Uninstaller

Unlike dragging an application to the Trash, Nila Cleaner searches for leftover files created by the application.

It automatically detects:

- Application Support
- Cache files
- Preferences
- Saved Application State
- Logs
- Containers
- Launch Agents
- WebKit data
- HTTP Storage
- Application Scripts

Before removing anything, you'll see every detected file with its size and can choose exactly what to delete.

---

### 📦 Installed Applications

View every installed application on your Mac in one place.

Information includes:

- Application Name
- Bundle Identifier
- Version
- Install Date
- Last Used Date
- Application Size

System applications are automatically hidden by default to reduce clutter.

---

### 🗑 Safe Deletion

Safety is the highest priority.

Nila Cleaner never permanently deletes files.

Everything is moved to the **macOS Trash**, allowing you to recover files if needed.

---

### 💾 Cache & Junk Cleaner

Free up valuable disk space by scanning common junk locations.

Current scan categories include:

- User Cache
- System Logs
- Saved Application State
- Browser Cache
- Trash
- Xcode DerivedData
- Developer Cache
- npm Cache
- pnpm Cache

Each category displays:

- Number of files
- Total size
- Expandable file list

Choose exactly what you want to clean.

---

### 📊 System Dashboard

Get a quick overview of your Mac.

Includes:

- Disk Usage
- Memory Usage
- Storage Overview

---

### 🔒 Privacy First

Nila Cleaner works entirely on your Mac.

- No telemetry
- No analytics
- No tracking
- No user accounts
- No cloud uploads

Your data never leaves your device.

---

### ⚡ Fast Scanning

Built using asynchronous background workers to keep the interface responsive while scanning large folders.

Large cache directories are scanned without freezing the application.

---

### 🎯 Designed for macOS

Nila Cleaner follows native macOS design principles.

Features include:

- Retina support
- Dark Mode
- Native file dialogs
- Native Trash integration
- Apple Silicon optimized

---

## Safety

Nila Cleaner follows strict safety principles.

- ✅ Nothing is deleted automatically
- ✅ Every action requires confirmation
- ✅ Everything goes to Trash
- ✅ Scan results are visible before cleaning
- ✅ System-critical folders are protected

---

## System Requirements

- macOS 13 Ventura or later
- Apple Silicon (M1/M2/M3/M4)
- Intel Macs (supported)

---

## Download

### Apple Silicon (M1/M2/M3/M4)

Download the latest DMG:

**https://github.com/gotocva/my-mac-apps/releases/download/0.1.0/Nila.Cleaner-0.1.0-arm64.dmg**

---

## Installation

1. Download the DMG.
2. Open the DMG.
3. Drag **Nila Cleaner** into the **Applications** folder.
4. Launch the application.

If macOS displays a security warning:

- Open **System Settings → Privacy & Security**
- Click **Open Anyway**

---

## Full Disk Access

Some cleaning operations require **Full Disk Access**.

Nila Cleaner will guide you through enabling it during first launch.

Granting this permission allows the application to scan:

- Library folders
- Application Support
- Developer caches
- Browser caches

The application only reads these folders and performs cleanup only after your confirmation.

---

## Roadmap

### Version 1.0

- Complete App Uninstaller
- Cache Cleaner
- Junk Scanner
- System Dashboard

### Upcoming

- Batch Uninstall
- Large File Finder
- Duplicate File Finder
- Auto Update
- Startup Item Manager

---

## Technology Stack

- Electron
- React
- Vite
- TypeScript
- Tailwind CSS
- shadcn/ui
- Zustand
- Electron Builder

---

## License

MIT License

---

## Contributing

Contributions, feature requests and bug reports are always welcome.

If you find an issue or have an idea for improvement, please open an issue or submit a pull request.

---

Made with ❤️ for macOS users.
