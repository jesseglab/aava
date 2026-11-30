![Aava Black Pearl. The Aava and Nightly icons beside an iridescent oyster shell.](docs/media/black-pearl-cover.jpg)
<p align="center">
  <a href="#make-yourself-at-home">Explore</a> ·
  <a href="#bring-arc-with-you">Move from Arc</a> ·
  <a href="#familiar-from-arc-more-room-to-make-it-yours">Compare</a> ·
  <a href="#try-aava">Get Aava</a> ·
  <a href="docs/public/CURRENT-CHECKPOINT.md">Development status</a>
</p>

Black Pearl brings an ivory wave and dark nacre finish to Aava for Mac. The WebKit edition comes in two channels. **Aava** keeps your everyday Spaces. **Aava Nightly** has its own violet crescent icon, a separate profile, and a reset in Settings. On first launch, choose your Space name, colors, sidebar icons, glass, and search engine. Arc import is optional.

Aava puts your projects, people, and favorite corners of the internet within reach. A compact sidebar. Spaces that feel like yours. Chromium for websites and extensions, wrapped in a native Mac interface.

**SwiftUI + AppKit · Chromium / CEF · Apple Silicon · macOS 14+**

> **Chromium preview availability (November 4, 2026)**<br>
> This tour includes the current development checkpoint, **0.3.0 build 28**, which is Developer ID signed and notarized. The public download and published app source still reflect the older **alpha.2 / build 6**, which is signed but **not notarized**. Build 28 is not yet a public download. [Exact release and validation status →](docs/public/CURRENT-CHECKPOINT.md)

## Make yourself at home

Keep work, after hours, and the next idea in separate spaces. Each has its own sign-ins, extensions, tabs, saved folders, and appearance. Pin what matters, nest the rest, and give the page room to breathe.

![Aava’s native sidebar, favorite tiles, nested folders, and browser canvas in a sample Studio space](docs/media/browser.png)

*Native app capture from the earlier preview, using a sample workspace. Current sidebar details have evolved; no personal browsing data appears here.*

![Tide, Dusk, and Apricot spaces in Aava](docs/media/spaces-tour.gif)

*A captured-state tour of the native app, not a recording or benchmark of animation speed.*

<table>
  <tr>
    <td width="50%"><img src="docs/media/customization.png" alt="Aava appearance controls with presets and color wheels"></td>
    <td width="50%"><img src="docs/media/private-space.png" alt="Aava private-space PIN controls"></td>
  </tr>
  <tr>
    <td><strong>A space with your name on it.</strong><br>Ten presets, color wheels, image and GIF backgrounds, transparency, noise, and optional glass. Choose emoji, Lucide, or Heroicons artwork.</td>
    <td><strong>A little privacy, on your terms.</strong><br>Lock a space behind a PIN, blur its contents, and choose when it relocks. This protects access through the interface; it does not encrypt the whole profile on disk.</td>
  </tr>
</table>

*These two screenshots show the earlier native settings layout.*

## Bring Arc with you

**In build 28**, the full importer brings over spaces, favorites, folders, tabs, bookmarks, history, saved passwords, supported website sessions, and compatible extensions **with their settings**.

Quit Arc, choose the profiles to bring over, and let Aava prepare independent spaces. After importing extensions, restart Aava once. Disabled extensions stay disabled; extensions needing manual attention are listed separately.

- Passwords move directly into Aava’s encrypted local password store, without a CSV export.
- Modern installed MV3 extensions keep their original identity, saved settings, and permission grants when compatible.
- Each space gets an independent copy, even when several Arc spaces shared a profile.
- Arc’s data stays untouched. The full import replaces current Aava spaces and closes their tabs/downloads, saving a session backup first.

Some accounts still need a fresh sign-in. Passkeys stay with their provider; device-bound secrets, live calls, and unsaved forms do not transfer. Managed, developer, older MV2, or incomplete extensions may need manual setup. [Migration details and validation →](docs/public/CURRENT-CHECKPOINT.md#arc-migration)

## A place for the call, beside your work

The current development build has a **resizable workbar on the right**. Available participant videos live there, with detected presentations first and meeting controls fixed at the bottom. Click a tile to expand it over the browser; click again to return it.

![Workbar layout illustration: sidebar on the left, browser in the center, presentation and participant tiles on the right with controls below](docs/media/workbar-layout.svg)

*Layout illustration, not a live-call screenshot. Feed availability depends on the meeting site. Solo Meet/popout checks and synthetic workbar checks have passed; remote presentation behavior and live Teams calls still need validation.*

## Your AI works. You keep browsing.

Mini gives a local coding agent its own temporary browser session. Copy the control prompt, watch the preview, take over, or stop it. Your ordinary tabs and sign-ins remain in your browser.

![Mini’s native preview and controls displaying a local test page](docs/media/mini.png)

*Native preview capture. The agent needs local command access; an ordinary chat website cannot connect by itself. Mini does not share everyday profiles, extensions, downloads, or camera/microphone access.*

## Small things, close at hand

| When you want to… | Aava gives you… |
|---|---|
| Find a page again | A compact ⌘T panel for tabs, saved pages, history, and the archive |
| Keep a project together | Nested folders, configurable favorite tiles, and GitHub PR folders |
| Keep something just for now | Temporary pins with 12, 24, 48, or 72-hour expiry in the current development build |
| Clear some room | Tidy and clean actions, with closed tabs available in the archive |
| Get to a file or local project | Local file/address recognition and configurable search engines in the current development build |
| Make fewer duplicate tabs | A same-domain new-tab/replace choice, with a remembered preference |
| Fit the window to the task | A resizable, collapsible sidebar and a download tray close at hand |

![Aava’s native command panel and appearance drawer](docs/media/tools-tour.gif)

*Earlier native preview captures. See [development status](docs/public/CURRENT-CHECKPOINT.md) for the distinction between public build 6 and development build 28.*

## Familiar from Arc. More room to make it yours.

| Habit | Arc’s documented Mac workflow | Aava’s approach |
|---|---|---|
| Organize the sidebar | Spaces, favorites, pinned tabs, and folders | Familiar layout with independent profiles and per-space favorites |
| Jump to something | ⌘T command bar | Search tabs, saved pages, history, and archived pages |
| Make it personal | Space colors/gradients and custom tab icons | Presets, color wheels, image/GIF backgrounds, glass, and icon choices |
| Keep video nearby | Mini Player | A right-side meeting workbar in the current development build; service validation remains limited |
| Open a smaller browser | Little Arc for quick browsing | Isolated Mini for local AI control, with a preview and take-over controls |
| Use extensions | Chrome Web Store workflow | Chromium integration; compatible Arc extension/settings migration in build 28 |
| Clear and recover tabs | Clear Today, archive, and reopen actions | Tidy/clean, searchable history/archive, and temporary pins |

**Aava’s focus:** independent spaces, optional PIN locks, richer per-space styling, a meeting workbar, and a separate workspace for AI browsing. These are design priorities, not a claim that Aava matches every Arc feature.

[Comparison notes and primary Arc sources →](docs/public/ARC-COMPARISON.md)

## Try Aava

**Apple Silicon · macOS 14+ · early preview**

The [public alpha.2 release](https://github.com/jesseglab/aava/releases/tag/v0.3.0-alpha.2) contains **build 6**. It is Developer ID signed but not notarized, and it does not contain the newer migration and workbar features described above. macOS may prevent it from opening. Do not disable macOS security protections to run it.

**Build 28 is packaged and notarized, but its archive and matching source snapshot are not published here yet.** Follow [releases](https://github.com/jesseglab/aava/releases) for the next download. [Current checkpoint →](docs/public/CURRENT-CHECKPOINT.md)

For the published source, see [Build for Mac](docs/public/BUILDING.md). A source build is locally signed; it is not automatically a Geeklab-signed or notarized release.

<details>
<summary><strong>A few useful shortcuts</strong></summary>

| Action | Shortcut |
|---|---|
| New tab / command panel | ⌘T |
| Address / search | ⌘L |
| Close tab | ⌘W |
| Reload | ⌘R |
| Save current page | ⌘D |
| Copy URL | ⇧⌘C |
| Previous / next space | ⌥⌘[ / ⌥⌘] |
| Lock private spaces | ⇧⌘L |

</details>

<details>
<summary><strong>Under the surface</strong></summary>

The interface uses SwiftUI and AppKit. Websites run through Chromium Embedded Framework. Each space owns its own persistent browser context; Mini uses a separate temporary profile and authenticated local commands.

CEF is not the full Google Chrome product. Broad extension compatibility, live Teams calls, production update infrastructure, and security review remain work in progress. There is no measured claim of better memory use, battery life, or speed than Arc or Safari. Notarization verifies distribution requirements; it does not certify every browser feature.

</details>

## Made by Geeklab

Mac first, with direct distribution and Chromium. iPhone and iPad are later work; there is no released mobile app or cross-device sync.

[Report a bug](https://github.com/jesseglab/aava/issues/new?template=bug-report.yml) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Notices](NOTICE.md)

Copyright © 2026 Geeklab Oy. An open-source license has not yet been selected for Aava’s original code and branding. Third-party components retain their own licenses. Aava is independent of The Browser Company and is not an official Arc continuation.
