# Encrypted study files → Telegram Mini App

A personal Telegram Mini App, hosted for free on GitHub Pages. It lets me open my study files (lectures, assignments, drawings, reports) from my phone right inside my Telegram bot.

**Everything in this repository is encrypted.** You can't read the files here without the key.

## How it works

1. `sync.py` runs every 10 minutes on my PC from Windows Task Scheduler. It scans a local study folder.
2. Each new or changed file is encrypted with **AES-256-GCM** and saved under a random name in `d/`. The file list is encrypted into `index.bin`.
3. The script commits and pushes the encrypted files, and GitHub Pages serves them.
4. `index.html` is the Mini App. It gets the key once from the link of a button in my private bot chat and remembers it on the phone. It then decrypts the file list and the files **in the browser** with the Web Crypto API.

The key exists only on my PC and in that private button link. GitHub, and anyone browsing this repo, sees only random names and ciphertext.

## Tech

- **Python 3.12** with the `cryptography` library (AES-GCM), using HMAC to give files stable random names
- **Vanilla JS** with the Web Crypto API, plus the Telegram WebApp SDK
- **GitHub Pages** as free static hosting, synced by git

## Why

Telegram's built-in file sharing is clumsy for dozens of course files. This gives me a fast, searchable file browser on my phone, with no server and no cost. My files stay private even though the hosting is public.

---

### 🇷🇺 Кратко по-русски

Это зашифрованная синхронизация папки «Учёба» в Telegram Mini App через GitHub Pages. В интернет попадают только зашифрованные файлы со случайными именами. Ключ хранится только на ПК и в ссылке кнопки бота.
