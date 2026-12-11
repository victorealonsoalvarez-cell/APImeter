# APImeter — distribution setup (private)

**Status:** Preparing a public Windows release. **Not published.**

## Product scope — APImeter Free v1.0
- Windows x64, standalone installer with bundled Python/Tcl/Tk runtime.
- OpenAI organization cost reporting; an authorized OpenAI Admin API credential is required.
- Two registered API-key reporting IDs; manual replacement preserves history.
- Project costs, editable project aliases, history, visual CAP indicators.
- Live/pause refresh with configurable intervals; English and Spanish.

OpenAI costs can be delayed. CAP indicators are informational and **do not block API spending**.

## Distribution architecture
- This is a **distribution repository**, not a home for private development source, user data, secrets, or administrative credentials.
- GitHub Releases hosts the approved `APImeter-Setup.exe`, `APImeter-release.zip`, `SHA256SUMS.txt`, and release notes.
- ChatGPT Sites hosts the public landing page, linking directly to the installer asset.
- Keep the installer filename `APImeter-Setup.exe` stable to maintain a durable direct-download URL.

**Proposed URL — inactive while the repo is private and no release exists:**

`https://github.com/victorealonsoalvarez-cell/APImeter/releases/latest/download/APImeter-Setup.exe`

## Before any public launch
1. Verify the exact Windows installer on a real Windows PC, including native install, uninstall, shortcuts/icon, and refresh.
2. Test the updater against a controlled GitHub release: download authenticity/integrity, close, update, automatic restart, preserved data and PAUSED state.
3. Check release assets for embedded API credentials, private logs, and other user data.
4. Review the actual final security assessment and decide how to address unsigned-installer/SmartScreen friction.
5. Verify the download URL and Sites landing page after Founder authorization.

## Founder gate
**Do not make this repository public or publish any release without explicit Founder approval.**

The current GitHub connector can write repository files but does **not expose GitHub Release creation or binary-asset upload actions**. Final release upload will require a supported alternative (e.g. GitHub UI or a Windows-side authorized build/release process).
