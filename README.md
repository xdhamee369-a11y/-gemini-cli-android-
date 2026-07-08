<div align="center">

# 🌌 Gemini CLI on Termux (Android)

![Platform](https://shields.io)
![Environment](https://shields.io)
![Runtime](https://shields.io)
![License](https://shields.io)

**Transform your mobile device into an autonomous AI powerhouse by bringing the immense engineering capabilities of Google's Gemini agent directly to your terminal.**

</div>

---

## 📖 Overview
This repository offers a clean, production-grade deployment pipeline to run the **Gemini Command Line Interface (CLI)** natively inside Android environments. By pairing Termux with the Gemini 3-series architecture, you gain access to an autonomous agent capable of exploring directories, modifying code, parsing files, and running live scripts directly from your phone—no web browser or desktop infrastructure required.

## 📱 System Requirements
* **OS:** Android 7.0 or higher.
* **Architecture:** Optimized for ARM64 platforms (e.g., MediaTek Dimensity / Snapdragon).
* **Environment:** Termux Terminal.
* **Root Access:** **Not Required.**

---

## 🔗 Step 1: Secure Prerequisites & Links

Before setting up your terminal console, download the proper workspace client and configure your development credentials using the official endpoints below:

### 📦 Applications to Download
* **Official Termux Terminal Client:**  
  👉 [Download Latest Termux Client via F-Droid](https://f-droid.org)  
  *(Do **NOT** use the Google Play Store version; it is deprecated and will break your installation scripts).*
* **Alternative Direct Asset Package:**  
  👉 [Download via Termux GitHub Releases](https://github.com)

### 🔑 Authentication Links
* **Free Gemini Engine Token Access:**  
  👉 [Generate Free Workspace API Key on Google AI Studio](https://google.com)  
  *(Provides a generous tier allowing up to 1,000 requests per day for standard testing).*

---

## 🛠️ Step 2: System Installation Core Commands

Open your newly installed Termux environment. Copy and execute these commands **one by one** to update the underlying system architecture, download runtimes, and install the optimized core agent platform.

```bash
# 1. Initialize Android local file storage bridge access (Click 'Allow' on prompt)
termux-setup-storage
```

```bash
# 2. Re-synchronize software mirrors and apply system-wide package upgrades
pkg update && pkg upgrade -y
```

```bash
# 3. Deploy long-term support Node.js engine along with necessary native C/C++ compilation suites
pkg install nodejs-lts termux-api clang binutils build-essential python -y
```

```bash
# 4. Globally install the community-maintained, Termux-hardened Gemini CLI agent core
npm install -g @mmmbuto/gemini-cli-termux
```

---

## 🔑 Step 3: Local Environment Authentication Configuration

Inject your Google AI Studio token into your system shell profile. This step ensures that the agent connects and authenticates silently whenever invoked.

> ⚠️ **Important:** Replace `PASTE_YOUR_ACTUAL_API_KEY_HERE` inside the quotes with the alphanumeric key string generated in Step 1.

```bash
# 1. Map your secret token directly into your personal environment run profile
echo 'export GEMINI_API_KEY="PASTE_YOUR_ACTUAL_API_KEY_HERE"' >> ~/.bashrc
```

```bash
# 2. Inject forced compatibility flag to bypass headless terminal clipboard compilation errors
echo 'export CLIPBOARDY_FORCE_TERMUX=1' >> ~/.bashrc
```

```bash
# 3. Force reload system configurations to instantiate all newly saved parameters
source ~/.bashrc
```

---

## 🚀 Step 4: Starting and Running the Agent

To activate and continuously run your autonomous agent, choose the execution style that best matches your workflow below:

### Option A: Standard Interactive Session (Recommended)
Launches the full command center loop where you can chat, execute workflows, and issue system instructions manually.
```bash
gemini
```

### Option B: High-Velocity Agent Run Mode (YOLO Mode)
Bypasses manual prompt approval prompts. The agent will run scripts, debug code errors, and finish its plan fully autonomously until the task is complete.
```bash
gemini --yolo
```

### Option C: Instant Task Execution (Direct Run)
Pass a task directly to the agent from your standard Termux prompt. It will wake up, execute the agent loop, and shut down when finished.
```bash
gemini "Scrape the text contents of index.html and extract all links into a file called links.txt"
```

---

## 🧪 Step 5: Sandbox Smoke Test (Verification Blueprint)

Once your console interface drops into the active `gemini >` prompt, paste the following command string to verify the agent's file system traversal, code writing ability, and diagnostic loops:

```text
Create a new file named 'sys_info.py' that prints out the current date and time. Run the script using python, confirm it outputs correctly, and show me the contents. Do it all autonomously.
```

### 📋 Expected Functional Cycle:
1. **Plan & Write:** The agent spins up a system process to structure a clean `sys_info.py` file.
2. **Execute:** It natively invokes `python sys_info.py` inside your storage context.
3. **Verify:** The runtime terminal loops back, prints the raw code inside the chat console, and confirms successful evaluation.

---

## 👋 Thank You Note

Thank you for choosing this deployment workspace repository! If this framework successfully engineered an autonomous coding workspace directly onto your device, feel free to fork this project, submit pull requests for advanced modules, or leave a star on GitHub. Happy building!
