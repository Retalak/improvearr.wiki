See [Installing](https://github.com/Retalak/improvearr#installing) to get improvearr running. Then open http://localhost:7979 (or your server's address). The UI has these tabs:
- **Queue:** held releases and when each is due, with *Grab now* and *Reject* buttons.
- **Active:** downloads and pending imports, with progress and why they are waiting, plus an *Import now* button that skips the schedule and playback check.
- **Upgraded**, **Rejected** and **All releases:** history.

Every release list can be searched (title, media, indexer, source or reason) and filtered by app, protocol and status. On *Rejected* and *All releases*, releases that match nothing in a Sonarr or Radarr library ("release does not match anything in …") are hidden by default; set *Not in library* to *Show* or *Only* to see them.
- **Logs:** the activity log, updated live. You can filter it by category or text.
- **Settings:** every setting in `config.yml`, grouped in tabs: *General*, *Security* (login, API key, listen address), global *Rules*, *Sonarr & Radarr* (connection, mode, per-instance rule overrides), *Download clients* (including path mappings), *Prowlarr* and *Tracearr*. The **?** next to a setting explains it. See [Editing settings in the UI](Config-changes#editing-settings-in-the-ui).
