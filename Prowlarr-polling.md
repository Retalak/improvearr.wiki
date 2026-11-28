Each poll asks Prowlarr for the latest releases with an empty query, and Prowlarr sends that request live to every indexer (or only those in `indexer_ids`). This load is on top of the *arrs' own RSS sync. `prowlarr.interval` defaults to `15m`, and improvearr logs a warning if it's below `10m`, since polling that often can get you rate-limited or banned. Check your trackers' rules, as limits are often per-account - meaning it is additive. E.g. if two apps are polling every 30 minutes, you are polling **every 15 minutes on average**. Prowlarr polling in improvearr is global, so adding more *arr instances to it does not create more requests.

The time of the last poll is saved in the database. After a restart, improvearr waits out the rest of the interval instead of polling right away, so restarting doesn't add requests to your indexers.

When Prowlarr is configured it is listed under **Apps** in the web UI's sidebar, with a dot showing whether improvearr can reach it. Hovering over it shows when the last sync ran and what it found, and when the next one is due, e.g.:

```
Last sync: 50m ago - 569 releases, 569 new, 11 queued
Next sync: 5m
```

The connection check only calls Prowlarr's own status endpoint, so it does not query your indexers.
