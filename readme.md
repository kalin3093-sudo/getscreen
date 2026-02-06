Here’s a **Markdown-ready, copy-paste README.md section**.
Clean, structured, no hand-holding, and it explicitly documents the limitation so no one wastes time later.

---

```md
# NSSM Setup for getscreen_hotkeys.py

## ⚠️ Critical Limitation

This script uses the Python `keyboard` module to register global hotkeys.

- `keyboard` only works in an **interactive user session**
- Windows services (including NSSM services) run in **Session 0**
- Session 0 **cannot receive keyboard input**

**Result:**  
Running this script as an NSSM service will start successfully, but **hotkeys will never trigger**.

This is expected Windows behavior, not a bug.

If hotkeys are required, use **Task Scheduler (run at logon)** or split the logic into:
- a background service (no keyboard input)
- a user-session controller (hotkeys only)

---

## 1. Install NSSM

Download NSSM:
```

[https://nssm.cc/download](https://nssm.cc/download)

```

Extract to a permanent location, for example:
```

C:\nssm\

```

Use the 64-bit binary:
```

C:\nssm\win64\nssm.exe

````

---

## 2. Verify Python Environment

Confirm Python is installed:
```bash
python --version
````

Get the exact Python path:

```cmd
where python
```

Example:

```
C:\Python311\python.exe
```

Install required dependencies:

```bash
pip install keyboard psutil
```

---

## 3. Save the Script

Place the script in a stable location:

```
C:\scripts\getscreen_hotkeys.py
```

Avoid Desktop or temporary folders.

---

## 4. Create the NSSM Service

Open **Command Prompt as Administrator**.

Run:

```cmd
C:\nssm\win64\nssm.exe install GetscreenHotkeyService
```

---

## 5. Configure NSSM Settings

### Application Tab

* **Path**

  ```
  C:\Python311\python.exe
  ```

* **Arguments**

  ```
  C:\scripts\getscreen_hotkeys.py
  ```

* **Startup directory**

  ```
  C:\scripts
  ```

---

## 6. Service Details

### Details Tab

* Display name:

  ```
  Getscreen Hotkey Controller
  ```
* Startup type:

  ```
  Automatic
  ```

---

## 7. Log On Settings (Optional / Deprecated)

### Log on Tab

* Account:

  ```
  Local System account
  ```
* Option:

  ```
  Allow service to interact with desktop
  ```

> This does NOT enable keyboard input on modern Windows versions.

---

## 8. Install and Control the Service

Install:

```
Install service
```

Start:

```cmd
net start GetscreenHotkeyService
```

Stop:

```cmd
net stop GetscreenHotkeyService
```

---

## 9. Enable Logging (Recommended)

Edit the service:

```cmd
nssm edit GetscreenHotkeyService
```

### I/O Tab

* Stdout:

  ```
  C:\scripts\getscreen_stdout.log
  ```
* Stderr:

  ```
  C:\scripts\getscreen_stderr.log
  ```

Restart the service after saving.

---

## 10. Expected Behavior

* Service starts successfully
* Python script runs
* Hotkeys (`Shift+S`, `Shift+E`) do not trigger
* No errors are thrown

This is a Windows session isolation limitation.

---

## Recommended Alternative (Hotkeys Required)

Use **Windows Task Scheduler** instead of NSSM.

* Trigger: At log on
* Run only when user is logged in
* Run with highest privileges
* Action:

  ```
  C:\Python311\python.exe C:\scripts\getscreen_hotkeys.py
  ```

This approach supports `keyboard` hotkeys correctly.

---

## Summary

* NSSM is for background services
* Global hotkeys require a user session
* Mixing both results in silent failure
* This behavior is by design

```

---

If you want, I can also give you:
- a **Task Scheduler README section**
- a **service + hotkey bridge architecture diagram**
- a **refactored version of the script that actually makes sense as a service**

Just say what you want next.
```
