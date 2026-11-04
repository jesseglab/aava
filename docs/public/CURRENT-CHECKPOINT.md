# Aava: current development and public download

Updated November 4, 2026. This page distinguishes what has been built locally from what is available in the public repository and release assets.

| | Public preview | Current development checkpoint |
|---|---|---|
| Version | 0.3.0-alpha.2, app build 6 | 0.3.0, app build 28 |
| Download | [Published GitHub release](https://github.com/jesseglab/aava/releases/tag/v0.3.0-alpha.2) | Packaged locally; not uploaded as a public release |
| Source | Public app source and alpha.2 tag | Local development changes; matching source snapshot not published yet |
| Signing | Geeklab Developer ID | Geeklab Developer ID |
| Notarization | Not notarized | Accepted by Apple; ticket stapled and validated |
| Distribution | Direct Mac prerelease | Direct Mac development checkpoint |

Both target Apple Silicon and macOS 14 or later. Neither is an App Store release. Installing the older public ZIP does not provide build 28’s newer features. macOS may block the non-notarized public preview; do not disable security protections to open it.

## What changed since the public preview

- Compact permission cards and contextual tab menus, remembered camera/microphone permissions, and permission-lifecycle repairs.
- A resizable right-hand meeting workbar, with presentation/video tiles, expanded overlays, and fixed bottom controls. Site-specific behavior remains under validation.
- Collapsible saved sections, additional main folders, drag-and-drop organization, and temporary pins with configurable expiry.
- More compact space styling, background positioning, space icons, and background favicon loading.
- Local file and local-network address recognition, plus configurable search engines.
- Direct Arc password and website-session import, followed by compatible extension and settings migration in build 28.

## Arc migration

The full setup importer reads selected Arc profiles while Arc is closed. It brings over spaces, favorites, folders, tabs, bookmarks, history, saved passwords, supported cookies/site storage, and compatible extensions with persistent settings. Some records cannot transfer, and the report identifies skipped or unsupported items.

The full import replaces current Aava spaces, closes their tabs and downloads, and saves a session backup first. It leaves Arc’s source data unchanged. Spaces that shared an Arc profile receive independent destination profiles.

Passwords move directly into Chromium’s encrypted local password store. macOS can ask for access to Arc Safe Storage; a readable password CSV is not required. Accounts may still reject a transferred session. Passkeys, payment cards, device-bound secrets, live calls, and unsaved forms are not promised to transfer.

### Extensions and settings

Compatible installed MV3 packages retain their original extension ID, permission grants, and disabled state. Persistent local extension settings, locally saved sync settings, extension IndexedDB, and dynamic rule files are copied. Legacy localStorage is included when website/site storage is selected. Chrome account sync itself is not transferred.

Chromium registers the extensions through its preference API and writes its own protected preferences. **Quit and reopen Aava once after import to activate them.** Managed, developer, older MV2, missing, or inconsistent packages are listed for manual attention. Some extension accounts or companion applications need separate setup.

### Checked in the browser engine

- Synthetic cookie/password transfer survived restart; a separate profile remained empty, and saved password blobs were encrypted.
- 31 focused import tests passed in build 28’s validation, including seven extension-copy tests.
- Synthetic extension settings were written through the extension APIs, migrated, then read back through those APIs after restart: local storage, saved sync storage, and IndexedDB matched.
- Disabled state was preserved, and another fresh profile had neither test extension.
- The public Dark Reader 4.9.134 package loaded after migration/restart as an enabled store extension. This does not certify every extension or subsequent update downloads.
- The isolated integration harness can exit abnormally during existing CEF teardown after its assertions pass. Those checks validate transfer/persistence/isolation, not shutdown reliability.

No personal passwords, session values, or extension settings were used in those synthetic checks.

## Calls and the workbar

Live Google Meet solo capture and popout/return were checked in earlier signed builds with user confirmation. Later workbar checks used synthetic video streams to test presentation ordering, expansion/return, resizing, controls geometry, and lock cleanup.

Those results do not establish live remote presentation handling, two-way call quality, or Microsoft Teams compatibility. Meet and Teams can change their page structure and exposed video feeds. The ordinary meeting page remains the fallback.

## Distribution evidence for build 28

Apple accepted build 28 on November 3, 2026. The release workflow stapled the ticket and checked strict signatures and Gatekeeper acceptance on the app and freshly extracted ZIP. The installed main Aava app was rechecked on November 4.

Notarization submission: `05a4a11a-6d6f-493b-8a21-2ce7618259c3`. A matching public archive and checksum will accompany any future release of this checkpoint; none is linked as downloadable here today.

## Remaining work

Broad extension/API compatibility, native messaging, live Teams and remote meeting sharing, production update infrastructure, security review, clean-machine validation, and measured memory/battery performance remain incomplete. There is no claim of Safari-level performance or universal Chrome compatibility.

The main app and development app use separate local data directories. A PIN lock protects access through Aava’s interface; it is not full disk encryption. Mini is an isolated local automation session, not a mobile app or cloud sync service.

[Back to the browser tour](../../README.md) · [Historical public preview](PREVIEW-STATUS.md) · [Build the published source](BUILDING.md)
