# Ymac Player v1.1.1 — Release Notes

**Ymac Player v1.1.1** restores **My Favorite Playlists** loading after YouTube Music migrated the Home *Speed dial* shelf to its new Wiz (`<ytmusic-grid-carousel-shelf>` / `<yt-lockup-view-model>`) architecture.

---

## 🌟 What's New in v1.1.1

- **📌 Wiz Speed Dial Pinned Playlists Support:** Parses pinned favorite playlists directly from YouTube Music's new `<ytmusic-grid-carousel-shelf>` (`componentProps.data()` / `rawProps.data()`) using language-independent `KEEP` / `PIN` badge icons instead of legacy `href` / localized text scraping, fixing the stuck *"Loading..."* state in **My Favorite Playlists**.
- **🛡 Resilient DOM Fallback & Personal Mix Support:** Adds a DOM fallback for `<yt-lockup-view-model>` cards (resolving playlist IDs via `button-view-model` menu metadata or `<ytmusic-guide-entry-renderer>` data), supports pinned `RDTMAK` personal mixes, and prevents browsing `/library/playlists` in the embedded web view from overwriting loaded favorite playlists.
- **🧭 Cleaner Guide Detection:** Avoids unnecessary sidebar drawer toggling when Wiz Speed Dial or guide entry data is already present in the DOM.
- **🧪 Expanded Automated Test Suite (`Tests/run_tests.sh`):** Updated to **1,071 passing assertions** (626 App + 445 Widget), including integration tests for Wiz Speed Dial pinned extraction, album/unpinned filtering, and DOM fallback resolution.

---

## 📥 Downloads & Assets

| Asset | Format | Description |
| :--- | :--- | :--- |
| **`YmacPlayer-1.1.1.dmg`** | Apple Disk Image | Drag-and-drop installer for macOS 14+ |
| **`YmacPlayer-1.1.1.zip`** | Compressed Archive | Portable standalone `.app` bundle |
| **`SHA256SUMS.txt`** | Text | Cryptographic checksums for verifying asset integrity |

---

## 💻 System Requirements

- **Operating System:** macOS 14.0 or later.
- **Architecture:** Apple Silicon (`arm64`) & Intel compatible.

---

## 🛠 Installation Instructions

1. Download **`YmacPlayer-1.1.1.dmg`** (or `YmacPlayer-1.1.1.zip`) from Assets below.
2. Double-click the `.dmg` file and drag **Ymac Player.app** into your **Applications** folder.
3. Open Terminal and run this one-time command (to clear Apple Gatekeeper quarantine on open-source binaries):
   ```bash
   xattr -cr /Applications/YmacPlayer.app
   ```
   *(Alternatively: Right-click `YmacPlayer.app` in Finder and select **Open**).*
4. Launch **Ymac Player**, click the menu bar icon, and click **Login** to connect your YouTube Music account!

---

## 🎛 Adding Desktop Widgets

1. Right-click your macOS desktop and select **Edit Widgets...** (or open Notification Center and click **Edit Widgets**).
2. Search for **Ymac Player** in the widget gallery.
3. Drag either the **Small** or **Medium** widget onto your desktop.
4. Enjoy instant interactive playback control!

---

## 📋 Changelog History

- **v1.1.1:** Fixed **My Favorite Playlists** loading on YouTube Music's new Wiz Speed Dial (`ytmusic-grid-carousel-shelf` / `yt-lockup-view-model`) layout, added DOM fallback and `RDTMAK` mix support, and expanded the test suite to 1,071 checks.
- **v1.1.0:** Added YouTube Music Wiz/ShadyDOM playback controls, deduplicated AV counterpart queue items, persistent playlist selection, non-expiring signing, and automated test suite.
- **v1.0.0:** Initial public release of Ymac Player with menu bar popover, interactive desktop widgets, App Group IPC, and 10 languages.
