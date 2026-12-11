# Hi, I'm Hanns Madrid (ByHannsMadrid) 👋

Developer & Linux open-source maintainer.  
🌐 **Homepage:** [dev-hanns.madrid.im](https://dev-hanns.madrid.im)  
📧 **Contact:** [dev-hanns@madrid.im](mailto:dev-hanns@madrid.im)

---

## Brave Browser AppImage Builders (`ByHannsMadrid`)

Unofficial, self-updating Linux AppImage builders for Brave Browser with automatic FUSE dependency installation, AppArmor sandbox profiles, GUI wizards, and portable `.config` profile persistence.

| Channel | Repository | One-Line Terminal Build |
| :--- | :--- | :--- |
| **Brave Stable** | [HannsMadrid/brave-appimage-builder](https://github.com/HannsMadrid/brave-appimage-builder) | `bash <(curl -s https://raw.githubusercontent.com/HannsMadrid/brave-appimage-builder/main/build-brave-appimage.sh)` |
| **Brave Beta** | [HannsMadrid/brave-beta-appimage-builder](https://github.com/HannsMadrid/brave-beta-appimage-builder) | `bash <(curl -s https://raw.githubusercontent.com/HannsMadrid/brave-beta-appimage-builder/main/build-brave-beta-appimage.sh)` |
| **Brave Nightly** | [HannsMadrid/brave-nightly-appimage-builder](https://github.com/HannsMadrid/brave-nightly-appimage-builder) | `bash <(curl -s https://raw.githubusercontent.com/HannsMadrid/brave-nightly-appimage-builder/main/build-brave-nightly-appimage.sh)` |

### Key Features
* **Portable Persistence:** Keeps bookmarks, extensions, and settings in an isolated `.config` folder right next to the `.AppImage`.
* **Zero-Config Sandboxing:** Automatically configures AppArmor rules and `libfuse2` across Debian/Ubuntu, Fedora, and Arch Linux.
* **GUI or CLI:** Includes both a `zenity` graphical installer (`gui-installer.sh`) and a `systemd` daily auto-updater (`setup-autoupdate.sh`).

> **Trademark Disclaimer:** These repositories are unofficial community projects (`ByHannsMadrid`) and are not affiliated with, endorsed by, or sponsored by Brave Software, Inc. "Brave" and the Brave logo are registered trademarks of Brave Software, Inc.
