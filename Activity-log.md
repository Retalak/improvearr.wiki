improvearr writes a timestamped activity log (`activity_log.file`, default `improvearr.log` next to the database). One line per event:

```
2026-11-22 21:39:07 [QUEUED]   sonarr: Show S01E02 — Show.S01E02.1080p.WEB-DL (from autobrr; …; due 2026-11-22 22:39)
2026-11-22 22:39:10 [ACTIVE]   sonarr: Show S01E02 — Show.S01E02.1080p.WEB-DL download started via qbittorrent
2026-11-22 23:02:41 [UPGRADED] sonarr: Show S01E02 — Show.S01E02.1080p.WEB-DL imported into sonarr (1 of 1 items replaced) (was WEBDL-720p (0))
2026-11-22 23:05:00 [RSS]      polled Prowlarr: 100 releases, 12 new, 1 queued
2026-11-22 23:06:12 [ERROR]    qbittorrent: checking download: connection refused
```

The categories are `QUEUED`, `ACTIVE` (download started or finished, import started), `UPGRADED`, `RSS` (one line per Prowlarr poll), `ERROR` and `INFO` (start-up, manual rejects, expiries, dry-run decisions). To keep the file small:
- releases that are evaluated and rejected aren't logged (that's most of what Prowlarr and autobrr send; they're under *Rejected* in the UI);
- "waiting" states (schedule, playback) aren't logged on every tick;
- releases from a Prowlarr poll that fail to evaluate are summed into one error line per instance per poll.

Errors are always logged as they occur, including repeats (except rejected logins, see below). If a download client or an *arr is down, the same error is logged on every check (every `tick_interval`, 30s by default) until it's back.

On every check, improvearr also connects to each Sonarr/Radarr instance, download client and Tracearr, even when nothing is downloading or importing. Failures are logged as `cannot connect to …` (not reachable), `login to … failed` (wrong API key, username or password, or a qBittorrent IP ban), or `… returned an error`. When a service starts working again, an `INFO` line says it's connected again.

If a Sonarr/Radarr instance, download client or Tracearr rejects improvearr's API key, username or password, improvearr stops contacting it. It logs the failure once and doesn't try again until you change that service's settings in the config (a reload is enough, no restart needed) or restart improvearr. That way a wrong password doesn't pile up failed logins, which can get improvearr's IP banned. A qBittorrent IP ban isn't treated this way, because it expires on its own: improvearr keeps trying, and if the password is still wrong once the ban lifts, it stops then. Prowlarr problems show up as `Prowlarr poll failed` on each poll.

The file rotates at midnight to `improvearr.YYYY-MM-DD.log`, and `retain_days` (default 14) of these are kept. The API serves it at `GET /api/v1/logs?lines=N` and as a server-sent event stream at `GET /api/v1/logs/stream`. If you run a reverse proxy, turn off response buffering for the stream; improvearr already sends `X-Accel-Buffering: no` for nginx.
