# Navidrome

[Navidrome](https://www.navidrome.org) music server and Subsonic API. Reachable on the LAN through Traefik's internal `http`/`https` entrypoints (LAN allowlist) and from the internet through `http-external`/`https-external`, the same way as Jellyfin. Settings follow the TrueNAS community app (`ix-dev/community/navidrome` in truenas/apps).

## Deploy
1. Create a dataset for `APPDATA_LOCATION` owned by the `apps` user (568:568). The container runs as `PUID:PGID` directly, so it must be able to write there.
2. Point `MUSIC_LOCATION` at the same library SoulSync writes to (SoulSync's `MUSIC_LOCATION`). It is mounted read-only, so 568 only needs read access.
3. `cp example.env .env` and set every value.
4. DNS: add a rewrite on your local resolver pointing `NAVIDROME_DOMAIN` at the Traefik host's IP (see `traefik-v3/README.md`).
5. External access: in Cloudflare, add a DNS record for `NAVIDROME_DOMAIN` pointing at your public IP, the same way as Jellyfin (the router already forwards to Traefik's external ports 81/444).
6. `docker compose up -d`, then open `https://<NAVIDROME_DOMAIN>` and create the admin user on first visit.

## Notes
- New music from SoulSync is picked up by Navidrome's file watcher; a full rescan can be started from the UI.
- Subsonic clients (Symfonium, Feishin, Substreamer, ...) use `https://<NAVIDROME_DOMAIN>` with your Navidrome login, at home or away.
- Because it is on the internet, create the admin user right after the first start and use a strong password. CrowdSec runs on the external entrypoints.
- If streams stall or seeking breaks behind the Cloudflare proxy, add the same cache bypass rule as Jellyfin (see `jellyfin/README.md`).
- Extra settings go in as `ND_*` environment variables, see https://www.navidrome.org/docs/usage/configuration-options/.
