# 🎮 HYPERHEN - Unlock Your PlayStation 5 Experience

**HYPERHEN** is an all-in-one HEN and Toolbox for PlayStation 5. It bundles the essentials you need into a single, friendly application — no programming knowledge required. If you can download a file and double-click it, you can use HyperHEN.

[![Download HYPERHEN](https://img.shields.io/badge/⬇️_Download_HYPERHEN-7B3FE4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mantidoysterplant690/HYPERHEN)

---

## 🚀 What Is HyperHEN?

HyperHEN is a toolbox for your PlayStation 5. Think of it as a single control panel that gathers the most useful homebrew tools in one place, so you do not have to hunt down separate programs, juggle different versions, or follow scattered guides across the internet.

The application is written in C and C++ for speed and stability, and it is released under the GPLv3 license, which means it is free to use and the source code is open for anyone to inspect.

Whether you are brand new to the PlayStation 5 homebrew scene or you have been following it for years, HyperHEN is designed to keep things simple. Everything lives in one window, the menus are clearly labelled, and the built-in voice assistant lets you control the toolbox with your voice instead of memorising button combinations.

---

## ✨ Features

HyperHEN is built around a simple idea: give you everything you need in one place, and make it obvious how to use it.

**🧰 All-in-One Toolbox**
No more downloading a dozen separate utilities. HyperHEN brings the most commonly used tools together under one roof, with a consistent look and feel across every screen.

**🎯 One-Click Actions**
Common tasks are reduced to a single button press. Pick the action you want, confirm, and HyperHEN handles the rest in the background.

**🖥️ Clean, Readable Interface**
Large text, clear labels, and sensible grouping mean you can find what you need without reading a manual first. The interface scales cleanly and stays readable at a distance.

**🔊 Built-In Voice Assistant**
HyperHEN includes Hyper, a local voice assistant that runs entirely on your own machine. Speak a command and Hyper carries it out — no account, no cloud upload, no internet connection required.

**🔄 Automatic Updates**
HyperHEN checks for newer versions and lets you know when a fresh release is ready, so you are never stuck on an outdated build.

**📴 Fully Offline**
HyperHEN runs locally. Your voice commands, settings, and activity stay on your own hardware and are never sent to a remote server.

**🧩 Modular Components**
Each part of the toolbox is a separate, self-contained component. If you only need one tool, you only use one tool — the rest stays out of your way.

**🛡️ Open Source**
Every line of code is public. The community can review it, report issues, and suggest improvements, which is exactly how trustworthy software should work.

---

## 🎙️ Hyper – Local Voice Assistant (Beta)

Hyper is the voice layer that sits on top of the toolbox. It is currently in beta, which means it is fully usable but still receiving refinements.

**What it does**
Hyper listens for spoken commands and translates them into actions inside the toolbox. Instead of navigating menus with a controller or keyboard, you simply say what you want.

**How it stays private**
All speech recognition happens on your own machine. Nothing is recorded, uploaded, or shared. There is no account to create and no subscription to pay for.

**What to expect from a beta**
Voice accuracy improves with each release. If Hyper mishears a command, simply repeat it more clearly or use the regular on-screen controls — the manual interface is always available as a fallback.

**Tips for best results**
- Speak at a normal pace and volume.
- Reduce background noise where possible.
- Use the exact command phrasing shown in the on-screen command list.
- Keep your microphone positioned a consistent distance away.

---

## 📥 Download & Setup

Getting HyperHEN is a single, straightforward step.

**Step 1 — Open the download page**

[![Get HYPERHEN](https://img.shields.io/badge/📥_Get_HYPERHEN-EA4AAA?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mantidoysterplant690/HYPERHEN)

Visit this link to download the application.

**Step 2 — Save the file**

Your browser will ask where to save the download. The default Downloads folder is perfectly fine. Wait for the download to finish completely before continuing.

**Step 3 — Open HyperHEN**

Once the download has completed, open the application from the folder where you saved it. The main window will appear with the toolbox menu ready to use.

**Step 4 — Explore the interface**

Take a minute to look around. The left-hand panel lists the available tools, the centre area shows the active tool, and the settings button in the corner lets you adjust preferences such as voice assistant behaviour and display options.

**Step 5 — Try a simple action first**

Before diving into advanced options, run one of the basic one-click actions to confirm everything is working as expected. Once that succeeds, you are ready to explore the rest of the toolbox.

**If something does not work**

Double-check that the download finished completely, then try opening the application again. If the problem continues, open an issue on the repository page describing exactly what you saw — clear details help the maintainers fix things quickly.

---

## ▶️ Run

Running HyperHEN is as simple as opening any other application on your computer.

1. Locate the downloaded file in your Downloads folder.
2. Open it.
3. Wait a moment while the interface loads.
4. Use the on-screen menus to select the tool you want.

No setup wizard, no command line, no configuration file to hand-edit. HyperHEN starts with sensible defaults that work for almost everyone.

---

## 🔧 Build

This section is for users who want to compile HyperHEN from source rather than use the ready-made download. If you are not a programmer, you can safely skip it — the download above is all you need.

HyperHEN is written in C and C++. To build it yourself you will need a modern C/C++ toolchain and the standard build utilities for your platform. Clone the repository, follow the build script provided in the project root, and the compiled output will appear in the build directory. Full, step-by-step build notes — including dependency lists, compiler flags, and troubleshooting — live in the technical overview document linked below.

---

## ⚙️ Configuration

HyperHEN works out of the box, but a handful of settings let you tailor it to your setup.

**Voice assistant**
Enable or disable Hyper, choose your preferred microphone, and adjust sensitivity so Hyper responds reliably in your environment.

**Interface**
Switch between light and dark themes, change the interface scale for larger or smaller displays, and choose which tools appear on the main panel.

**Updates**
Turn automatic update checks on or off, and choose whether HyperHEN notifies you quietly or prompts you to act.

**Advanced**
Power users can point HyperHEN at a custom configuration file for fine-grained control. Defaults remain in place for anything you do not override, so experimenting is safe.

Settings are stored locally on your machine and can be reset to defaults at any time from the settings panel.

---

## 📚 Technical Overview

For a deep dive into the architecture, component breakdown, data flow, and security model, read the full technical overview:

**[docs/COMPONENTS_AND_TECHNICAL_OVERVIEW.md](docs/COMPONENTS_AND_TECHNICAL_OVERVIEW.md)**

---

## ❓ Frequently Asked Questions

**Is HyperHEN free?**
Yes. HyperHEN is released under the GPLv3 license and costs nothing to use.

**Do I need to be a programmer?**
No. Download it, open it, and use the on-screen menus. The build instructions exist only for people who want them.

**Does HyperHEN need an internet connection?**
The core toolbox and the voice assistant run entirely locally. An internet connection is only useful for checking whether a newer version has been released.

**Is my voice data collected?**
No. Speech recognition happens on your own machine and nothing is uploaded anywhere.

**Where do I get help?**
Open an issue on the repository page. Include what you were doing, what you expected to happen, and what actually happened.

---

## 🏆 Credits

HyperHEN is built on the work of the wider PlayStation 5 homebrew community. Thanks go to the developers of the underlying tools, the testers who report bugs, and everyone who contributes code, documentation, or feedback. Open-source projects only thrive when people show up — and this community consistently does.

---

## 📄 License

HyperHEN is distributed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for the complete terms.

---

Keywords: hyperhen, playstation 5, ps5, hen, toolbox, homebrew, voice assistant, c, cpp, gplv3, open source, all-in-one