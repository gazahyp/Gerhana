<p align="center"><img src="docs/icon.png" width="112" alt="Gerhana icon"></p>
<h1 align="center">Gerhana</h1>
<p align="center">A dark, glassy, ad-blocking web browser for Windows, written in Rust.</p>
<p align="center">
  <a href="https://github.com/gazahyp/Gerhana/releases/latest/download/Gerhana-Setup.exe"><b>Download for Windows</b></a> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="https://github.com/gazahyp/Gerhana/issues">Report a problem</a>
</p>

![New tab page in the Blood Moon theme](docs/new-tab.png)

*Gerhana* is Indonesian for *eclipse*. The whole window is drawn by one small native program of about 4 MB. Web pages are shown by Microsoft WebView2, the Chromium engine that is already part of Windows 11.

## Highlights

- **Looks.** Eight dark themes with moving skies, real glass and blur, an AMOLED mode that turns dark-gray websites true black, and your own picture as the background.
- **Smooth.** Menus, cards and hover effects are drawn at the full refresh rate of your screen, 144 Hz and beyond.
- **Split view.** Two pages side by side in one window. Pick a tab, a favorite or a link, and drag the divider to the width you like.
- **Quiet web.** Ads and trackers are blocked from the first start, using EasyList, EasyPrivacy and ABPindo.
- **Light on memory.** Tabs you leave alone go to sleep and are then released. You choose how strict that is, and can set a memory limit.
- **Tabs your way.** In a side panel or along the top, with groups you can save for later, pinning, search and volume per site.
- **Privacy tools.** Private tabs, encrypted DNS, and a VPN switch that sends pages in Gerhana through the Tor network.
- **Your own new tab.** Add any address as a shortcut, swipe through pages of them, and drag them into the order you like.
- **Everyday tools.** Profiles with photos, extensions, PDF viewer, reading mode, page translation, dark mode for websites, screenshots, QR codes and desktop shortcuts for sites.
- **Save videos, photos and music.** One button in the address bar on YouTube, TikTok, Instagram and many other sites, or a right-click on a thumbnail. Pick automatic quality, a size up to 4K, or just the music as an MP3. Protected streams such as Netflix or Spotify cannot be saved.
- **Streaming first.** While a video or music plays, downloads and other tabs in Gerhana step back.
- **Your keys.** Change the keyboard shortcuts of 49 commands on one page.
- **Six languages.** English, Indonesian, Malay, Spanish, Japanese and Chinese.

| Ocean | Nebula |
|---|---|
| ![Ocean theme](docs/theme-ocean.png) | ![Nebula theme](docs/theme-nebula.png) |
| **True-black window** | **Appearance settings** |
| ![AMOLED black mode](docs/amoled.png) | ![Appearance settings](docs/appearance.png) |

![Split view: two pages side by side](docs/split-view.png)

## Install

1. Download [`Gerhana-Setup.exe`](https://github.com/gazahyp/Gerhana/releases/latest/download/Gerhana-Setup.exe) and open it.
2. Gerhana installs for your account only and starts.

Windows may show a blue SmartScreen notice, because the program has no paid code-signing certificate. If you want to check the file first, compare it with `SHA256SUMS.txt` in the same release.

**Needs:** 64-bit Windows with Microsoft WebView2, which comes with Windows 11. Gerhana is developed and tested on Windows 11. Windows 10 is untested.

**Remove:** Windows Settings → Apps → Gerhana → Uninstall.

## Updates

Gerhana looks for new versions here on GitHub. It downloads them in the background, checks their signature and checksum, and switches to them the next time it starts. Under **Settings → Updates** you can read the release notes, be told without downloading, or turn automatic updates off.

![Updates page](docs/updates.png)

## How it compares

Checked in December 2026 for the Windows desktop versions with their default settings. Every browser here is a good choice for somebody, and the established ones are ahead of Gerhana in several rows.

| | Gerhana | Chrome | Edge | Brave | Firefox |
|---|---|---|---|---|---|
| Engine | WebView2 (Chromium) | Chromium | Chromium | Chromium | Gecko |
| Blocks most ads without an extension | ✅ | ❌ | ❌ | ✅ | ❌ |
| Blocks known trackers by default | ✅ | ❌ | ✅ | ✅ | ✅ |
| Vertical tabs | ✅ | ✅ | ✅ | ✅ | ✅ |
| Two pages side by side | ✅ | ✅ | ✅ | ✅ | ✅ |
| Puts unused tabs to sleep | ✅ | ✅ | ✅ | ✅ | When memory is low |
| Page translation | Google Translate | ✅ | ✅ | ✅ | ✅ On your device |
| VPN or similar | Free, through Tor (slower) | ❌ | Free, 5 GB a month¹ | Paid; free Tor windows | Free, 50 GB a month² |
| Animated themes drawn by the browser | ✅ Eight | ❌ | ❌ | ❌ | ❌ |
| Extensions | Most Chrome extensions, some limits³ | ✅ | ✅ | ✅ | ✅ Own store |
| Sync between devices | ❌ | ✅ | ✅ | ✅ | ✅ |
| Phones, macOS, Linux | ❌ | ✅ | ✅ | ✅ | ✅ |
| Security team and track record | ❌ Small, new project | ✅ | ✅ | ✅ | ✅ |

¹ Needs a personal Microsoft account. ² Offered in some countries only. ³ WebView2 supports fewer extension features than Chrome, so some extensions do not work fully.

Sources: [Chrome vertical tabs](https://blog.google/products-and-platforms/products/chrome/new-chrome-productivity-features/), [Chrome split view](https://www.ghacks.net/2026/03/01/google-chromes-new-split-view-lets-users-view-two-tabs-side-by-side/), [Edge vertical tabs](https://www.microsoft.com/en-us/edge/features/vertical-tabs), [Edge Secure Network](https://support.microsoft.com/en-us/topic/885472e2-7847-4d89-befb-c80d3dda6318), [Brave split view](https://support.brave.app/hc/en-us/articles/35087087593997-How-do-I-use-Split-view-in-Brave), [Brave vertical tabs](https://brave.com/blog/vertical-tabs/), [Brave VPN](https://brave.com/firewall-vpn/), [Brave Tor windows](https://support.brave.app/hc/en-us/articles/360018121491-What-is-a-Private-Window-with-Tor-Connectivity), [Firefox VPN and split view](https://www.ghacks.net/2026/03/18/firefox-update-brings-built-in-vpn-split-view-and-more-user-controls/), [Firefox translation](https://support.mozilla.org/en-US/kb/website-translation), [Firefox tab unloading](https://support.mozilla.org/en-US/kb/unload-tabs-reduce-memory-usage-firefox). Something out of date? Please [open an issue](https://github.com/gazahyp/Gerhana/issues).

## Good to know

- **Ad blocking is never complete.** Sites change all the time, and some ads get through.
- **The VPN covers pages in Gerhana only**, not other programs. It uses Tor, so it is slower and some sites ask for extra checks. For strong anonymity, use [Tor Browser](https://www.torproject.org/).
- **Translation uses Google Translate**, so Google receives the page you translate.
- **Task Manager** shows the page engine as "Gerhana". On first start, Gerhana makes its own copy of the small WebView2 starter program on your computer and gives it its name and icon. The copy no longer carries Microsoft's signature; the engine itself is unchanged and keeps getting Microsoft's updates. To use the original, turn this off under Settings > System.
- **The video downloader uses [yt-dlp](https://github.com/yt-dlp/yt-dlp).** Gerhana asks first, then fetches it from its official GitHub page, checks it, and keeps it up to date. For sites where you are signed in, it reads that site's cookies on your computer for the one download. Save only what you are allowed to save, and mind the rules of each site.
- **Voice search uses Google's search page**, so Google receives what you say.

## Privacy

Gerhana has no account, no telemetry and no ads of its own. History, favorites, settings and profiles stay on your computer. Gerhana itself contacts GitHub to look for updates, and for yt-dlp if you set up the video downloader. Other connections come from what you use: the sites you open, your search engine, the DNS provider you pick, Tor, voice search, translation and extension stores. The WebView2 engine is Microsoft's and follows Microsoft's own rules.

## Credits

- Filter lists: [EasyList and EasyPrivacy](https://easylist.to/) and [ABPindo](https://github.com/ABPindo/indonesianadblockrules). The copies used are in [`filters`](filters), under their own licenses.
- Clock figures: [Inter](https://rsms.me/inter/), [SIL Open Font License](licenses/Inter-OFL.txt).
- Video downloads: [yt-dlp](https://github.com/yt-dlp/yt-dlp), downloaded separately when you ask for it.
- Page engine: Microsoft Edge WebView2.

Product names and logos belong to their owners. Gerhana is not connected to Google, Microsoft, Brave, Mozilla or the Tor Project.
