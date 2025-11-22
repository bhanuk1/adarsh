
# Adarsh Bal Vidya Mandir (ABVM) School App

A comprehensive school management system built with React, TypeScript, and Firebase.

## ▶️ Quick Start (Windows) - Recommended

**Just double-click the `run_app.bat` file!** 

It will automatically:
1. Install necessary libraries (`npm install`).
2. Start the application server.
3. Bypass common PowerShell permission errors.

---

## 🔴 Troubleshooting Common Errors

### 1. `npm : File ... npm.ps1 cannot be loaded`
If you see this error in PowerShell:
> "cannot be loaded because running scripts is disabled on this system"

**Fix:**
- Use the **`run_app.bat`** file provided above.
- OR, open **Command Prompt (cmd)** instead of PowerShell and run commands there.
- OR, run this command in PowerShell to allow scripts: `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process`

### 2. "Insufficient permissions" in AI Editor
If you cannot push to GitHub from the online editor:
1. Download the project files.
2. Double-click **`setup_github.bat`**.
3. Paste your GitHub URL when asked.

---

## 🛠️ Manual Terminal Setup (Mac/Linux/Windows)

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Run App:**
   ```bash
   npm run dev
   ```

3. **GitHub Upload:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <YOUR_REPO_URL>
   git push -u origin main
   ```

## Features
- **Principal Dashboard:** Manage students, teachers, fees, payroll, notices, and gallery.
- **Teacher Dashboard:** Mark attendance, upload homework, enter exam marks, apply for leave.
- **Parent/Student Dashboard:** View homework, pay fees online, view results, download marksheets (PDF).
