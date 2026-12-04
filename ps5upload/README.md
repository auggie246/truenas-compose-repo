# ps5upload

Engine + web UI for [ps5upload](https://github.com/phantomptr/ps5upload), LAN-only via Traefik's internal `http`/`https` entrypoints.

## Deploy
1. Create the data and packages datasets referenced in `.env`, owned by the `apps` user (568). The image ignores `PUID`/`PGID` env vars, so the compose sets `user:` instead.
2. `cp example.env .env` and set every value.
3. DNS: add a rewrite on your local resolver pointing `PS5UPLOAD_DOMAIN` at the Traefik host's IP (see `traefik-v3/README.md`).
4. `docker compose up -d`, then open `https://<PS5UPLOAD_DOMAIN>`.

## Why the engine port is published
Upstream uses `network_mode: host` because a stream install makes the PS5 download the package *from the engine*. On the `proxy` bridge network the engine would hand the PS5 an unreachable 172.x address, and the PS5 fetch does not go through Traefik. So port 19113 is published on the host and `PS5UPLOAD_PKG_HOST_IP`/`PS5UPLOAD_PKG_HOST_PORT` point the PS5 at `HOST_LAN_IP:ENGINE_HOST_PORT`. The PS5's package fetch skips the engine's allowlist.

## Notes
- `PS5UPLOAD_ALLOW_IP` is checked against the direct TCP peer. Through Traefik that peer is Traefik's container IP, so the `proxy` network subnet must be in the list; Traefik's `ps5upload-lan-only` allowlist does the real client filtering. Direct `http://<HOST_LAN_IP>:19113` access is filtered by the LAN range.
- The engine has no password. Never route it through the `-external` entrypoints.
- The browser's Play feature, controllers and mic need HTTPS, which Traefik provides. The engine's own HTTPS port (19114) is not published.
- Large browser uploads through Traefik can hit the internal `https` entrypoint's default timeouts; uploading via `http://<HOST_LAN_IP>:19113` or copying files into `PKGS_LOCATION` avoids that.
