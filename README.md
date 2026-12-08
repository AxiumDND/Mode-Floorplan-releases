# Mode Floorplan releases

This repository is the public release feed for Mode Floorplan. It publishes installers and the [electron-updater](https://www.electron.build/auto-update) metadata that packaged desktop builds check. Application source is in [AxiumDND/FloorplanV2](https://github.com/AxiumDND/FloorplanV2).

## Download

Get the newest build from the GitHub Releases page:

**[github.com/AxiumDND/Mode-Floorplan-releases/releases](https://github.com/AxiumDND/Mode-Floorplan-releases/releases)**

The current stable desktop release is also at [releases/latest](https://github.com/AxiumDND/Mode-Floorplan-releases/releases/latest).

## Supported platforms

Stable releases (tags such as `v1.32.16`) each include:

| Platform | Files |
| --- | --- |
| Windows | `Mode-Floorplan-Setup-<version>.exe` (NSIS installer) and `Mode-Floorplan-Setup-<version>.exe.blockmap` |
| Linux | `Mode-Floorplan-<version>.AppImage` and `Mode-Floorplan-<version>.deb` |

Android debug builds are separate prereleases, tagged `v<version>-android-debug`. Each one ships a sideloadable `Mode-Floorplan-<version>-debug.apk` for Android 10 and later. Those prereleases are for tablet testing. The desktop latest release, and its updater files, stay on the stable tag.

## Auto-update

Packaged Windows and Linux builds use electron-updater with the GitHub provider pointed at this repository (`owner: AxiumDND`, `repo: Mode-Floorplan-releases`, stable releases only). The feed configuration is in FloorplanV2 (`package.json` `build.publish` and `dev-app-update.yml`).

Each stable release uploads the metadata those clients read:

- `latest.yml` describes the Windows installer. It names `Mode-Floorplan-Setup-<version>.exe`. The `.exe.blockmap` asset is the differential-update map for that installer.
- `latest-linux.yml` describes the Linux packages. The file it installs is `Mode-Floorplan-<version>.AppImage`. The `.deb` is listed in the same file for a manual install.

The updater follows the latest non-prerelease tag. Android debug prereleases do not carry `latest.yml` or `latest-linux.yml`, so they stay off the desktop update channel.

## Source

[https://github.com/AxiumDND/FloorplanV2](https://github.com/AxiumDND/FloorplanV2)
