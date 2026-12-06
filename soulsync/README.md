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

## slskd (Soulseek)
`slskd` runs with `network_mode: container:gluetun`, inside the servarr stack's gluetun, so Soulseek traffic goes through the VPN. gluetun publishes 5030.
- Deploy the servarr stack first; slskd can't start until the `gluetun` container exists. If gluetun is recreated (update, config change), run `docker compose restart slskd` here.
- Create `SLSKD_APPDATA_LOCATION` and `SLSKD_INCOMPLETE_LOCATION` owned by 568. Keep the incomplete folder on the same dataset as `DOWNLOADS_LOCATION`.
- In SoulSync, Settings -> Downloads -> Sources -> Soulseek: URL `http://<truenas-lan-ip>:5030`, API key `SLSKD_API_KEY`, download folder `/app/downloads`.
- The music library is shared read-only. Soulseek bans users who share nothing.
- The listen port (50300) isn't reachable from outside: ProtonVPN forwards one port and qBittorrent uses it. slskd still works by connecting out, with fewer results.

## Notes
- Spotify's callback port is moved from 8888 to 8890 because gluetun publishes 8888 on the host. In the Spotify developer dashboard and SoulSync, use `http://<truenas-lan-ip>:8890/callback` (Spotify only allows plain http on loopback, so if it refuses, open SoulSync on the TrueNAS box itself or tunnel the port to `127.0.0.1:8890`).
- The SoulSync Player app's remote streaming port (8443) is not published. Uncomment it only if you want streaming outside the LAN.
