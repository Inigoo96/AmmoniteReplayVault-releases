[🇪🇸 Español](README.md) | **🇬🇧 English**

# Ammonite Replay Vault

**Automatically saves your F2 recordings from The Isle: Evrima before the game deletes or overwrites them.** It runs in the background, on your own machine, with no account and no required connection. Then it helps you organize, protect and restore them.

> ⚠️ **Unofficial** tool. Not affiliated with The Isle, Afterthought LLC, Steam/Valve or any server.

---

## Download

Go to the **[Releases](../../releases)** tab and download the latest installer (`AmmoniteReplayVault-Setup-x.y.z.exe`).

- For **Windows 11, 64-bit**.
- **No** administrator rights needed (it installs just for your user).
- ⚠️ **Download it only from here**, this GitHub page. Don't trust copies from other sites.

### The Windows warning (SmartScreen)

When you open the installer, Windows will show a blue screen like *"Windows protected your PC"*. **This is normal**: it appears for almost every small app that isn't yet signed with a paid certificate. It doesn't mean anything is wrong.

👉 Click **"More info"** and then **"Run anyway"**.

If you want to make sure the file hasn't been tampered with, you can check its SHA-256 hash (the `.sha256` is next to the installer in each release). In PowerShell:

```powershell
Get-FileHash .\AmmoniteReplayVault-Setup-0.1.0.exe -Algorithm SHA256
```

It must match the hash published in the release.

You can also check the installer's analysis on **[VirusTotal](https://www.virustotal.com/gui/file/48f7ff6068192970f6b66b053cd6a62e8f607bfcf2160fa3ddd380db443ab6a3)**. Since it isn't signed with a paid certificate, a heuristic/ML engine may raise an isolated false positive; the mainstream antivirus engines (Microsoft Defender, Kaspersky, BitDefender, ESET…) report it clean.

---

## Updates

The app checks for a new version on its own and tells you inside the app: **you update with one click, no manual reinstall**. You can turn that check off during first-time setup or in Settings.

---

## Found a bug or have an idea?

Let us know in the **[Issues](../../issues/new/choose)** tab. The more detail (your Windows version, what you were doing, what you expected), the easier it is to fix. You can attach the diagnostic the app can export from Settings (it does not include the contents of your recordings).

---

## Privacy

Your recordings and your data **stay on your machine**. The app doesn't upload your replays anywhere and doesn't ask for an account. Recordings contain other players' data (names, SteamIDs), so handle them with care when sharing.

## License

**Free, closed-source** software. It can be used and shared for free; it may not be sold, modified, redistributed changed or decompiled. No warranty. The full text (`LICENSE.txt`) is shown during installation.
