# 🌐 Aditix OS Wiki

Welcome to the official **Aditix OS Wiki**, your complete guide to understanding, using, and contributing to this browser-based desktop operating system.

---

## 🧾 Table of Contents

- [What is Aditix OS?](#what-is-aditix-os)
- [Features](#features)
- [Included Applications](#included-applications)
- [System Components](#system-components)
- [How to Use Aditix OS](#how-to-use-aditix-os)
- [Development Guide](#development-guide)
- [Folder Structure](#folder-structure)
- [Firebase Setup](#firebase-setup)
- [Roadmap](#roadmap)
- [FAQ](#faq)

---

## 💻 What is Aditix OS?

**Aditix OS** is a fully functional web-based operating system designed to emulate the feel of a traditional desktop (like Windows 10) directly in your browser. It provides multitasking support, a built-in browser, calculators, portals, and cloud login — all in one HTML interface.

Ideal for:
- Students
- Educators
- Developers
- Lightweight remote work

---

## 🚀 Features

- ✅ Windows-like UI (taskbar, start menu, resizable windows)
- 🌐 Built-in WebX v4 Browser with tab support
- 📄 PDF and PPTX file viewing using PDF.js and Google Slides
- 🔐 Firebase-based login and session management
- 📱 Responsive and mobile-optimized interface
- 🧩 Launch multiple apps inside one desktop frame
- 🖼️ Custom splash screen and wallpapers

---

## 📦 Included Applications

| App Name     | Purpose                        | Link                                      |
|--------------|--------------------------------|-------------------------------------------|
| WebX         | Internal browser (multi-tab)   | https://webx.onecompiler.app              |
| NotepadX     | Online notepad                 | https://notepad.onecompiler.app           |
| CalculatorX  | Scientific calculator          | https://calculatorx.onecompiler.app       |
| DBATU Portal | University dashboard           | https://dbatuportal.onecompiler.app       |
| UthPortal    | Docs & ID hub                  | https://uthportal.onecompiler.app         |
| Overleaf     | LaTeX Editor (external)        | https://www.overleaf.com                  |

---

## 🧱 System Components

| Component         | Description |
|------------------|-------------|
| `index.html`      | Main OS interface with all windows, taskbar, start menu |
| `login.html`      | Firebase login screen |
| `script.js`       | Logic for taskbar, app windows, browser tabs |
| `style.css`       | Full styling to mimic Windows 10 |
| `apps/`           | Contains iframe-based app launchers |
| `assets/`         | Icons, splash image, wallpaper |
| `env.js`          | Firebase config keys |
| `manifest.json`   | Web App metadata (for PWA support) |
| `firebase.json`   | Hosting settings (for Firebase deployment) |

---

## 📖 How to Use Aditix OS

1. Open Aditix OS:  
   👉 [https://webos.onecompiler.app](https://webos.onecompiler.app)
2. Wait for the splash screen to load
3. Log in using Firebase email/password
4. Click the **Start menu** to open apps
5. Move, resize, or minimize windows as needed

---

## ⚙️ Development Guide

### 🧪 Local Setup

```bash
git clone https://github.com/yourusername/aditix-os.git
cd aditix-os
# Open index.html in a browser