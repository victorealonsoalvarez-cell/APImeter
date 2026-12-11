# APImeter Free — Sites landing page content (pre-launch draft)

**Status:** Not public. Do not activate download until official GitHub Release is public and installer tested from an anonymous session.

## Hero
**APImeter**
**Know what your OpenAI API usage costs.**

A small, local-first Windows utility for keeping an eye on provider-reported API spending—by key and project.

Primary action: **Download for Windows** (disabled until official release verified).

Secondary text: **Free • Windows x64 • OpenAI only • No separate Python installation**

## Features
- **API spending:** View official OpenAI organization-reported costs in USD.
- **Two registered keys:** Track up to two OpenAI reporting key IDs in the Free edition; replace a key manually without losing historical records.
- **Projects:** See costs grouped by provider project ID, with editable friendly project aliases.
- **Flexible checks:** Choose automatic refresh intervals in minutes, hours, or days; pause and resume checks.
- **Activity and history:** See reported activity and observed cost changes; data may arrive with a delay.
- **Visual CAP:** Compare spend to a user-defined target. APImeter does not block API requests or stop spending.
- **English and Spanish:** Change language from Settings.
- **Local-first:** App settings and authorized Admin API credentials are kept on the user's Windows device; credentials are Windows-protected where supported.

## Compatibility
| Requirement | Supported |
| --- | --- |
| Operating system | Windows x64 |
| AI service | OpenAI only, initially |
| API reporting authorization | OpenAI organization Admin API key with required reporting permissions |
| Separate Python runtime | Not required (bundled) |
| Internet access | Required for OpenAI reports and updates |
| macOS / Linux | Not supported in this release |
| Other providers (Gemini, Anthropic, etc.) | Not supported in this release |

**Important:** APImeter reads reported costs; amounts can be delayed and cannot be interpreted as an enforced spending limit. CAP is informational only.

## Download
Once the Founder approves a release and the repository is public, connect the single primary download button DIRECTLY to the setup executable:

`https://github.com/victorealonsoalvarez-cell/APImeter/releases/latest/download/APImeter-Setup.exe`

Keep this asset filename exactly `APImeter-Setup.exe` across releases. Confirm HTTP response delivers the installer rather than a release-page redirect or authentication wall. Verify without being signed in to GitHub.

## Safety and trust
- Verify the official installer filename, version, SHA-256 checksum, and update source against the published release.
- Because the installer may be unsigned at launch, Windows may display a security warning. Do not claim the installer is signed or SmartScreen-approved.
- No account or subscription required for the Free edition.
- Support and privacy links must be validated before site publication; do not invent contact details.

## Visual direction
Use the Founder-approved dark navy/cyan APImeter logo from `apimeter-assets.zip`, an authentic product screenshot (no fabricated analytics), responsive one-page layout, clean typography, and a single prominent download CTA. Do not create fake reviews, uptime guarantees, or unsupported cross-platform claims.

## Launch gate
Publish **only after** verifying the exact Windows installer, official GitHub release, anonymous direct download, and in-app update/restart on a test installation. The Founder authorized completing setup through working direct download from Sites, but any unreconciled build/security blockers must be reported rather than bypassed.
