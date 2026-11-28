improvearr checks `config.yml` for changes every 5 seconds and applies them without a restart. A change is applied once the file has stayed the same for one check, so a save isn't loaded half-written. You can also reload right away with `SIGHUP` (`kill -HUP <pid>`, or `docker kill -s HUP improvearr`). Use `-config-watch 30s` (or `IMPROVEARR_CONFIG_WATCH=30s`) to check less often, or `-config-watch 0` to reload only on `SIGHUP`. Every reload writes a `config reloaded: …` line to the activity log listing what changed.

## Editing settings in the UI

The **Settings** page edits `config.yml` and applies the change at once, the same way a reload does (the same checks apply, so a save that would remove an instance with queued releases is refused and nothing is written). Before writing, it checks that the file hasn't been changed by something else since the page loaded it; if it has, reload the page and make the change again.

- Comments, blank lines and key order are kept wherever the setting is still there. Keys improvearr doesn't know about are left alone, and values that come from the environment (`IMPROVEARR_API_KEY`, `IMPROVEARR_URL_BASE`) are not written into the file.
- The previous version of the file is saved as `config.yml.bak` next to it.
- API keys and passwords are never sent to the browser. Saved ones show as *saved*; type a new value to replace one. A saved secret is only sent to the URL it was saved with: if you change an entry's URL, enter its API key or password again. Secrets read from files (`_file` settings) show the file's path and can't be changed in the page.
- **Test connection** (on each Sonarr/Radarr instance, download client, Prowlarr and Tracearr) connects with the settings as they are in the form, before you save, using the saved secret for any you haven't retyped. For Sonarr/Radarr it also checks that the app at that address is the right one. The Prowlarr test only calls Prowlarr's status endpoint, so no indexer is queried.
- The **Quality profiles** rule lists each instance's quality profiles to add with one click (the global rules list every instance's). Names that match no profile are flagged.
- Settings that need a restart are marked *restart*. Once saved, a warning at the top of the page lists them until improvearr is restarted.
- improvearr needs write access to the config file (and, to write it atomically, its directory). If the file is mounted on its own in Docker, it is overwritten in place.

Applied without a restart:
- `rules` (global and per instance), `dry_run`, and each instance's `mode`, `import_mode`, `torrent_client`, `usenet_client` and `download_client_id`. They apply from the next tick. A new `delay` only applies to releases queued after the change; `max_hold` applies to everything in the queue.
- adding, removing or changing Sonarr/Radarr instances and download clients. Clients whose settings didn't change are kept, along with their logins and caches.
- `prowlarr`. The poller restarts but doesn't poll straight away: it waits out the rest of the interval since the last poll, like it does after a restart.
- `tracearr`, `tick_interval` and `activity_log` (a new `file` gets the entries from then on; the old file stays where it is).
- `server.api_key` (and `server.api_key_file`, including the file's content). Open UI tabs need a reload after the API key changes, and autobrr needs the new key. Changing it signs everyone out of the UI.

Need a restart: `database`, `server.listen` and `server.url_base`. If you change them, improvearr logs a warning and keeps using the running values until you restart.

A reload changes nothing if:
- the file doesn't parse or fails validation. The error is logged and the running settings stay as they are.
- it removes or renames an instance that still has queued or in-flight releases, or a download client that still has releases downloading or importing. Applying it would fail those releases and could leave downloads in the client that improvearr no longer tracks. Let them finish or reject them, then save the config again.

If you remove `server.api_key` (or set it to a key that isn't valid) while improvearr runs, the key saved in the database is used, and one is generated and saved if there isn't one yet. See [API key](API-key).
