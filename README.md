# Schemline — Release Downloads

Public mirror for Schemline installer artifacts. The product source code is
maintained in a private repository — this repo exists so customers can
download Windows / macOS / Linux installers without a GitHub account.

## Downloads

**Latest:** https://github.com/Schemline-IC/schemline-releases/releases/latest

Pick the installer for your platform:

| Platform | Asset |
|---|---|
| Windows 10/11 | `Schemline-Setup-vX.Y.Z.exe` (per-user installer, no admin required) |
| macOS (Apple Silicon) | `Schemline-vX.Y.Z.dmg` |
| Linux (x86_64) | `Schemline-vX.Y.Z-x86_64.AppImage` (`chmod +x` then run) |

## First launch

You will need an activation key (format `SCHM-XXXX-XXXX-XXXX`). Request one
at [schemline.com](https://schemline.com) or via your existing contact.

### First-launch security warnings (no code-signing in v1)

- **Windows:** SmartScreen will say "Windows protected your PC." Click
  **More info** → **Run anyway.**
- **macOS:** Gatekeeper will say the app "can't be opened because Apple
  cannot check it for malicious software." Right-click the app →
  **Open** → confirm.
- **Linux:** `chmod +x Schemline-*.AppImage` then `./Schemline-*.AppImage`.

These warnings are expected for the early-access builds. Code-signed
binaries will arrive in a later release.

### macOS-specific note (v0.1.0)

v0.1.0 on macOS does not bundle a SPICE simulator. After installing
Schemline, run:

```
brew install ngspice
```

Then restart Schemline. (Windows and Linux installers bundle ngspice
already.) macOS bundling will resume in v0.1.1.

## Support

For questions, bug reports, or activation help, contact
[hello@schemline.com](mailto:hello@schemline.com).
