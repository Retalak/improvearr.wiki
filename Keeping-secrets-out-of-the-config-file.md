Every API key and password in the config can be read from a file instead: add `_file` to the setting's name and give the file's path. This works with Docker and Compose secrets, Kubernetes Secret volumes and systemd credentials, and keeps the secrets out of `config.yml`, its `.bak` copy and anything you share it with.

| Setting | Read from a file with |
|---|---|
| `server.api_key` | `api_key_file` |
| `sonarr[].api_key`, `radarr[].api_key` | `api_key_file` |
| `download_clients[].password`, `download_clients[].api_key` | `password_file`, `api_key_file` |
| `prowlarr.api_key`, `tracearr.api_key` | `api_key_file` |

```yaml
sonarr:
  - name: sonarr
    url: http://sonarr:8989
    api_key_file: /run/secrets/sonarr_api_key
```

```yaml
# docker-compose.yml
services:
  improvearr:
    secrets: [sonarr_api_key, radarr_api_key, qbittorrent_password]
secrets:
  sonarr_api_key:
    file: ./secrets/sonarr_api_key
  radarr_api_key:
    file: ./secrets/radarr_api_key
  qbittorrent_password:
    file: ./secrets/qbittorrent_password
```

- The file holds just the value. Whitespace around it, such as the trailing newline most editors add, is ignored.
- A relative path is relative to improvearr's working directory (`/config` in Docker), like `database`.
- A setting and its `_file` can't both be set. A missing, unreadable or empty file is an error, so the config isn't loaded (on a reload, the running settings are kept).
- The files are watched along with `config.yml`. When one changes, such as a rotated secret, improvearr reloads.
- The Settings page shows these secrets as *Read from &lt;path&gt;*. You change them in the file, not in the page, and saving the page leaves the `_file` settings as they are.
- Keep the files readable only by the user improvearr runs as (`chmod 400`). improvearr does this itself for `config.yml` (and its `.bak`), the database and the activity log: it sets them to `0600` when it starts and whenever it writes them.
