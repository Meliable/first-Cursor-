# Dev Environment Setup — Cursor IDE + Claude Code + Codex

A walkthrough of the tools I installed and the steps I completed for this assignment.

---

## 🛠️ Tools Installed

| Tool | Purpose |
|------|---------|
| **Cursor IDE** | AI-powered code editor built on VS Code |
| **Claude Code** (Cursor Extension) | Anthropic's AI coding assistant integrated into Cursor |
| **Codex** (Cursor Extension) | OpenAI's code model extension for Cursor |
| **Git** | Version control to manage and push code to GitHub |

---

## ✅ Steps Completed

### 1. Installed Cursor IDE
- Downloaded Cursor from [https://cursor.com/](https://cursor.com/)
- Ran the installer and launched the app
- Cursor is built on top of VS Code, so the interface felt familiar

### 2. Added the Claude Code Extension
- Opened the Extensions panel in Cursor (`Ctrl+Shift+X` / `Cmd+Shift+X`)
- Searched for **"Claude Code"**
- Installed the extension and logged in with my Anthropic account

### 3. Added the Codex Extension
- In the same Extensions panel, searched for **"Codex"**
- Installed the extension and completed the login flow

### 4. Created a Public GitHub Repository
- Logged into [https://github.com/](https://github.com/)
- Clicked **New Repository**, named it, set visibility to **Public**
- Initialized with a README (later replaced with this file)

### 5. Opened the Repository in Cursor
- Cloned the repository locally using:
  ```bash
  git clone https://github.com/<your-username>/<your-repo>.git
  ```
- Opened the cloned folder in Cursor via **File → Open Folder**

### 6. Created This README.md
- Created a new file named `README.md` in the root of the project
- Wrote this documentation describing tools, steps, and issues

### 7. Committed and Pushed to GitHub
- Staged, committed, and pushed using:
  ```bash
  git add README.md
  git commit -m "Add README with setup documentation"
  git push origin main
  ```

---

## ⚠️ Issues Encountered & How I Solved Them

### Issue 1: Claude Code login not completing
**Problem:** After clicking "Log in" in the Claude Code extension, the browser opened but the extension didn't detect the successful login.  
**Solution:** Restarted Cursor after logging in through the browser. On relaunch, the extension recognized the authenticated session.

### Issue 2: Git push rejected (non-fast-forward error)
**Problem:** Running `git push` returned an error because the remote had changes (the auto-generated README) that my local copy didn't have.  
**Solution:** Ran `git pull --rebase origin main` first to sync the remote changes, then pushed successfully.

### Issue 3: Cursor defaulting to wrong Python interpreter
**Problem:** Cursor was using the system Python instead of a virtual environment, causing import errors in an unrelated test script.  
**Solution:** Used `Ctrl+Shift+P` → **"Python: Select Interpreter"** to point Cursor to the correct `.venv` interpreter.

---

## 📎 Notes

- Cursor's AI features (including Claude Code) work best when you open a full project folder rather than individual files.
- Both Claude Code and Codex can be active at the same time — they don't conflict.
- Make sure your GitHub repo is set to **Public** so the link is accessible without login.