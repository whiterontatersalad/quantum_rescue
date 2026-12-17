Google translated into English:
⚡️ QuantumRescue
Universal Android Fastboot/OTG Flasher, Root Engine & AI Agent Terminal

A cross-platform tool for PC (Linux/Windows) and Android (OTG) for flashing, unbricking, rooting, and managing devices through an autonomous AI agent.

🚀 Key Features
1. ⚡️ Fastboot Firmware Studio (PC & OTG)
Supports any Android smartphones : Xiaomi, Redmi, POCO, Google Pixel, OnePlus, Samsung, Realme, etc.
Auto-detection of devices : automatic reading of serial number, model code name (curtana, surya, sweet, alioth, etc.), bootloader lock status (unlocked), active slot (A/B) and Anti-Rollback counter (ARB).
Flashing any partitions : boot, init_boot, recovery, super, vbmeta, dtbo.cust
Bootloop protection : option to disable integrity checking --disable-verity --disable-verificationfor vbmeta.
Test Run : Command fastboot boot <image.img>to run TWRP or a patched kernel without flashing it into memory.
2. 🛡️ 1-Click Root (Magisk / KernelSU)
Automatically download the official Magisk APK from GitHub.
Preparation and firmware modification boot.imgin one click.
Restore phones from Linux (Debian/postmarketOS) back to pure Android with ready-made root access.
3. 🤖 Built-in AI Agent and Terminal
Standalone execution : write the task in simple language ( "Restore a Linux phone to a rooted Android" , "Remove Xiaomi ads" , "Check the bootloader status" ).
The agent itself generates a chain of terminal commands, executes them, parses the output and reports.
Offline mode : the built-in heuristic rules engine works without the Internet.
Gemini AI : optional API key connection for solving complex non-standard firmware errors.
4. 🧹 Safe Debloater for Xiaomi and Android
Database of advertising and tracking services: MIUI MSA, Analytics, Daemon, Quick Apps, YellowPages, Facebook Services.
Removal pm uninstall -k --user 0without risk of bricking and with the possibility of restoration.
📦 Build and releases
The project is automatically built via GitHub Actions in:

Android APK (Universal + Split ABIs: arm64-v8a, armeabi-v7a, x86_64)
Linux Desktop bundle (x64)
