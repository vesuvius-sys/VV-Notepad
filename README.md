<div align="center">

<h1>VVNotepad</h1>

<b>A post-quantum notepad, vault and password manager for Windows.</b><br>
Simple. Portable. Private.

[![Platform](https://img.shields.io/badge/platform-x64%20%7C%20ARM64-blue?style=flat-square)](#download) [![License](https://img.shields.io/badge/license-closed--source%2C%20free-lightgrey?style=flat-square)](LICENSE) [![Network](https://img.shields.io/badge/network-none-brightgreen?style=flat-square)](#privacy--data-handling) ![Downloads](https://img.shields.io/badge/downloads-200+-blue?style=flat-square&logo=github)

<a href="#download">Download</a> · <a href="#about">About</a> · <a href="#features">Features</a> · <a href="#how-to-use">How to Use</a> · <a href="#privacy--data-handling">Privacy</a> · <a href="#faq">FAQ</a>

</div>

<!--
SCREENSHOTS: add your images to the repo (for example in a folder called "screenshots"),
then remove the arrows around this block and fix the file names.

<div align="center">
<img alt="Notes" title="Notes" src="screenshots/notes.png" width="47%"/>
<img alt="Vault" title="Vault" src="screenshots/vault.png" width="47%"/>
<img alt="Lock screen" title="Lock screen" src="screenshots/lock.png" width="47%"/>
<img alt="Themes" title="Themes" src="screenshots/themes.png" width="47%"/>
</div>
-->

---

## Download

<a href="https://github.com/vesuvius-sys/VV-Notepad/releases/latest"><img height="40px" alt="Download for Windows" title="Download for Windows" src="https://img.shields.io/badge/Download%20for%20Windows-latest%20release-blue?style=for-the-badge&logo=windows"/></a>

For Windows 10 or 11 (x64 or ARM64). No installer, no setup wizard: download the `.exe` from the latest release and run it.

> [!NOTE]
> You also need the free **.NET 8** runtime. The app will tell you if it's missing.

---

## About

Our notepad encrypts what you type before it ever touches disk. No accounts, no cloud, no online sync, locked with a password only you know. Quantum-resistant AES-256 encryption.

A simple, portable notepad and password manager that keeps your notes and logins safe on your PC.

Notes are encrypted with **AES-256-GCM**, the standard approved for protecting classified government data, and considered quantum-resistant. At setup, pick **Standard** or **Hardened** (adds Argon2id against password guessing).

No accounts, no cloud, no network code. Your password is never stored, and there is no recovery, by design.

Made by **Vesuvius Systems**.

---

<a name="features"></a>
<table>
<tr><th align="left"><h3>Features</h3></th><th align="left"><h3>Description</h3></th></tr>
<tr><td>🔒 <b>Password lock</b></td><td>AES-256-GCM, Standard or Hardened (Argon2id), with a password strength checklist at setup</td></tr>
<tr><td>🗝 <b>Password vault</b></td><td>Logins behind a second password prompt, each with its own icon (key, wallet, mail...) and color, a password generator and a self-clearing clipboard</td></tr>
<tr><td>⏱ <b>Auto-lock</b></td><td>After 15 idle minutes, on the tilde key, or when Windows locks or sleeps</td></tr>
<tr><td>🎥 <b>Streamer friendly</b></td><td>Hidden from most screen capture tools, switchable in the File menu</td></tr>
<tr><td>💾 <b>Automatic backup</b></td><td>An encrypted second copy after each save, plus daily zips (7 newest kept)</td></tr>
<tr><td>📤 <b>Export</b></td><td>Notes to TXT, vault to XML or TXT, only after your password (exports are not encrypted)</td></tr>
<tr><td>📑 <b>Multiple notes</b></td><td>Drag to reorder, rename, delete — each one encrypted separately</td></tr>
<tr><td>🖼 <b>Embedded images</b></td><td>Including animated GIFs, placed anywhere on the page, encrypted like your text</td></tr>
<tr><td>🎨 <b>Per-selection color/size</b></td><td>Highlight any text and change just its color or size — saved permanently</td></tr>
<tr><td>↩ <b>Real undo/redo</b></td><td>A whole sentence undoes at once, like Notepad or Word — plus a ~25s "big undo"</td></tr>
<tr><td>🌗 <b>Eleven themes</b></td><td>Switch instantly, no restart needed</td></tr>
</table>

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
No — VVNotepad is closed-source and free to use, with no EULA to sign. See the License tab.
</details>

---

## Troubleshooting

<details>

<summary>See details</summary>

### The app says .NET is missing

Install the free **.NET 8 Desktop Runtime** from Microsoft (choose x64 or ARM64 to match your PC), then start VVNotepad again.

### My notes or vault won't open or are missing

Close the app, then copy the contents of the `SecureNotepad_Backup` folder (see the FAQ) over the `SecureNotepad` folder and start the app again. Your password stays the same.

### Something else went wrong

If the app hit an error it wrote a `crash.log` file in the `SecureNotepad` folder. Open an [issue](https://github.com/vesuvius-sys/VV-Notepad/issues/new) and describe what happened. Don't paste your notes or password.

</details>

---

## Acknowledgements

- Graphics are drawn with [SkiaSharp](https://github.com/mono/SkiaSharp) and [OpenTK](https://github.com/opentk/opentk)
- Hardened mode uses [Konscious.Security.Cryptography](https://github.com/kmaragon/Konscious.Security.Cryptography) for Argon2id
- Made by Vesuvius Systems. Also check out [TWK3R](https://github.com/vesuvius-sys/TWK3R), our Windows privacy tool.
