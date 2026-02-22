# *arr Media Stack with Jellyfin — Docker Compose Guide

> Based on a working setup running on a UGREEN DXP4800 Plus NAS (but applies to Synology, Unraid, or any Linux box).

---

## What This Stack Does

Automate your entire media library: request a show or movie, and it finds, downloads, extracts, organises, and serves it — completely hands-off. Your family sees a Netflix-style interface; you never touch a torrent manually.

---

## The Full Stack

| Service | Port | Role |
|---|---|---|
| Jellyfin | 8096 | Media server — streams to any device |
| Sonarr | 8989 | TV show manager |
| Radarr | 7878 | Movie manager |
| Readarr | 8787 | Ebook/audiobook manager |
| Prowlarr | 9696 | Indexer hub — connects to all *arrs |
| Bazarr | 6767 | Automatic subtitle downloader |
| qBittorrent | 8080 | Torrent client (VPN-routed) |
| Gluetun | — | VPN tunnel (Surfshark) |
| Jellyseerr | 5055 | Family-friendly request UI |
| FlareSolverr | 8191 | Cloudflare bypass for indexers |
| Recyclarr | — | Syncs TRaSH quality profiles (3am cron) |
| Unpackerr | — | Auto-extracts RAR/ZIP downloads |

---

## How It All Connects (The Flow)

```
Jellyseerr → Sonarr/Radarr → Prowlarr → Indexers
                                              ↓
                                       qBittorrent (via Gluetun VPN)
                                              ↓
                                         Unpackerr
                                              ↓
                                    Sonarr/Radarr import
                                              ↓
                                         Jellyfin
```

1. **Someone requests** a movie/show via Jellyseerr ("I want to watch X")
2. **Jellyseerr** tells Radarr (movies) or Sonarr (TV) to grab it
3. **Prowlarr** searches your configured indexers and returns the best result
4. **FlareSolverr** handles any Cloudflare-protected indexers automatically
5. **qBittorrent** downloads it — all traffic tunnelled through **Gluetun** (VPN)
6. **Unpackerr** watches the download folder and extracts any RAR/ZIP archives
7. **Sonarr/Radarr** detect the completed download, rename it, and hard-link it into `/volume1/data/media/`
8. **Jellyfin** picks it up and adds it to the library
9. **Bazarr** fetches subtitles automatically

---

## Directory Structure

```
/volume1/docker/          ← all container config/appdata
/volume1/data/
  media/
    movies/
    tv/
    music/
    books/
  torrents/
    movies/
    tv/
    music/
    books/
    incomplete/
```

**Critical:** Sonarr/Radarr, qBittorrent, and Jellyfin must all mount `/volume1/data` as the same path inside their containers. This enables hard links — files aren't duplicated between your `torrents/` and `media/` folders, saving disk space.

---

## Why Gluetun (VPN) Is Non-Negotiable

qBittorrent runs as a **network dependency of Gluetun** in Docker Compose. This means all of qBittorrent's traffic is forced through the VPN — if the VPN drops, the torrent client loses internet entirely (kill switch behaviour built in).

```yaml
qbittorrent:
  network_mode: "service:gluetun"
  depends_on:
    - gluetun
```

Your ISP sees only an encrypted VPN connection, not torrent traffic. Surfshark works well here; configure it with `WIREGUARD_PRIVATE_KEY` and `SERVER_COUNTRIES` env vars in Gluetun.

---

## Quality Profiles: TRaSH Guides + Recyclarr

Don't manually configure quality profiles — they're complex. Instead:

1. **TRaSH Guides** (trash-guides.info) maintain community-vetted quality profiles for Sonarr and Radarr
2. **Recyclarr** is a container that reads a YAML config and syncs these profiles directly to your *arrs via API

Recyclarr runs on a 3am cron and keeps your profiles up-to-date automatically. You define which profiles you want (e.g. `hd-bluray-web-x265`) in `recyclarr.yml` and it handles the rest.

---

## Readarr Note

Standard Readarr works for books, but the **`pennydreadful/bookshelf:hardcover`** image is a community fork with better Hardcover.app integration for book metadata. Worth it if you care about ebook/audiobook organisation.

---

## Hardware: UGREEN DXP4800 Plus

The DXP4800 Plus has an Intel N100 with **Intel Quick Sync**. Jellyfin picks this up automatically for hardware transcoding — multiple simultaneous streams without breaking a sweat. In your Jellyfin Docker config, expose the GPU:

```yaml
devices:
  - /dev/dri:/dev/dri
```

Then in Jellyfin → Dashboard → Playback → enable Intel Quick Sync (QSV) hardware acceleration.

---

## Deployment: Always Use Docker Compose

**Do not use the GUI Docker deployers** (UGOS app, Synology Container Manager for complex stacks). They have networking bugs that bite you hard — especially with Gluetun's network_mode passthrough.

Write a single `docker-compose.yml`, deploy via SSH:

```bash
ssh Aran@192.168.50.90
cd /volume1/docker
docker compose up -d
```

Keep your compose file in git. When you update, `docker compose pull && docker compose up -d`.

---

## Setup Order

1. **Gluetun** — get VPN working first, confirm your IP changes
2. **qBittorrent** (via Gluetun) — test a download
3. **Prowlarr** — add indexers
4. **Sonarr + Radarr + Readarr** — connect to Prowlarr + qBittorrent
5. **Recyclarr** — sync TRaSH quality profiles
6. **Jellyfin** — point at `/volume1/data/media`, enable QSV
7. **Bazarr** — connect to Sonarr/Radarr
8. **Unpackerr** — connect to qBittorrent + *arrs via API keys
9. **Jellyseerr** — connect to Jellyfin + Sonarr + Radarr
10. **FlareSolverr** — add URL to Prowlarr settings

Done. Give your family the Jellyseerr URL and never answer "can we get X?" again.
