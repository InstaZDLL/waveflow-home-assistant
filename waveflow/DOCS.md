# WaveFlow Server

A self-hosted music server with a web player built in, and the OpenSubsonic API that apps such as Symfonium, Feishin, DSub or Juliet already speak. This app runs the [official image](https://github.com/InstaZDLL/waveflow-server) unchanged.

## First start

1. In the app's **Configuration** tab, set **Setup token** to a value of your own, at least 16 characters, and **Music folder** to the folder where your music is, for example `/media/Music`. Save.
2. Start the app, then open **WaveFlow** in Home Assistant's sidebar, or `http://<your Home Assistant address>:4533` for a tab of its own. The setup screen asks for that token, creates the administrator account, and registers the music folder as its first library, whose scan starts on its own.
3. Without a music folder, add a library afterwards under **Settings → Administration → Libraries** in the web player.

The token is only used while no account exists. You can clear it afterwards.

## Where your music goes

The app sees Home Assistant's `media` and `share` folders, read-only, at `/media` and `/share`. Put your music in either, through Samba, the Media browser or a network storage added under **Settings → System → Storage**, and point a library at it. The server never writes to these folders.

Everything the server keeps (the database, its key, artwork, podcast episodes) lives in the app's own folder, which Home Assistant's backups include. The transcode cache is left out of backups, since it is rebuilt on demand.

## In Home Assistant's sidebar

The web player also opens as **WaveFlow** in Home Assistant's sidebar, through Home Assistant's own address, so it needs no port of its own from outside. You still sign in with your WaveFlow account. Four things are not offered there, and the player says so:

- **Offline listening**, which needs the player's own address.
- **Signing in through an identity provider** (OpenID Connect): sign in from the server's own tab.
- **Linking Last.fm**, which comes back to the server's **Public URL**: link it from the server's own tab. ListenBrainz and Maloja link in the panel.
- **Making a share without a Public URL**: a share link is built from it, and without one it would point inside Home Assistant.

If Home Assistant is itself behind a reverse proxy, name that proxy in **Trusted proxies**, so each browser behind it is counted on its own when signing in.

## Subsonic apps

Subsonic apps sign in with a **separate password**, set under **Settings → Subsonic password** in the web player. On your own network, point the app at `http://<your Home Assistant address>:4533` with your username and that password.

## Reaching it from outside

The server speaks plain HTTP on port 4533, and Subsonic apps send their credentials with every request. Keep that port on networks you trust. To listen from outside, put a reverse proxy that terminates TLS in front of it, and set **Public URL** to its `https://` address.

## Options

Every option is optional. Each one is passed to the server as the environment variable of the same name, described in the [operations guide](https://github.com/InstaZDLL/waveflow-server/blob/main/docs/guides/operations.md).

| Option | What it does |
| --- | --- |
| `WAVEFLOW_SETUP_TOKEN` | The first-run token, at least 16 characters |
| `WAVEFLOW_PUBLIC_URL` | The `https://` address behind a reverse proxy |
| `WAVEFLOW_UPDATE_CHECK` | `ask` (default), `on` or `off`: whether the server checks for new versions |
| `WAVEFLOW_METADATA_PROVIDERS` | `lastfm`, `deezer`, `theaudiodb`, comma-separated: biographies, portraits, banners |
| `WAVEFLOW_METADATA_LASTFM_KEY` | Your Last.fm key, for `lastfm` |
| `WAVEFLOW_METADATA_THEAUDIODB_KEY` | Your TheAudioDB key, for `theaudiodb` |
| `WAVEFLOW_LYRICS_PROVIDERS` | `lrclib` fetches lyrics for files that have none |
| `WAVEFLOW_PODCASTS` | `on` turns podcasts on, with a directory to find them in: any account may subscribe to a show found there and have its episodes downloaded |
| `WAVEFLOW_PODCAST_ACCOUNT_QUOTA_BYTES` | How much disk, in bytes, each account that is not an administrator may fill with podcasts, 2 GiB by default; `0` leaves downloads to administrators |
| `WAVEFLOW_RADIO_DIRECTORY` | `on` finds radio stations on radio-browser.info |
| `WAVEFLOW_MUSICBRAINZ` | `on` lets a library its owner enrols be compared with MusicBrainz, which receives its album titles and artist names |
| `WAVEFLOW_MUSIC_DIR` | The folder the setup screen makes the first library of, such as `/media/Music` |
| `WAVEFLOW_SCROBBLE_MALOJA_URL` | Your Maloja instance, to scrobble to it |
| `WAVEFLOW_SCROBBLE_LASTFM_API_KEY` | A Last.fm application of your own, to scrobble to Last.fm (with an `https` Public URL) |
| `WAVEFLOW_SCROBBLE_LASTFM_SECRET` | That application's shared secret |
| `WAVEFLOW_TRUSTED_PROXIES` | The reverse proxy in front of Home Assistant or the server |
| `WAVEFLOW_SUBSONIC_ENABLED` | `on` (default) or `off`: whether the Subsonic API is served at all |
| `WAVEFLOW_OIDC_ISSUER`, `WAVEFLOW_OIDC_CLIENT_ID`, `WAVEFLOW_OIDC_CLIENT_SECRET` | Sign-in through an OpenID Connect provider, from the player's own address (see below) |
| `WAVEFLOW_OIDC_NAME` | The provider's name on the sign-in button |
| `WAVEFLOW_OIDC_TOKEN_AUTH_METHOD` | `client_secret_basic` (default) or `client_secret_post`, as registered at the provider |
| `WAVEFLOW_OIDC_SCOPES`, `WAVEFLOW_OIDC_USERNAME_CLAIM`, `WAVEFLOW_OIDC_GROUPS_CLAIM` | What the server asks the provider for, and which claims name the user and their groups |
| `WAVEFLOW_OIDC_ALLOWED_GROUPS`, `WAVEFLOW_OIDC_ADMIN_GROUP` | Who may sign in through the provider, and who is an administrator |
| `WAVEFLOW_OIDC_AUTO_CREATE` | `on` (default) or `off`: whether a first sign-in creates an account |
| `WAVEFLOW_OIDC_END_SESSION` | `on` or `off` (default): whether signing out of the player signs out of the provider too |

Nothing leaves the server unless one of these turns it on. The [privacy guide](https://github.com/InstaZDLL/waveflow-server/blob/main/docs/guides/privacy.md) lists every outbound request.

### Signing in through an identity provider

With the three `WAVEFLOW_OIDC_*` options above set, the player offers **Sign in with** your provider (Authentik, Keycloak, Authelia, Pocket ID…). It needs a **Public URL** in `https`, or the server does not start, and the provider must have that address followed by `/login/oidc` registered as the redirect address. The sign-in works from that address, not from the sidebar panel, which cannot receive the provider's answer. The [operations guide](https://github.com/InstaZDLL/waveflow-server/blob/main/docs/guides/operations.md#signing-in-through-an-identity-provider-oidc) says what to register at the provider.

With `WAVEFLOW_OIDC_END_SESSION` on, signing out of the player after a sign-in through the provider goes on to the provider, which ends its own session and sends the browser back to the player. Register the **Public URL** followed by `/login` at the provider as a post-logout redirect address, or the provider stops on its own page. It needs a provider that supports it, by naming an `end_session_endpoint` in its discovery document: when the provider does not, or cannot be reached, only the player signs out, and the provider's session may stay open. Ending the provider's session may also sign the person out of other applications that share it, which is why the option is off by default. Sessions opened with a password, the panel's included, sign out of the player only. The [operations guide](https://github.com/InstaZDLL/waveflow-server/blob/main/docs/guides/operations.md#signing-out-of-the-provider-too) has the details.

The server's provider-only mode, `WAVEFLOW_OIDC_ONLY`, is deliberately not offered here: in that mode no password signs anyone in, and the panel, which cannot use the provider either, would let nobody in. Its automatic sign-in, `WAVEFLOW_OIDC_AUTOSTART`, is left out with it, since the server ignores it while passwords are on.

### External workers

The server's `WAVEFLOW_WORKERS` is not offered here either. A worker delivers files into a library's own folder, and this app reads Home Assistant's `media` and `share` folders without being able to write to them.

## Known limits

- **amd64 and aarch64 only**, which covers Home Assistant Green, Yellow, a Raspberry Pi 4 or 5 on a 64-bit system, and x86 machines.

## Support

Report a problem with the server at [waveflow-server issues](https://github.com/InstaZDLL/waveflow-server/issues), and one with this app at [waveflow-home-assistant issues](https://github.com/InstaZDLL/waveflow-home-assistant/issues). The app's **Log** tab shows the server's log.
