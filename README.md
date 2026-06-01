# DipTalk Release Files

This repository is used only as a download location for DipTalk desktop release
artifacts. It does not contain application source code, build configuration,
development documentation, or any files required to modify the DipTalk
application.

The files published here are intended for the Electron auto-update flow used by
DipTalk. A release normally contains 5 generated files, such as installer
packages, update metadata, and blockmap files. These files allow the Electron
application to check for a newer version, download the required update package,
and verify the update data before installation.

This repository should be treated as a static release distribution repository.
Its purpose is to make the generated DipTalk update files publicly available to
the desktop application and to users who need to download the latest release.

There is no runnable code in this repository.

Expected contents:

- DipTalk application installer or package file.
- Update metadata file used by Electron auto-update.
- Blockmap file for differential updates.
- Additional platform-specific release package.
- Additional platform-specific blockmap or metadata file.

Do not use this repository for development, issue reproduction, source review,
or local builds. The real DipTalk application code is maintained separately.
