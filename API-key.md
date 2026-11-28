autobrr, webhooks and the UI authenticate with improvearr's API key (the `X-Api-Key` header or `?apikey=`). improvearr uses the first valid key it finds:

1. `server.api_key` in the config, or the file named by `server.api_key_file` (see [Keeping secrets out of the config file](Keeping-secrets-out-of-the-config-file)),
2. the `IMPROVEARR_API_KEY` environment variable,
3. the key saved in the database.

If neither the config nor the environment gives a valid key, improvearr generates one on first start-up, saves it in the database and keeps using it after restarts. It's 32 lowercase hex characters, the same format as Sonarr and Radarr keys. The key itself is never written to the log; start-up only notes that one was generated (`no valid server.api_key configured; generated one …`) or that the saved one is in use (`using the API key saved in the database`). Copy it from *Settings → Security* into autobrr.

*Settings → Security* shows where the key comes from, and can reveal or copy it. When it's the key saved in the database, **Regenerate** replaces it with a new one straight away (update autobrr and webhooks afterwards; other open UI tabs need a reload). A key set in `server.api_key`, `server.api_key_file` or `IMPROVEARR_API_KEY` can't be regenerated there: change it where it's set.

A key is not valid if it's shorter than 32 characters or is the placeholder from `config.example.yml`. improvearr ignores it, logs a warning, and falls back to the next source. To use your own key, set `server.api_key`. The saved key stays in the database and is used again if you remove it.
