---
title: SecTrustKey
summary: Open-source firmware that turns the M5Stack Cardputer ADV (ESP32-S3) into a FIDO2 passkey, OpenPGP smart card, PIV card and TOTP authenticator, with every request approved on its own screen.
seoDescription: SecTrustKey, open-source FIDO2 passkey, OpenPGP, PIV and TOTP security key firmware for the M5Stack Cardputer ADV (ESP32-S3), with on-screen approval.
url: https://koustavmondal.com/SecTrustKey/
kind: firmware
linkLabel: Read the docs
os: M5Stack Cardputer ADV (ESP32-S3), used from Windows, macOS and Linux
license: AGPL-3.0
download: https://github.com/TakMashhido/SecTrustKey/releases/latest
category: Research
status: Live
date: 2026-11-22
tags: [FIDO2, Passkeys, OpenPGP, PIV, TOTP, Hardware security, ESP32-S3]
stack: [C++, ESP-IDF, TinyUSB, mbedTLS]
repo: https://github.com/TakMashhido/SecTrustKey
art: shield
screenshot: /images/apps/sectrustkey.webp
screenshotAlt: SecTrustKey on the Cardputer ADV, showing the home screen and a FIDO sign-in prompt for github.com with Approve and Refuse buttons
featured: true
---

## What it does

SecTrustKey is a **hardware security key with its own screen**. Every sign-in, signature and decryption shows the website and account first, and nothing happens until you press <kbd>Enter</kbd>.

- **Passkeys and security-key login.** WebAuthn passkeys and FIDO2/U2F with Ed25519, P-256, P-384 and P-521.
- **OpenPGP smart card.** On-device keys for GnuPG, SSH logins and verified Git commit signing.
- **PIV card and TOTP codes.** Smart-card certificates and live one-time codes with a countdown.
- **Keys encrypted at rest.** An optional startup passphrase seals the keys with PBKDF2 and AES-256-GCM.
- **Encrypted microSD backup.** Back up, verify and restore the whole key store.

## How to use it

1. Download the latest release and flash it with `esptool` or the browser flasher (about two minutes).
2. Plug the Cardputer into your computer. It appears as a FIDO2 key, a smart card and a keyboard.
3. Register it as a passkey or security key on any site that supports them, or generate OpenPGP keys for GnuPG.

The [documentation](https://koustavmondal.com/SecTrustKey/) covers installation, every feature, the security model, customisation and troubleshooting.

## Why I built it

My research is about trust that starts in hardware. Commercial security keys ask you to approve requests you cannot see. SecTrustKey shows each request on the device first, so you always know what you are signing.
