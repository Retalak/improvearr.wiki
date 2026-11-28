Releases that ended up rejected, superseded, expired or failed are deleted from the database 30 days after they were decided, or 7 days for releases that didn't match anything in the *arr. This check runs once an hour. Releases that are still held or in flight are never removed. A deleted release counts as new if it is seen again (failed releases stay on the blocklist).

Upgrades (imported or pushed releases) are kept for as long as their media is in the library. Once a day, improvearr asks each Sonarr/Radarr instance whether the episodes or movie behind each upgrade still exist. When all of them are gone (because the series or movie was deleted), the upgrade and its `max_upgrades` history are removed. If an instance can't be reached or returns any error other than 404 Not Found, nothing is removed for it that day. Upgrades for an instance that is no longer in the config are kept.

Both jobs write an `INFO` line to the activity log when they remove something.
