# Navidrome

[Navidrome](https://www.navidrome.org) music server and Subsonic API, LAN-only via Traefik's internal `http`/`https` entrypoints. Settings follow the TrueNAS community app (`ix-dev/community/navidrome` in truenas/apps).

## Deploy
1. Create a dataset for `APPDATA_LOCATION` owned by the `apps` user (568:568). The container runs as `PUID:PGID` directly, so it must be able to write there.
2. Point `MUSIC_LOCATION` at the same library SoulSync writes to (SoulSync's `MUSIC_LOCATION`). It is mounted read-only, so 568 only needs read access.
3. `cp example.env .env` and set every value.
4. DNS: add a rewrite on your local resolver pointing `NAVIDROME_DOMAIN` at the Traefik host's IP (see `traefik-v3/README.md`).
5. `docker compose up -d`, then open `https://<NAVIDROME_DOMAIN>` and create the admin user on first visit.

## Notes
- New music from SoulSync is picked up by Navidrome's file watcher; a full rescan can be started from the UI.
- Subsonic clients (Symfonium, Feishin, Substreamer, ...) use `https://<NAVIDROME_DOMAIN>` with your Navidrome login. Because the routers are LAN-only, they only work on the LAN or over a VPN whose range is in `ALLOWED_SOURCE_RANGE`.
- Extra settings go in as `ND_*` environment variables, see https://www.navidrome.org/docs/usage/configuration-options/.
