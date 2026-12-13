# Aava for Mac

A native WebKit browser for people who organize their work in a sidebar. Bring over the Arc Spaces you use, keep sign-ins separate, and pick up where you left off.

[**Download Aava 0.3.0 for Apple Silicon**](https://github.com/jesseglab/aava/releases/download/v0.3.0/Aava-0.3.0-build161-macos-arm64.dmg) · [Release notes and checksums](https://github.com/jesseglab/aava/releases/tag/v0.3.0) · [Watch the intro](https://github.com/jesseglab/aava/releases/download/v0.3.0/First-launch.mp4)

**Build 161** requires macOS 14 or later. Extensions require macOS 15.4 or later. Geeklab Oy signed the app and installer with Developer ID. Apple notarized both.

![Aava showing a Studio Space with folders, open tabs and recent pages](docs/media/0.3.0/01-Aava.png)

## Make the switch one Space at a time

Choose **Import from Arc** on the welcome screen. Pick the Spaces you want. Aava copies their tabs, pins and folders and leaves your Arc sidebar intact. You can import the remaining Spaces later. Sign in to sites again and use **Review extensions** to check compatible extensions before you install them. Some extensions and settings cannot transfer.

<table>
<tr>
<td width="50%"><img src="docs/media/0.3.0/02-Arc-import.png" alt="Selecting two of three Arc Spaces to import"></td>
<td width="50%"><img src="docs/media/0.3.0/03-Customize.png" alt="Choosing a Space name, palette, icons and search engine"></td>
</tr>
<tr><td>Choose which projects to bring along.</td><td>Give each Space its own look.</td></tr>
</table>

## Get back to your work

- **Spaces** keep work and personal sign-ins, tabs and saved folders separate.
- **Split views** let you read a reference while you write on the other side.
- **Workbar** keeps messages and meeting notes beside the current page.
- **Tab memory** keeps eight recent background tabs loaded. Aava waits at least 30 minutes before putting other eligible tabs to sleep. WebKit and macOS can still reclaim memory.

## Install Aava

1. Download the [disk image](https://github.com/jesseglab/aava/releases/download/v0.3.0/Aava-0.3.0-build161-macos-arm64.dmg).
2. Open it and drag Aava into Applications.
3. Open Aava from Applications. Select **Start browsing** for a fresh start or **Import from Arc** to bring over your Spaces.

If you use an older Chromium preview, back up your data before switching. Save your work and quit the old app before replacing it. The production app checks GitHub for updates. Check the sites and extensions you depend on before making Aava your default browser.

<details>
<summary>Preview the installer</summary>

![Aava installer with a drag target for the Applications folder](docs/media/0.3.0/Installer.png)

</details>

## Source and feedback

The public source tree, build guide and GitHub-generated source archives cover the [earlier Chromium preview](https://github.com/jesseglab/aava/tree/33902de9cc18acd9ea1801abc7e77a7548c65a05). The WebKit source for build 161 is separate. Use the **DMG** to install the current version. The signed ZIP is for the updater.

[Report a bug](https://github.com/jesseglab/aava/issues/new?template=bug-report.yml) · [Report a security issue privately](https://github.com/jesseglab/aava/security/advisories/new) · [Notices](NOTICE.md)

Screenshots show sample data. Aava is an independent project by Geeklab Oy. Arc is a product of The Browser Company.
