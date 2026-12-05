# SoulSync

[SoulSync](https://github.com/Nezreka/SoulSync) music (and video) manager, LAN-only via Traefik's internal `http`/`https` entrypoints.

## Deploy
1. Create the datasets referenced in `.env`, owned by the `apps` user (568). The image's entrypoint remaps its user to `PUID`/`PGID`, so the env vars are enough.
2. `cp example.env .env` and set every value.
3. DNS: add a rewrite on your local resolver pointing `SOULSYNC_DOMAIN` at the Traefik host's IP (see `traefik-v3/README.md`).
4. The servarr stack's external `mediarr` network must exist (`docker network create mediarr` if it does not).
5. `docker compose up -d`, then open `https://<SOULSYNC_DOMAIN>`.

## Connecting to the servarr stack
SoulSync sits on `mediarr`, so in Settings -> Connections use:
- Prowlarr: `http://prowlarr:9696` (API key from Prowlarr -> Settings -> General)
- Jellyfin: `http://jellyfin:8096`
- qBittorrent: `http://<truenas-lan-ip>:8088`. qBittorrent shares gluetun's network namespace and gluetun is not on `mediarr`, so it is reached through the host port. Its download folder is mounted at `/data/torrents` in both containers, so file paths match.

Use a qBittorrent category for SoulSync so Sonarr/Radarr don't pick up its music grabs.

## Notes
- Spotify's callback port is moved from 8888 to 8890 because gluetun publishes 8888 on the host. In the Spotify developer dashboard and SoulSync, use `http://<truenas-lan-ip>:8890/callback` (Spotify only allows plain http on loopback, so if it refuses, open SoulSync on the TrueNAS box itself or tunnel the port to `127.0.0.1:8890`).
- The SoulSync Player app's remote streaming port (8443) is not published. Uncomment it only if you want streaming outside the LAN.
- slskd (Soulseek) is not included. Run it separately and point it at `DOWNLOADS_LOCATION` if you want the Soulseek source.
