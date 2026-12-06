### TAP Wallet browser extension (manual install)

Download the latest build [from here](https://github.com/Trac-Systems/tap-wallet-extension-release/releases/latest) (current: [TAP-Wallet-1.0.50-extension.zip](https://github.com/Trac-Systems/tap-wallet-extension-release/releases/download/1.0.50/TAP-Wallet-1.0.50-extension.zip)).

This is the same build that is waiting for review in the Chrome Web Store. Once the store version is live, switch to it.

### Install

1. Download the zip and unzip it into a folder you keep. The browser loads the wallet from that folder, so don't delete or move it.
2. Open the extensions page:
   - Chrome: `chrome://extensions`
   - Brave: `brave://extensions`
   - Edge: `edge://extensions`
3. Turn on **Developer mode** (top right in Chrome and Brave, left side in Edge).
4. Click **Load unpacked** and select the unzipped folder (the one that contains `manifest.json`).
5. Pin TAP Wallet to the toolbar from the puzzle-piece menu.

### Good to know

- **Your wallet:** a manually installed extension doesn't share data with the store version. Restore your wallet with your recovery phrase, or create a new one.
- **Store version installed too:** turn the store version off while you use this one, so websites talk to only one TAP Wallet.
- **Updating:** unzip the new version into the same folder (replace the files), then click the reload icon on the TAP Wallet card in the extensions page. Your wallet stays.
- **Developer mode notice:** Chrome may remind you that a developer-mode extension is installed. That is expected for a manual install.

### Verify the download

SHA-256 of `TAP-Wallet-1.0.50-extension.zip`:

```
6b22c3bc118ffd6049b821dbaaaf9316b2d612a65a2d346ac8fff1ea17f68e06
```

macOS / Linux: `shasum -a 256 TAP-Wallet-1.0.50-extension.zip` · Windows: `certutil -hashfile TAP-Wallet-1.0.50-extension.zip SHA256`
