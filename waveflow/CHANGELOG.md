# Changelog

The app runs the WaveFlow Server image of the same version. What changed in
the server is in its [release notes](https://github.com/InstaZDLL/waveflow-server/releases).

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
