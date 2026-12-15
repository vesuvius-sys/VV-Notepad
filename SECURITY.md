# Security Policy

VVNotepad is designed to protect your data privacy: your notes and logins are encrypted before they touch disk, and the app contains no networking code. But there can still be vulnerabilities.

If you discover a vulnerability, we would like to know about it so we can address it as quickly as possible.

## Supported versions

Security fixes are released for the **latest version** only. Please make sure you can reproduce the problem on the newest release.

## How to report

Please do the following:

* E-mail your findings to `vv-vesuvius@protonmail.com`
* Do not take advantage of the vulnerability or problem you have discovered
* Do not reveal the problem to others until it has been resolved
* Do provide sufficient information to reproduce the problem (version, Windows version, steps), so we can resolve it as quickly as possible
* Do not send real notes, passwords or vault contents. Use test data

## What we promise

* We will respond to your report with our evaluation and an expected resolution date
* If you have followed the instructions above, we will not take any legal action against you in regard to the report
* We will handle your report with strict confidentiality, and not pass on your personal details to third parties without your permission
* We will keep you informed of the progress towards resolving the problem
* In the public information concerning the problem reported, we will give your name as the discoverer of the problem (unless you desire otherwise)
* We strive to resolve all problems as quickly as possible, and we would like to play an active role in the ultimate publication on the problem after it is resolved

## Not a vulnerability

These are known and by design, so there is no need to report them:

* **No password recovery.** If you forget your password, your data can't be recovered
* **Exports are not encrypted.** The `.txt` and `.xml` files you export are plain text
* **Weak passwords.** A short or common password can be guessed. Use a long passphrase
* **Malware on your PC.** Keyloggers or malware running with your rights can read what you type or see while the app is unlocked
* **Note names and formatting.** Note names, text colors/sizes and image positions are stored unencrypted (see the FAQ)
