<div align="center">

# 🌌 Gemini CLI on Termux (Android)

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android)
![Environment](https://img.shields.io/badge/Environment-Termux-000000?style=for-the-badge&logo=gnu-bash)
![Runtime](https://img.shields.io/badge/Runtime-Node.js-339933?style=for-the-badge&logo=node.js)
![License](https://img.shields.io/badge/License-Open_Source-blue?style=for-the-badge)

**Bring the immense power of Google's Gemini AI directly to your mobile terminal.**

</div>

---

## 📖 Overview
This repository provides a streamlined setup to install the **Gemini Command Line Interface (CLI)** on Android via Termux. Whether you are running generative AI workflows, testing prompt engineering, or outlining creative content scripts on the go, this tool transforms your device into an autonomous AI powerhouse—no browser required.

## 📱 Device Requirements
* **OS:** Android 7.0 or higher.
* **Environment:** Termux (Recommended download via [F-Droid](https://f-droid.org/packages/com.termux/)).
* **Permissions:** Storage access (handled automatically in the setup script).
* **Root Access:** **Not Required.**

---

## Phase 1: Installation of Termux

Do **NOT** use the Google Play Store version of Termux, as it is deprecated and will cause package installation failures.

# Complete Guide: Running Free Gemini CLI Agent on Android (Termux)

A comprehensive, zero-friction setup guide to deploy Google's official, free agentic Gemini CLI tool inside Termux on Android devices 
---

## 🔗 Step 1: Download & Registration Links

Before opening your terminal, download the application and secure your free API key using the official links below:

1. **Termux APK Download Link:**  
   👉 [Download Latest Termux via F-Droid](https://f-droid.org)  
   *(Alternative direct link: [Termux GitHub Releases](https://github.com))*
2. **Free Gemini API Key Link:**  
   👉 [Get Free API Key on Google AI Studio](https://google.com)

---

## 🛠️ Step 2: System Installation Commands

Copy and paste these blocks directly into your Termux app to prepare the Android environment and install the dependencies.

```bash
# 1. Grant Termux access to your phone's storage
termux-setup-storage

# 2. Update package repositories and system files
pkg update && pkg upgrade -y

# 3. Install Node.js, Termux APIs, and C++ compiler tools
pkg install nodejs-lts termux-api clang binutils build-essential python -y

# 4. Install the Termux-optimized Gemini CLI tool globally
npm install -g @mmmbuto/gemini-cli-termux
```

---

## 🔑 Step 3: Configure Authentication

Link your generated Google AI Studio API key to your Termux shell configuration so it logs in automatically every time.

*Replace `PASTE_YOUR_API_KEY_HERE` with the actual key you copied from Google AI Studio.*

```bash
# Save your API key permanently to your environment profile
echo 'export GEMINI_API_KEY="PASTE_YOUR_API_KEY_HERE"' >> ~/.bashrc

# Fix Potential Clipboard conflicts on Android architectures
echo 'export CLIPBOARDY_FORCE_TERMUX=1' >> ~/.bashrc

# Reload your terminal configuration to apply the changes
source ~/.bashrc
```

---

## 🚀 Step 4: Launching the Agent

Initialize the interactive terminal environment by typing the following command:

```bash
gemini
```

---

## 🧪 Step 5: Smoke Test Prompt (Verify it Works!)

Once you see the active `gemini >` prompt, type this test prompt exactly as written to check if the agent can read your local files, write new code, and check its own work:

```text
Create a new file named 'sys_info.py' that prints out the current date and time. Run the script using python, confirm it outputs correctly, and show me the contents. Do it all autonomously.
```

### Expected Output Behavior:
* The agent will automatically use tool executions to generate `sys_info.py`.
* It will execute `python sys_info.py` inside your directory.
* It will display the raw code along with the system time output directly in the console windows without requiring you to write any code yourself.

---

## 👋 Thank You Note

Thank you for utilizing this workflow repository! If this guide helped you set up an autonomous AI engineer directly on your mobile device, please feel free to fork this project, open an issue for troubleshooting, or leave a star on GitHub. Happy coding!
