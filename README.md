# Sydeck Releases

Official public downloads for Sydeck Android and Windows builds.

The application source code is kept private. This repository contains only the
installable files, checksums, and update metadata needed by users and update
clients.

## Current beta downloads

These are pre-release builds intended for beta testing.

### Android — 0.3.4-beta.2

- [Download the Android APK](https://github.com/PVKAMBOJSOLUTIONS/SydeckReleases/releases/download/android-v0.3.4-beta.2/sydeck-android-0.3.4-beta.2.apk)
- [Release page and checksums](https://github.com/PVKAMBOJSOLUTIONS/SydeckReleases/releases/tag/android-v0.3.4-beta.2)

To install it, download the APK on the phone and open it. Android may ask you
to allow installs from the browser or file manager because the app is being
sideloaded rather than installed from an app store.

### Windows — 1.2.2-beta.2

- [Download the Windows installer](https://github.com/PVKAMBOJSOLUTIONS/SydeckReleases/releases/download/windows-v1.2.2-beta.2/SydeckSetup-1.2.2-beta.2.exe)
- [Release page and checksums](https://github.com/PVKAMBOJSOLUTIONS/SydeckReleases/releases/tag/windows-v1.2.2-beta.2)

Run the installer after verifying its checksum. Windows may show a User Account
Control prompt because installation requires administrator rights. SmartScreen
may also warn while the beta installer builds reputation; verify that the file
came from this repository and that its SHA-256 checksum matches before
continuing.

## Verify a download

Every versioned release includes a `SHA256SUMS.txt` file. Compare the hash in
that file with the downloaded installer or APK. Do not install the file if the
hash differs.

On Windows PowerShell:

```powershell
Get-FileHash .\SydeckSetup-1.2.2-beta.2.exe -Algorithm SHA256
Get-FileHash .\sydeck-android-0.3.4-beta.2.apk -Algorithm SHA256
```

On Linux:

```bash
sha256sum SydeckSetup-1.2.2-beta.2.exe
sha256sum sydeck-android-0.3.4-beta.2.apk
```

On macOS:

```bash
shasum -a 256 SydeckSetup-1.2.2-beta.2.exe
shasum -a 256 sydeck-android-0.3.4-beta.2.apk
```

## What the versions mean

Android and Windows have independent version numbers because they are separate
applications. An Android version and a Windows version with different numbers
can still be intended to work together.

Versions use this form:

```text
MAJOR.MINOR.PATCH
```

- **MAJOR** changes when compatibility or behavior changes significantly.
- **MINOR** changes when features are added.
- **PATCH** changes when fixes or small improvements are released.

A suffix such as `-beta.2` means the build is a pre-release. For the same base
version, a larger beta number is newer:

```text
1.2.2-beta.1 < 1.2.2-beta.2 < 1.2.2
```

A version without a beta suffix is a stable release.

Android also has an internal integer named `versionCode`. It always increases
so Android can determine whether one APK is newer than another. Users normally
only need the human-readable version such as `0.3.4-beta.2`.

## Release names in this repository

Android releases use tags beginning with `android-v`, for example:

```text
android-v0.3.4-beta.2
```

Windows releases use tags beginning with `windows-v`, for example:

```text
windows-v1.2.2-beta.2
```

The `android-latest` and `windows-latest` releases are rolling metadata
locations used for update discovery. They are not separate product versions.
For manual installation, use the versioned release pages and direct downloads
listed above.

## Security

Download Sydeck only from this repository or the official Sydeck website. Do
not install a file whose checksum does not match the checksum published with
the same release.

Signing keys, certificates, access tokens, and other private credentials must
never be attached to these releases.
