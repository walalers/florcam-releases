# flor.cam — installers

This repository hosts the **installer downloads** for [flor.cam](https://flor.cam). Nothing else
lives here: no application source, no keys, no build tooling. Every release is published from a
verified local build.

**flor.cam** is the entire business desk for people who make things for a living — clients,
projects, invoices, real P&L, outreach, and a private AI assistant that runs on your own machine.
Buy it once and own it; your business data stays in an encrypted vault on your own computer.

**→ Downloads, pricing, and the full story: [flor.cam](https://flor.cam)**

## Releases

Get the latest installer from the [Releases page](../../releases/latest).

- **macOS** — Apple Silicon, `.dmg`
- **Windows** — 10/11 64-bit, `.exe`

Every release lists the **sha256** of each installer in its notes. If you want to be certain the
file you downloaded is the file that was published, check it:

```bash
shasum -a 256 flor.cam-1.0.0-arm64.dmg    # macOS
certutil -hashfile flor.cam-1.0.0.exe SHA256   # Windows
```

## First launch

The builds aren't code-signed yet — a solo studio, not a smokescreen. Signing and notarization
are next on the list.

- **macOS** — open the app once, then go to **System Settings → Privacy & Security** and click
  **Open Anyway**.
- **Windows** — click **More info → Run anyway**.

## Support

Questions, or something not working? **flor.support@proton.me**
