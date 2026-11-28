The web UI login is kept in improvearr's database, not in `config.yml`. The username and password are stored together as one bcrypt hash, so neither can be read back from the database, not even the username.

**First start.** Until a login is set up, the UI shows a setup page instead of the app. Choose a username and a password of at least 8 characters there and you're signed in. Or click **Continue without a login** below the form, tick the box and confirm. That's only safe if improvearr is protected another way, such as a reverse proxy that asks for its own login, or a network only you can reach: without a login, anyone who can reach improvearr can change its settings and read its API key. While no login is set up, the UI isn't served at all. The API still needs the API key.

**Changing it.** *Settings → Security → Login* changes the username and password, turns the login off, or sets one up again. Changing or turning off the login needs the current username and password. A change takes effect at once and signs every other browser out.

**Forgotten login.** Remove it from the database, then restart improvearr and set up a new one in the UI:

```bash
./bin/improvearr reset-login -config config.yml
docker exec improvearr improvearr reset-login   # in Docker
```

Signing in sets a cookie that lasts 30 days and is scoped to improvearr's path (`url_base`, or `/`); **Sign out** at the bottom of the sidebar ends the session on the server too, so a copy of the cookie stops working. Changing the username, password or API key signs every browser out. After 10 failed sign-ins within 15 minutes from one address, improvearr refuses sign-ins from that address until the oldest failure is 15 minutes old. Behind a reverse proxy every client has the proxy's address. Sending the same wrong credentials again doesn't count as another failure, so a proxy that forwards its own basic auth header doesn't trigger the limit. Forms and API calls that change something are refused when a browser sends them from another site. improvearr doesn't use the browser's basic auth prompt, because browsers send those credentials to every path under the one that asked for them, so with improvearr at the root of a site (`https://example.com/`) they'd also go to other apps on it (`https://example.com/sonarr`). Requests that already carry a basic auth `Authorization` header with the right username and password, such as from a script or a reverse proxy, are still let in.
