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

## 🔑 Step 1: Get Your Free API Key
Before installing, you need a Google AI Studio API key to authorize the CLI.
1. Navigate to **[Google AI Studio](https://aistudio.google.com/app/apikey)**.
2. Sign in and tap **Create API key**.
3. **Copy the key** to your clipboard. You will paste this into Termux later.

---

## 🚀 Step 2: One-Click Force Installation

Copy the entire block of code below and paste it directly into your Termux terminal. Press **Enter**. 
*(This script will automatically update your system, request storage permissions, install Node.js, and force-install the Gemini CLI in one seamless process.)*


### 1. Update System Packages
```
pkg update && pkg upgrade -y
```
### 2.Install Node.js
```
pkg install nodejs -y
```
if it prompts you type 
```
y
```
### 3.Install Gemini CLI Globally
```
npm install -g --force gemini-cli
```
### 4. Launching the agent
```
gemini
```
