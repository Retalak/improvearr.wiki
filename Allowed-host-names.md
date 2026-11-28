Set `server.allowed_hosts` (or *Settings → Security → Allowed host names*) to the names improvearr is reached by, and it refuses requests for any other name with `421 Misdirected Request`. This blocks DNS rebinding: a web page on another site that points its own name at improvearr's address, so your browser lets it read improvearr. That matters most with the login turned off, as the UI page carries the API key.

```yaml
server:
  allowed_hosts: [improvearr.example.com, improvearr, "*.lan"]
```

- IP addresses and `localhost` always work, so you can't lock yourself out of `http://<ip>:7979`.
- `*.example.com` allows every name below `example.com`.
- List every name in use: the one in your browser, the one your reverse proxy sends (nginx sends the upstream name unless you set `proxy_set_header Host $host`), and the one autobrr and other apps use, often the container name. A refused name is logged once: `request refused: host name not in server.allowed_hosts`.
- The Settings page won't save a list that leaves out the name it was opened by.
- Empty (the default) allows any name. Changes apply without a restart.

If you used an earlier version that asked for basic auth, your browser may keep sending those credentials to other apps until you restart it or clear its saved logins for the site.
