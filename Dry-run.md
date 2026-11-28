Start with `dry_run: true` (the example config has it on). improvearr then does everything except change anything:

- releases are evaluated against your profiles and held as usual;
- the time windows and Tracearr are checked when each hold comes due;
- the best release in each hold is labelled *"dry run: would download via qbittorrent"* (or *"would push to sonarr"*), and the others *"a better release would be chosen"*;
- nothing is downloaded, pushed, imported or removed automatically, and `max_hold` does not expire anything.

Only read-only calls go to Sonarr/Radarr, Prowlarr and Tracearr while dry run is on, **except when you test a release by hand**:

- **Grab now** on a held release really downloads it (or pushes it, in push mode). The download then stops at *"dry run: would import …"* instead of importing.
- **Import now** on a downloaded release really imports it, replacing the existing file.

The UI asks you to confirm both while dry run is on. Releases you force are tagged *manual*, and the cleanup that follows also happens for real: the usenet job is removed after import, and with `reject_action: delete` a manually grabbed download is deleted if you reject it. Instances can override the global setting (`dry_run: false` on one instance lets it go live while the others stay in dry run).

When you turn dry run off (no restart needed, see [Config changes](Config-changes)), holds that are already due move on right away, so many downloads can start at once. Each release is re-checked against your library before it is grabbed. Holds older than `delay` + `max_hold` expire instead of being grabbed. To start clean, reject the held releases in the Queue first.
