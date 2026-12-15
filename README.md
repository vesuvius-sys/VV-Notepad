# VVNotepad

**A post-quantum notepad, vault and password manager for Windows.**

[![Platform](https://img.shields.io/badge/platform-x64%20%7C%20ARM64-blue?style=flat-square)](#requirements) [![License](https://img.shields.io/badge/license-closed--source%2C%20free-lightgrey?style=flat-square)](#license) [![Network](https://img.shields.io/badge/network-none-brightgreen?style=flat-square)](#privacy--data-handling) ![Downloads](https://img.shields.io/badge/downloads-200+-blue?style=flat-square&logo=github)

VVNotepad encrypts what you type before it ever touches disk. No accounts, no cloud, no online sync — just notes and logins, locked with a password only you know. Quantum-resistant AES-256 encryption, with an optional Hardened mode.

VVNotepad is made by **Vesuvius Systems**.

[About](#about) · [Features](#features) · [How to Use](#how-to-use) · [Privacy & Data Handling](#privacy--data-handling) · [FAQ](#faq) · [License](#license)

---

## About

A simple, portable notepad and password manager that keeps your notes and logins safe on your PC.

Notes are encrypted with **AES-256-GCM**, the standard approved for protecting classified government data, and considered quantum-resistant. At setup, pick **Standard** or **Hardened** (adds Argon2id against password guessing). 

No accounts, no cloud, no network code. Your password is never stored, and there is no recovery, by design.

---

## Features

|                          |                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------- |
| 🔒 **Password lock**      | AES-256-GCM, Standard or Hardened (Argon2id), with a password strength checklist at setup |
| 🗝 **Password vault**     | Logins behind a second password prompt, each with its own icon (key, wallet, mail...) and color, a password generator and a self-clearing clipboard |
| ⏱ **Auto-lock**          | After 15 idle minutes, on the tilde key, or when Windows locks or sleeps              |
| 🎥 **Streamer friendly**  | Hidden from most screen capture tools, switchable in the File menu                    |
| 💾 **Automatic backup**   | An encrypted second copy after each save, plus daily zips (7 newest kept)             |
| 📤 **Export**             | Notes to TXT, vault to XML or TXT, only after your password (exports are not encrypted) |
| 📑 **Multiple notes**     | Drag to reorder, rename, delete — each one encrypted separately                       |
| 🖼 **Embedded images**    | Including animated GIFs, placed anywhere on the page, encrypted like your text        |
| 🎨 **Per-selection color/size** | Highlight any text and change just its color or size — saved permanently        |
| ↩ **Real undo/redo**     | A whole sentence undoes at once, like Notepad or Word — plus a ~25s "big undo"        |
| 🌗 **Eleven themes**      | Switch instantly, no restart needed                                                   |

---

## How to Use

1. Open the app and set a password. Type it again to confirm.
2. Start typing — your note saves itself, no need to hit save.
3. Click **[ + NEW NOTE ]** to add another note.
4. Right-click in a note to add a picture, or to change the color/size of selected text.
5. Next time you open the app, enter the same password to get back in.

---

## Privacy & Data Handling

**No network calls, ever.** No telemetry, no update pinging, no analytics, nothing sent anywhere. Every note is written only to your own machine.

Beyond your own password (which is never itself saved), VVNotepad has no servers, no accounts, and nothing on our end to collect anything. 🚫

---

## FAQ

<details>
<summary><b>What happens if I forget my password?</b></summary>
<br>
Your notes can't be recovered. This is intentional — a recoverable password would mean the encryption isn't really protecting anything.
</details>

<details>
<summary><b>Does closing the app save my notes?</b></summary>
<br>
Yes — notes save automatically as you type, and again on close.
</details>

<details>
<summary><b>Where are my notes and data stored?</b></summary>
<br>
Everything is in <code>%LocalAppData%\SecureNotepad</code> (usually <code>C:\Users\&lt;you&gt;\AppData\Local\SecureNotepad</code>):
<br><br>

| Path | What it is |
| ---- | ---------- |
| `Notes\` | Your notes, encrypted. Note names are visible as file names |
| `Notes\.salt`, `Notes\.marker` | Needed to unlock. Never delete them |
| `Notes\images\` | Your embedded pictures, encrypted |
| `vault.dat` | Your vault logins, encrypted |
| `*.fmt.txt`, `*.img.txt` | Text colors/sizes and image positions per note (not encrypted) |
| `theme.txt`, `order.txt`, `textcolor.txt`, `capture.txt` | Your settings |
| `crash.log` | Only created if the app hits an error |

Backups sit next to that folder: `SecureNotepad_Backup` (encrypted copy, updated after each save) and `SecureNotepad_Zips` (daily zips, 7 newest kept).
</details>

<details>
<summary><b>Does it use the Windows registry?</b></summary>
<br>
Not unless you turn on the optional right-click entry "Convert to secured note". It is for the current user only (no admin rights) and adds these keys, each with a <code>command</code> subkey:
<br><br>

```
HKCU\Software\Classes\SystemFileAssociations\.txt\shell\VVNotepadConvert
HKCU\Software\Classes\SystemFileAssociations\.md\shell\VVNotepadConvert
HKCU\Software\Classes\SystemFileAssociations\.log\shell\VVNotepadConvert
```

Turning the option off removes them. VVNotepad writes nothing else to the registry.
</details>

<details>
<summary><b>Can I move my notes to another PC?</b></summary>
<br>
Yes, copy the whole <code>SecureNotepad</code> folder (see above) to the same place on the other PC and unlock it with the same password. Copying only <code>Notes</code> would leave your vault and formatting behind.
</details>

<details>
<summary><b>How do I remove everything?</b></summary>
<br>
Turn off the right-click entry if you enabled it, delete the <code>.exe</code>, then delete the <code>SecureNotepad</code>, <code>SecureNotepad_Backup</code> and <code>SecureNotepad_Zips</code> folders.
</details>

<details>
<summary><b>Is the source code public?</b></summary>
<br>
No — VVNotepad is closed-source and free to use, with no EULA to sign.
</details>

---

## Requirements

Windows 10 or 11 (x64 or ARM64), with the free **.NET 8** runtime — the app will tell you if it's missing.

No installer, no setup wizard. Just run the `.exe`. Everything it saves is in your local AppData folder (see the FAQ), and the only registry entry is the optional right-click menu.

## License

Closed-source, free to use. No warranty, no support commitment — a personal project, maintained as time allows.
