# Changelog

The app runs the WaveFlow Server image of the same version. What changed in
the server is in its [release notes](https://github.com/InstaZDLL/waveflow-server/releases).

## 2.6.0

- WaveFlow Server
  [2.6.0](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.6.0).
  Its [notes](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.6.0)
  say everything that changes; **take a backup of the app first**. The
  database is migrated, so going back to 2.5.1 takes that backup, or a
  restore of the copy the server makes before migrating.
- **Two things change on their own.** The next scan files the tracks of *To
  sort* into folders that mirror the disk, with no file touched, until the
  library's setting is turned off under Settings > Administration. And a
  track a library holds twice is listed once, so album counts drop by the
  duplicates.
- **If podcasts are on, read this:** the podcasts page gains a directory, for
  which the server contacts `itunes.apple.com` and `mzstatic.com`, and every
  account may now subscribe to a show found there and have its episodes
  downloaded. The new **Podcast share per account** option bounds what each
  account may fill, 2 GiB by default; `0` keeps downloads to administrators.
- **New options, both off by default:** **Radio directory** finds stations on
  radio-browser.info, and **MusicBrainz** proposes genres, credits and
  covers for the libraries their owners enrol.
- The server's external workers are left out: they deliver files into a
  library's folder, and the app sees `media` and `share` read-only.

## 2.5.1

- WaveFlow Server
  [2.5.1](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.5.1),
  a security release: it updates the library the server reads JSON with, for
  a flaw that lets a crafted JSON document overflow the stack and end the
  process (RUSTSEC-2026-0650). The server's smart playlist routes read such
  a document before they look at the session, so update as soon as you can.
  Nothing else changes: no option is new, and the database is 2.5.0's.

## 2.5.0

- WaveFlow Server
  [2.5.0](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.5.0):
  scans no longer hold a core at 100% when a library's root holds the
  server's own data folder, and the database gains one table, so going back
  to 2.4.0 takes a restore of the copy the server makes before migrating.
- **Signing out of the provider too:** the new **OIDC sign-out at the
  provider** option ends the provider's session when someone signs out of
  the player after signing in through it. It is off by default, since it may
  also sign that person out of other applications that share the provider.
  The server's automatic sign-in is left out, as it only works in the
  provider-only mode this app does not offer.
- **Turning the Subsonic API off:** the new **Subsonic API** option, `on` by
  default, stops serving it when set to `off`.

## 2.4.0

- WaveFlow Server
  [2.4.0](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.4.0).
- **The web player in Home Assistant's sidebar.** The app turns ingress on:
  WaveFlow opens in the sidebar, through Home Assistant's own address, and
  **Open web UI** now opens that panel. Port 4533 stays as it was: the
  player's own tab is `http://<your Home Assistant address>:4533`.
- **New options:** the music folder the setup screen makes the first library
  of, Maloja's address and a Last.fm application for scrobbling, and the
  trusted proxies in front of Home Assistant or the server.
- **Sign-in through an identity provider:** the server's OpenID Connect
  options, from the player's own address with an `https` Public URL. The
  provider-only mode is left out, since the panel could then let nobody in.
- **The options in nine languages:** English, French, German, Spanish,
  Italian, Japanese, Korean, and Simplified and Traditional Chinese, the
  languages of the web player.

## 2.3.0

- WaveFlow Server
  [2.3.0](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.3.0):
  a track can show its music video in the web player, a video that was
  counted as a track is dropped from the library, and covers stored as
  `.bin`, GIF or BMP show again. The database gains one table, so going back
  to 2.2.2 takes a restore of the copy the server makes before migrating.

## 2.2.2

- First version of the app, on WaveFlow Server
  [2.2.2](https://github.com/InstaZDLL/waveflow-server/releases/tag/v2.2.2):
  the first release whose image starts on a data folder Home Assistant
  provides, and whose playback no longer stops after a minute in the desktop
  app.
