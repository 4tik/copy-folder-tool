# 📁 Folder Copy Tool (HTA)

A lightweight **Windows HTA (HTML Application)** tool for **copying folders**, **previewing contents**, and performing **basic Git operations** — all from a simple graphical interface.

Built using **HTML + CSS + VBScript**, this tool is ideal for developers, system admins, or power users who frequently manage folders and Git repositories on Windows.

---

## ✨ Features

### 📂 Folder Management
- Browse and select **Source** and **Destination** folders
- Preview folder contents (files & subfolders)
- Move **Up** one directory level
- Clear selected folder path
- Option to **clear destination folder before copy**
- Fast and reliable copy using **Robocopy**

### 🔁 Smart Copy
- Copies all files & subfolders (`/E`)
- Automatically replaces existing files
- Retry-safe copy (`/R:1 /W:1`)
- Confirmation dialog before copying

### 🧠 Remembers Last Paths
- Automatically saves last used **Source** and **Destination**
- Restores them on next launch using Windows Registry

### 🌱 Git Integration (Destination Folder Only)
- ✅ `Git Pull`
- ✅ `Git Status`
- ✅ `Git Push` (with commit message popup)
- Captures and displays Git command output

---

## 🖥️ Screenshots

> 📌 Place your screenshots inside a `screenshots/` folder in the project root.

### Main Application Window
![Main Window](/main-window.png)

---

## 🖥️ System Requirements

- Windows OS
- Git installed and available in `PATH`
- Robocopy (included by default in Windows)
- HTA enabled (default in Windows)

---

## 🚀 How to Use

1. Download or clone this project
2. Double-click the `.hta` file to launch
3. Select a **Source Folder**
4. Select a **Destination Folder**
5. (Optional) Check **Clear destination folder before copy**
6. Click **Copy**

### Git Operations
- Ensure the destination folder is a valid Git repository
- Use:
  - **Git Pull** → Pull latest changes
  - **Git Status** → View repo status
  - **Git Push** → Add, commit, and push changes

---

## ⚙️ Technical Details

- **UI:** HTML + CSS
- **Logic:** VBScript
- **Copy Engine:** Robocopy
- **Registry Path:**
