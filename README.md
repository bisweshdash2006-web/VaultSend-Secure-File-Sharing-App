 VaultSend: Secure File Sharing App

Send a file that locks itself and then disappears. VaultSend encrypts files before they leave your device, verifies the receiver with a one-time code, and deletes the file when its timer ends.

##Live demo-https://bisweshdash2006-web.github.io/VaultSend-Secure-File-Sharing-App/

Made by **Biswesh Dash**.

## Features

- **End-to-end encryption:** files are encrypted in the browser with AES-256-GCM. Only the person with the key can read them.
- **OTP authentication:** the receiver must enter a 6-digit one-time code. Three wrong attempts lock the file and delete it.
- **Automatic expiry:** the sender picks a time limit (30 seconds, 1 minute or 5 minutes). When it ends, the encrypted data is wiped.
- **Integrity check:** after decrypting, the app compares the file's SHA-256 fingerprint with the original.

## How it works

1. The sender picks a file. The browser creates a random 256-bit key and encrypts the file with AES-GCM.
2. The server only ever sees encrypted data. The key travels in the share link, and the OTP goes to the receiver by a separate channel (SMS or email).
3. The receiver enters the OTP. If it matches, the file is decrypted on their device and checked against its fingerprint.
4. When the timer ends, or after three wrong codes, the stored data is overwritten and removed.

## Tech used

- HTML, CSS and JavaScript (single file, no build step)
- Web Crypto API for AES-GCM encryption and SHA-256 hashing

## Works on every OS

VaultSend runs in any current browser (Chrome, Edge, Firefox, Safari, Brave) on Windows, macOS, Linux, Android and iOS. It is also an installable app (PWA):

- **Android / Windows / Linux / Mac (Chrome or Edge):** open the live demo and click the install icon in the address bar, or **Menu → Install app**.
- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**.

Encryption needs HTTPS or `localhost`, which GitHub Pages provides.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser. For install support, serve the folder instead, for example `python3 -m http.server` and open `http://localhost:8000`.

## Demo limitations

This version runs entirely in one browser tab, so nothing is uploaded and the OTP is shown on screen. A full deployment would add:

- A backend to store the encrypted file
- An SMS or email service to send the OTP
- Server-side deletion when the file expires

## License

MIT, Copyright (c) Biswesh Dash
