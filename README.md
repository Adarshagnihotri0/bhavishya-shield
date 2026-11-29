# Bhavishya Shield

**Stops your private details from slipping into AI chats.** Paste a card number, an Aadhaar number or an API
key into ChatGPT, Claude or Gemini, and Shield catches it before it's sent. Pip, a small friendly helper, shows
you what he found and lets you decide: send it anyway, or take it out. Everything is checked on your own Mac.

### ⬇️ [Download Bhavishya Shield for Mac](https://github.com/Adarshagnihotri0/bhavishya-shield/releases/latest/download/Bhavishya-Shield.dmg)

macOS 11 or later · Google Chrome 116+ (Brave and Edge work too) · free for personal use

<p align="center"><img src="how-it-works.svg" alt="1: you paste text or attach a file in an AI chat. 2: Shield checks it on your Mac for card numbers, Aadhaar, PAN, passwords, API keys and your own rules; nothing leaves your computer. 3: Pip shows what he found and you choose Take it out or Send anyway." width="100%"></p>

## Install in 3 steps

1. **Open** the downloaded `Bhavishya-Shield.dmg`.
2. **Double-click "Install Bhavishya Shield".** It takes about a minute and asks no questions.
   - If your Mac says it can't check the app: right-click it → **Open** → **Open**.
   - If it asks to install "command line developer tools", click **Install**, wait, then double-click again.
3. **Add the Chrome helper (once).** Chrome opens on its Extensions page with the folder path already copied.
   Switch on **Developer mode** (top right) → **Load unpacked** → press **⌘⇧G**, **⌘V**, **Enter** → **Select**.

Pip says hi on chatgpt.com when everything works. Shield checks for updates and installs them by itself.

## What it catches

| | |
|---|---|
| **Money** | Payment card numbers, IBANs, UPI IDs, IFSC codes |
| **Identity** | Aadhaar, PAN, passport, Voter ID, ABHA health ID, GSTIN, US SSN, date of birth |
| **Contact** | Email addresses, Indian and international phone numbers, postal codes in addresses |
| **Secrets** | Passwords, API keys, AWS and Google Cloud keys, private keys, tokens, database URLs, `.env` secrets |
| **Your own** | Any word, pattern, file name or folder you add as a rule |

Numbers that have a checksum are checked properly, so random digits don't set it off: card numbers use Luhn,
Aadhaar uses Verhoeff, IBANs use mod-97 and GSTINs use their own check character. Placeholders such as
`your-api-key` or `xxxx` are ignored. For each rule you choose whether Shield should **warn**, **ask** or
**block**. Files you attach are checked too, including PDFs. To check images and scanned pages as well, install
Tesseract (`brew install tesseract`).

**Works on:** ChatGPT, Claude, Gemini, Perplexity, Grok, Qwen and Telegram Web.

## Private by design

Shield runs on your Mac. Your prompts and files are checked locally and never sent to us or to anyone else.
There's no account and no sign-in.

## Good to know

- **Remove it:** open the disk image again and double-click **"Uninstall Bhavishya Shield"**.
- **Already installed?** There's nothing to do. Shield updates itself, and your rules stay as they are.
- **Check your download:** each release lists `SHA256SUMS`. Run `shasum -a 256 Bhavishya-Shield.dmg` to compare.
- **Other downloads** are on the [releases page](https://github.com/Adarshagnihotri0/bhavishya-shield/releases/latest):
  the Chrome helper on its own, and the installer as a zip.
- **Questions, or Pro and Business plans:** [adarshagnihotri46@gmail.com](mailto:adarshagnihotri46@gmail.com).

---

Copyright © 2026 Adarsh Agnihotri. Free for personal use under the [license](LICENSE); no changes, copies or
products based on it. Bhavishya, Pip and their look are reserved: see [TRADEMARKS.md](TRADEMARKS.md). This
repository holds downloads only.
