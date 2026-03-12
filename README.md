# Short-Cut-WebApp

# Open Website with Specific Chrome Profile (Windows 10)

This guide explains how to create a **desktop shortcut that always opens a website with a specific Google Chrome profile**, even if another profile is already running.

Example use case:

* Open **WhatsApp Web** with a work profile
* Open another website with a personal profile

---

# Requirements

* Windows 10
* Google Chrome installed

Chrome default path:

```
C:\Program Files\Google\Chrome\Application\chrome.exe
```

---

# Step 1: Find Your Chrome Profile Name

1. Open Google Chrome with the profile you want.
2. In the address bar type:

```
chrome://version
```

3. Look for **Profile Path**.

Example:

```
C:\Users\User\AppData\Local\Google\Chrome\User Data\Profile 1
```

Your profile name here is:

```
Profile 1
```

Other possible names:

```
Default
Profile 1
Profile 2
Profile 3
```

---

# Step 2: Create a Desktop Shortcut (Important)

1. Right-click on the **Desktop**
2. Click **New → Shortcut**
3. In the **Location** field paste:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 1" --new-window https://web.whatsapp.com
```

4. Click **Next**
5. Name the shortcut

Example:

```
WhatsApp Work
```

6. Click **Finish**

---

# Step 3: (Optional) Open Website as App Window

If you want the website to behave like a **standalone application**, use:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 1" --app=https://web.whatsapp.com
```

This removes:

* Tabs
* Address bar
* Browser UI

It looks like a **native app window**.

---

# Step 4: Verify Shortcut Type

Right-click the shortcut → **Properties**

Make sure it shows:

```
Type of file: Shortcut (.lnk)
```

If it shows:

```
Internet Shortcut (.url)
```

Delete it and recreate the shortcut using **New → Shortcut**.

---

# Example Commands

Open WhatsApp Web:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 1" --app=https://web.whatsapp.com
```

Open Gmail:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 2" --app=https://mail.google.com
```

Open ChatGPT:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 3" --app=https://chat.openai.com
```

---

# Useful Chrome Flags

| Flag                  | Description                     |
| --------------------- | ------------------------------- |
| `--profile-directory` | Choose Chrome profile           |
| `--new-window`        | Open site in new browser window |
| `--app`               | Open site like a desktop app    |

---

# Example Full Target

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --profile-directory="Profile 1" --app=https://web.whatsapp.com
```

---

# Result

Now your shortcut will:

* Always open the website
* Use the correct Chrome profile
* Work even if another profile is already open
* Optionally run like a standalone app

---

# Done

You now have profile-specific web apps on Windows.
