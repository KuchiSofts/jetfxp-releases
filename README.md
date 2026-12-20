# JetFXP releases

Downloads of JetFXP, a fast FTP, FTPS, SFTP and FXP desktop client for Windows.

This repository holds only the released programs and their signed update information. The source code is not
published here.

## Download

Open the [latest release](https://github.com/KuchiSofts/jetfxp-releases/releases/latest) and take one of:

- `JetFXP-<version>-Setup.exe`: installs JetFXP for your Windows account;
- `JetFXP-<version>-win64-portable.zip`: unpack anywhere and run `JetFXP.exe`, nothing is installed.

Versions marked *Pre-release* are beta versions. The program is not code-signed yet, so Windows SmartScreen may
warn the first time you start it.

Check a download against `SHA256SUMS-<version>.txt` of the same release:

```powershell
Get-FileHash .\JetFXP-<version>-Setup.exe -Algorithm SHA256
```

## Updates

JetFXP checks this repository for new versions (Help > Check for New Version). Every update is described by a
manifest signed with the project's Ed25519 key, which is built into the program; JetFXP refuses a manifest that
is not signed with it, an older manifest than one it has already seen, and any file whose size or SHA-256 does
not match. The signing key is never stored on GitHub.

Channels: `stable` (the default) and `beta`, chosen in Options > Updates. Beta versions come out about once a
week, stable versions about every two weeks, security fixes at once.

## Problems and ideas

- Bugs: [open a bug report](https://github.com/KuchiSofts/jetfxp-releases/issues/new/choose). Please use demo
  data only, never real host names, passwords or keys.
- Security problems: report them privately, see [SECURITY.md](SECURITY.md).

## License

JetFXP is proprietary software, copyright KuchiSofts, all rights reserved. Each release contains its license
notice (`LICENSE.txt`) and the licenses of the third-party components it includes.
