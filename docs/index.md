---
title: Tautulli for TerraMaster TOS
---

# Tautulli for TerraMaster TOS 7

Tautulli is a monitoring and statistics companion for **Plex Media Server**: play
history, live streams, bandwidth and library statistics, and notifications.
This package installs it as a Docker application in the TerraMaster App Center,
using the unmodified multi-arch LinuxServer.io image
`linuxserver/tautulli:v2.19.1-ls252` from Docker Hub, running as an unprivileged
container (`1000:1000`).

This page is the end-user help document for the package and the target of the
`help` field in the application metadata. It contains both the usage
instructions and the complete privacy policy.

- **Usage and first-run steps:** sections 1–6 below
- **Privacy policy, third-party endpoints and your rights:** sections 7–10

## 1. Install

1. App Center → search for **Tautulli** → **Install**. DockerEngine is installed
   automatically when it is missing.
2. The package creates one folder below
   `/Volume1/DockerAppData/tautullidocker/`: `config` (settings, database,
   logs, cache and the first-login password file).
3. Open the application: `http://<NAS-IP>:8015/`.

| | |
|---|---|
| Web UI | `http://<NAS-IP>:8015/` (container port 8181) |
| Runs as | uid 1000, all Linux capabilities dropped, `no-new-privileges` |
| Data | `/Volume1/DockerAppData/tautullidocker/config` only |
| Logs | App Center log / `docker logs tautullidocker`, and `config/logs/` |

## 2. Sign in the first time

No password ships inside the package. On the very first start the package
wrapper generates a random admin password with Tautulli's own PBKDF2 parameters,
stores **only the hash** in `config/config.ini`, and writes the plain text to:

```text
/Volume1/DockerAppData/tautullidocker/config/initial-password.txt    (mode 600)
```

Open it in **File Manager → DockerAppData → tautullidocker → config** (or
`docker exec tautullidocker cat /config/initial-password.txt`), sign in as
`tautulli` with that password, then change it under **Settings → Web Interface →
Authentication**. The file is removed automatically on the next start once the
stored hash no longer matches it.

## 3. Connect your Plex server

Tautulli is a companion for an existing Plex Media Server — it reads activity and
metadata from it, it does not serve media itself.

1. On the first login the setup wizard asks for your Plex server. If your server
   is on the same NAS, use `http://127.0.0.1:32400` (or the NAS LAN address) and
   your Plex token; otherwise sign in with your Plex account so the server list
   can be fetched.
2. **Settings → Plex Media Server** holds the URL and token afterwards.
3. The dashboard then shows live sessions, play history and library statistics.

Without a Plex server the web UI, the settings pages, the logs and the
notification configuration still work, but there are no statistics to show.

## 4. Notifications (optional)

**Settings → Notification Agents** adds Discord, Slack, Telegram, Pushover,
Pushbullet, Gotify, ntfy, MQTT, e-mail (SMTP) or a generic webhook. Each agent
only becomes active when you configure it, and every agent has its own URL or
token field — nothing is preconfigured by this package.

## 5. Backup, update and uninstall

- **Backup:** stop the container and copy
  `/Volume1/DockerAppData/tautullidocker/config`; it contains `config.ini`
  (Plex token, API key, password hash), `tautulli.db` (history) and `logs`.
- **Update:** Docker applications cannot be upgraded in place in the App Center.
  Uninstall and reinstall — choosing *keep data* keeps the `config` folder, so
  settings and history survive.
- **Uninstall and delete data:** uninstall and choose data removal, or delete
  `/Volume1/DockerAppData/tautullidocker/` afterwards. Nothing is left outside
  that folder.

## 6. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The page does not open | Check that the container is running in the App Center. The package mounts `/run` itself so the s6 init cannot fail on a root-owned `/run` (that was the 2.19.1-3 defect, fixed in 2.19.1-4). |
| `Killed` / repeated restarts | The data folder must be writable by uid 1000. If it was created by an older install with another owner, run `chown -R 1000:1000 /Volume1/DockerAppData/tautullidocker` as root. |
| Forgot the password | While the container is stopped, delete the `http_password` line in `config/config.ini` and delete `initial-password.txt`; the next start generates a new password. |
| No statistics | Tautulli is not connected to Plex yet — see section 3. |
| Port 8015 already in use | Another application is using the port; stop that application or change the port in the package after installing (this is not a defect of the package). |

## 7. Privacy policy

This policy describes how the **Tautulli** Docker application package
(`tautullidocker`) handles data when installed on your TerraMaster NAS.

- Package: `tautullidocker` (TOS 7 App Center, Docker application)
- Upstream software: [Tautulli](https://github.com/Tautulli/Tautulli) 2.19.1,
  shipped as the official `linuxserver/tautulli` Docker Hub image
- Publisher: Moechz — the publisher operates no server and receives no data
- Last updated: 2026-12-05 (package version 2.19.1-4)

### 7.1 Scope

The application runs the official LinuxServer.io image unmodified, as a non-root
container (uid 1000) with every Linux capability dropped. This policy covers the
package, the wrapper script it adds, and the default configuration. Plex Media
Server, the upstream Tautulli software and any notification service you
configure have their own policies; this document describes what *this package*
and the local Tautulli instance do.

### 7.2 Data stored on your NAS

Everything Tautulli needs is stored locally, under
`/Volume1/DockerAppData/tautullidocker/`, readable and writable only by the
application user (uid 1000):

| Data | Where | Why |
|---|---|---|
| Plex server URL and Plex token | `config/config.ini` | Connect to the Plex server you choose |
| Admin username and password hash | `config/config.ini` | Sign in to the Tautulli web UI |
| Initial admin password in plain text (mode 600, only until you change it) | `config/initial-password.txt` | Give you the generated first-login password without printing it to a log |
| Play history, session and library statistics, user names | `config/tautulli.db` | Core functionality (dashboard and reports) |
| Application settings and notification credentials you enter | `config/tautulli.db` | Remember your configuration |
| Logs (no credentials are written to them) | `config/logs/` | Operation and troubleshooting |
| Image and metadata cache | `config/cache/` | Speed up the UI; rebuilt automatically |

Nothing in this list is uploaded to the publisher or to TerraMaster.

### 7.3 Data sent off your NAS

The package itself sends no telemetry, analytics, crash reports or usage data.
Outbound connections are made by Tautulli, and only to the endpoints in section
8 — all of them either belong to you (your Plex server) or are services you
explicitly configure. When Tautulli talks to a service, the request necessarily
carries your NAS's public IP address and standard HTTP metadata in addition to
the payload listed below.

### 7.4 Third-party services and API endpoints

"Always" means the feature is part of normal operation; "optional" means it
happens only if you enable or configure it. The endpoint hosts are the ones the
shipped Tautulli 2.19.1 code actually calls.

| Service | Endpoint | Data sent | Purpose | Destination / region | When |
|---|---|---|---|---|---|
| Plex Media Server (yours) | `http(s)://<your-plex-host>:32400/...` | Plex token, API queries (sessions, metadata, users, libraries) | Read playback activity and library metadata | The server address you enter — your LAN or your own remote host | Always (core function) |
| Plex account services | `plex.tv`, `app.plex.tv`, `clients.plex.tv`, `metadata.provider.plex.tv`, `notifications.plex.tv`, `watch.plex.tv` | Plex account/server identifiers, token validation request | Server discovery, sign-in, token validation, "open in Plex" links, Plex push notifications | Plex (plex.tv), United States | When you connect a Plex account or use a Plex-hosted feature |
| The Movie Database (TMDB) | `api.themoviedb.org/3/` | Movie/TV title names and external IDs | Poster/backdrop and metadata lookups | TMDB, United States | When metadata lookup is needed (posters, newsletters) |
| TheTVDB | `thetvdb.com` | Series names and external IDs | Series metadata and artwork | TheTVDB, United States | When series metadata lookup is needed |
| TVmaze | `api.tvmaze.com` | Series names and external IDs | Alternative series metadata and airdates | TVmaze, United States | When series metadata lookup is needed |
| MusicBrainz | `musicbrainz.org` | Artist and album identifiers | Music metadata for posters and summaries | MusicBrainz Foundation, United States | When music metadata lookup is needed |
| GitHub | `api.github.com` | Version string and request metadata (no personal data) | Check for Tautulli updates and release notes | GitHub (Microsoft), United States | On the update check (manual or scheduled) |
| Tautulli Remote relay | `relay.tautulliremote.com` | Notification text and the mobile app registration | Deliver notifications to the Tautulli Remote mobile app | Tautulli project (community server) | Optional, only if you pair the mobile app |
| Simkl | `api.simkl.com` | Media identifiers and watch state | Simkl integration | Simkl, United States | Optional, only if configured |
| Email (SMTP) | Your configured SMTP host | Notification text: media title, user name, timestamp | Email notifications and newsletters | The mail provider you configure | Optional, only if enabled |
| Discord | The webhook URL you configure (`discord.com`) | Notification text and, if enabled, an image URL | Chat notifications | Discord, United States | Optional, only if configured |
| Slack | The webhook URL you configure (`hooks.slack.com`) | Notification text | Chat notifications | Slack (Salesforce), United States | Optional, only if configured |
| Telegram | `api.telegram.org` | Notification text | Chat notifications | Telegram, global (operator-dependent) | Optional, only if configured |
| Pushover / Pushbullet / Prowl / Boxcar / GroupMe / Join | `api.pushover.net`, `api.pushbullet.com`, `api.prowlapp.com`, `new.boxcar.io`, `api.groupme.com`, `joinjoaomgcd.appspot.com` | Notification text | Mobile push notifications | The respective provider, United States | Optional, only if configured |
| Gotify / ntfy / MQTT | Your self-hosted server URL | Notification text | Self-hosted push notifications | The server you configure | Optional, only if configured |
| Generic webhooks / IFTTT | The URL you configure (`maker.ifttt.com`) | JSON payload with the notification text | Integrate with your own automation | The host you configure | Optional, only if configured |
| Imgur / Cloudinary | `api.imgur.com`, `i.imgur.com`, `api.cloudinary.com`, `res.cloudinary.com` | Uploaded notification image | Host notification images when the Plex image URL is not reachable | Imgur / Cloudinary, United States | Optional, only if image hosting is enabled |

No data is sold, rented or shared for advertising. The publisher does not
receive any of the above.

### 7.5 Optional features that create outbound traffic

- **Notifications** (Discord, Slack, Telegram, Pushover, Pushbullet, Gotify,
  ntfy, MQTT, e-mail, webhooks) — only for the agents you configure and enable.
- **Image hosting** (Imgur, Cloudinary) — only if you enable it for
  notification images.
- **Newsletters** — e-mail is sent through the SMTP server you configure.
- **Update checks** — a request to GitHub that contains no personal data; it can
  be disabled in Tautulli's settings.
- **Metadata lookups** (TMDB, TheTVDB, TVmaze, MusicBrainz) — titles and external
  IDs only, never your Plex token or viewing history.

### 7.6 Retention

Data is kept for as long as the application is installed and you keep it. The
plain-text `config/initial-password.txt` is deleted as soon as you change the
password (it is checked against the stored hash on every start). Play history can
be trimmed in Tautulli's settings (per-library retention) or deleted from the UI.
Logs rotate according to Tautulli's own log rotation. Uninstalling the
application with data removal, or deleting
`/Volume1/DockerAppData/tautullidocker/`, deletes everything stored locally.

## 8. Your rights

You control the data directly on the NAS:

- **Access / portability** — the SQLite database `config/tautulli.db` contains all
  history and settings; copy the `config/` folder for a complete export.
- **Rectification** — edit users, libraries and settings in the Tautulli UI.
- **Erasure** — delete individual history entries or users in the UI, or delete
  the data folder to remove everything.
- **Restriction** — disable any optional feature in section 7.5 to stop the
  corresponding outbound traffic.

Because the publisher never receives your data, there is nothing to request from
the publisher; all requests are handled locally by you.

## 9. Security measures

- The container runs as uid 1000 (non-root) with `cap_drop: [ALL]` and
  `no-new-privileges`, without privileged mode, host networking or access to the
  Docker socket.
- `/run` is a tmpfs owned by the application user, so the s6 init can always
  start even when the host pre-mounts a root-owned `/run`.
- Data lives in a directory (mode 700) readable and writable only by that user;
  the database and credential files are created with mode 600.
- The package ships no account. The first-login password is generated randomly at
  install time, written to `config/initial-password.txt` (mode 600) and kept only
  as a PBKDF2 hash in `config.ini`. Nothing is printed to the log.
- Secrets you enter (Plex token, notification tokens) are stored in the local
  database and are never sent to the publisher.
- The web UI is served over plain HTTP on your LAN; if you expose it to the
  internet, put it behind HTTPS (reverse proxy) and enable authentication.

## 10. Deletion channel and contact

To delete all data: App Center → uninstall the application **and** remove
`/Volume1/DockerAppData/tautullidocker/`. There is no server-side copy to delete,
and the publisher holds no data about you.

Material changes to this policy are published on this page and noted in the
package changelog with the version that introduced them.

Contact: open an issue at <https://github.com/Moechz/tautulli/issues>.
