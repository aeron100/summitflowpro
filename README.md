# SummitFlow Pro

**Native macOS conference room scheduling and agenda optimization for professional event planners.**

SummitFlow Pro helps you configure conference constraints, import session data from CSV, optimize session-to-room and time assignments, review and edit the resulting agenda, and export polished planning outputs — all on your Mac, with your data staying on your Mac.

This repository is the **public download landing page**. The application source and release pipeline live in a separate private repository.

> 🚧 **First public release coming soon.** The macOS download links below go live when `v1.0.0` is published; the iPhone and iPad apps follow on the App Store and TestFlight.

---

## Download for macOS

**[⬇ Download the latest version (.dmg)](https://github.com/aeron100/summitflowpro/releases/latest)**

The link above always points to the most recent release. On the release page, download the `SummitFlowPro.dmg` asset under **Assets**.

> Direct latest-asset URL (once a release is published):
> `https://github.com/aeron100/summitflowpro/releases/latest/download/SummitFlowPro.dmg`

---

## Install

1. **Download** the `.dmg` from the link above.
2. **Open** the downloaded `.dmg` file (double-click it). A window will appear showing the **SummitFlow Pro** app and an **Applications** shortcut.
3. **Drag** the **SummitFlow Pro** icon onto the **Applications** folder shortcut.
4. **Eject** the disk image (click the eject button next to it in Finder, or drag it to the Trash).
5. **Open** SummitFlow Pro from your Applications folder or Launchpad.

### No right-click “Open” needed

SummitFlow Pro is **signed with an Apple Developer ID and notarized by Apple**. That means the very first launch is a normal **one-click Open** — macOS verifies the app silently in the background and lets it run.

You do **not** need to right-click → Open, and you will **not** see the “unidentified developer” or “cannot be opened because Apple cannot check it for malicious software” warning that appears with unsigned apps. If you ever see such a warning, the download is incomplete or corrupted — re-download from the official release page above and verify the checksum (below).

---

## System requirements

- **macOS 14.0 (Sonoma) or later**
- **Apple silicon (M-series) and Intel Macs** are both supported (universal build)
- Roughly 100 MB of free disk space

No internet connection is required to run the app. SummitFlow Pro is **local-first** (see Privacy below).

---

## Verify the download (SHA-256 checksum)

Each release includes the SHA-256 checksum of the `.dmg` in the release notes (and as a `SummitFlowPro.dmg.sha256` asset). To confirm your download is authentic and undamaged, run this in **Terminal** against the file you downloaded:

```sh
shasum -a 256 ~/Downloads/SummitFlowPro.dmg
```

Compare the printed hash to the **SHA-256** value listed in that version's release notes on the [Releases page](https://github.com/aeron100/summitflowpro/releases). If they match exactly, your download is verified. If they differ, delete the file and download it again.

---

## iOS & iPadOS

SummitFlow Pro is also built as a **universal iPhone and iPad app** (iOS / iPadOS 17.0 or later) from the same codebase.

- **App Store:** _Coming soon_ — `<APP_STORE_URL — OPEN: paste the App Store product page link once the app is approved>`
- **TestFlight (beta):** _Coming soon_ — `<TESTFLIGHT_PUBLIC_LINK — OPEN: paste the public TestFlight invitation link once the beta is live>`

The App Store release requires a manual “Submit for Review” step in App Store Connect and Apple review approval, so these links will be added here once they are live.

---

## Privacy — local-first, no telemetry

SummitFlow Pro is designed to be **private by default**:

- Your conference data, imported CSVs, and generated agendas are stored **locally on your device**.
- The app does **not** send analytics, usage tracking, or telemetry to us or any third party.
- The app contains **no advertising and no account requirement** to plan, optimize, and export.

Your planning data is yours.

Read the full [Privacy Policy](PRIVACY.md).

---

## Changelog

Release-by-release notes, including the SHA-256 checksum for each `.dmg`, are published on the **[Releases page](https://github.com/aeron100/summitflowpro/releases)**.

---

## Support

For questions or issues, please open an issue on this repository or contact the SummitFlow Pro team.

---

_SummitFlow Pro is an independent macOS and iOS application. Apple, macOS, iOS, iPadOS, App Store, and TestFlight are trademarks of Apple Inc._
