# Heplflix Roku 0.2.0

Modified from Jellyfin Roku release 3.2.3, https://github.com/jellyfin/jellyfin-roku/tree/3.2.3.
Upstream code remains under GPL-2.0; see LICENSE and original copyright notices.

Changes: Heplflix title, version and client identity; branded launcher and splash art; purple theme; preset HTTPS server and selectable Heplflix entry; home header and bundled library artwork for Anime, Mini-Series, Movies and TV Shows. Other libraries retain server artwork. Authentication, playback, and subtitle selection use the upstream implementation. No embedded credentials or Bazarr integration.

Build: install Node.js 20 or newer, run `npm ci`, then `node node_modules/brighterscript/dist/cli.js --project bsconfig.json`. The sideload ZIP is `out/heplflix-roku.zip`. The manifest must be at the ZIP root. Compiler validation does not replace device testing.

Designed for Roku players and Roku TVs. Exact model compatibility, authentication, navigation, video/audio formats and subtitles require hardware testing. Version 0.1.0 is an initial test build.

0.1.1: compact home welcome banner, plum Search/Settings buttons, focus underline, and titles over custom library art. Version 0.1.0 passed user device testing for Quick Connect, browsing, artwork, video/audio/subtitles, Live TV, pause/seek/resume, Back and login persistence.

0.2.0: redesigned home screen aligned with the current Heplflix TV interface. It adds a dark persistent top bar with Search, Settings and Account controls; a dynamically populated left library sidebar; compact content rows; purple focus styling; and direct remote navigation between the sidebar, top bar and content. The previous welcome banner was removed. Playback and detail screens retain the tested Roku implementation.

