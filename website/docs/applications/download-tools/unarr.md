---
title: "Unarr"
description: "Sonarr, Radarr, Prowlarr and Lidarr replaced by one lightweight binary with the same APIs and web UIs"
---

Homepage: [https://github.com/unarr-hq/unarr](https://github.com/unarr-hq/unarr)

Unarr is one small binary that replaces Sonarr, Radarr, Prowlarr and Lidarr: the same APIs, the
official web UIs and the same API keys, with the existing databases imported at first start. Each
application it replaces runs inside it as a *personality*, with its own port, database, settings and
API key.

## Usage

Set `unarr_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

By default only the `sonarr` personality runs. Its web interface can be found at
[http://ansible_nas_host_or_ip:8990](http://ansible_nas_host_or_ip:8990).

The image listens on the originals' ports: Sonarr `8989`, Radarr `7878`, Prowlarr `9696` and Lidarr
`8686`. Those ports are already used by the `sonarr`, `radarr`, `prowlarr` and `lidarr` roles, so
this role publishes the next free host port for each enabled personality:

| Personality | Container port | Host port |
| --- | --- | --- |
| `sonarr` | `8989` | `8990` |
| `radarr` | `7878` | `7879` |
| `prowlarr` | `9696` | `9697` |
| `lidarr` | `8686` | `8687` |

Only the ports of the personalities in `unarr_personalities` are published. Set all four with:

```yaml
unarr_personalities: "sonarr,radarr,prowlarr,lidarr"
```

Each host port can be changed with `unarr_sonarr_port`, `unarr_radarr_port`, `unarr_prowlarr_port`
and `unarr_lidarr_port`, and each container port with the matching `unarr_*_port_container`
variable when the port in a personality's settings is changed.

The container joins an `unarr` Docker network with the name of each enabled personality as an
alias, so containers attached to that network can reach Unarr as `unarr`, `sonarr`, `radarr`,
`prowlarr` or `lidarr`. With `unarr_available_externally: true` the Traefik router
`unarr.<your_domain>` points at the first enabled personality's web interface.

## Volumes

| Host directory | Container path | Purpose |
| --- | --- | --- |
| `unarr_data_directory` | `/config` | Unarr's own files, one folder per personality |
| `unarr_tv_directory` (`tv_root`) | `/tv` | TV library, Sonarr's default root folder |
| `unarr_movies_directory` (`movies_root`) | `/movies` | Movie library, Radarr's default root folder |
| `unarr_music_directory` (`music_root`) | `/music` | Music library, Lidarr's default root folder |
| `unarr_downloads_directory` (`downloads_root`) | `/downloads` | Completed downloads for imports |

The media and downloads paths match the ones the `sonarr`, `radarr`, `prowlarr` and `lidarr` roles
mount, so imported root folders and download client paths keep working. Add more mounts, for example
the originals' config folders for a first-start import or a binary you manage yourself, with
`unarr_optional_volumes`:

```yaml
unarr_optional_volumes:
  - "/path/on/nas/sonarr:/import/sonarr:ro"
  - "/path/to/fpcalc:/usr/local/bin/fpcalc:ro"
```

## Static tools

The image has no `fpcalc` or `ffprobe` binaries. The role can download a static build for the host
architecture into `unarr_tools_directory` (`{{ docker_home }}/unarr/tools`) and mount it read-only
where Unarr expects it. Both tools are off by default. Supported architectures are `x86_64`,
`arm64` and `armv7`; with either tool enabled on another architecture the role fails with a clear
message.

- `unarr_fpcalc_enabled: true` downloads chromaprint `fpcalc` `1.6.0` for Lidarr's audio
  fingerprints and mounts it at `/usr/local/bin/fpcalc`. It uses acoustid's `x86_64` release and
  Unarr's static `arm64` and `armv7` binaries, all verified with SHA-256 checksums. Only the
  `lidarr` personality uses it; without it Lidarr still runs and imports, and its health page
  reports the missing binary. If you change `unarr_fpcalc_version`, update the checksums in
  `unarr_fpcalc_checksums` to match.
- `unarr_ffprobe_enabled: true` downloads `ffprobe` from John Van Sickle's static FFmpeg builds for
  `amd64`, `arm64` or `armhf` (the `x86_64`, `arm64` and `armv7` host architectures) and mounts it
  at `/usr/local/bin/ffprobe`. The archive is verified against the MD5 file upstream publishes next
  to it. The default URL follows upstream's latest release; override `unarr_ffprobe_url` and
  `unarr_ffprobe_checksum` to pin a specific build.

## Settings

- `unarr_user_id` and `unarr_group_id` default to `1000`, and the container runs as that user and
  group so it can own and write the config directory. Set both to your host user, or set
  `unarr_container_user` directly to another `user:group`.
- `unarr_memory` limits the container, `512m` by default, and `unarr_image_version` defaults to
  `latest`; pin a release to update on purpose.
- `unarr_personalities` is the comma separated list of personalities to run, `sonarr` by default.
- `unarr_search_cache_minutes` defaults to `15` and sets `UNARR_SEARCH_CACHE_MINUTES`;
  `unarr_prowlarr_flaresolverr_concurrency` defaults to `1` and sets
  `UNARR_PROWLARR_FLARESOLVERR_CONCURRENCY`.
- `unarr_sonarr_backlog_minutes`, `unarr_radarr_backlog_minutes` and `unarr_lidarr_backlog_minutes`
  default to `1440` (one backlog search a day, `0` turns it off), and the matching
  `unarr_*_backlog_count` variables default to `1` search per run.
- `unarr_bind`, `unarr_import_from`, `unarr_ffprobe` and `unarr_fpcalc` map to `UNARR_BIND`,
  `UNARR_IMPORT_FROM`, `UNARR_FFPROBE` and `UNARR_FPCALC`. Empty values are not passed to the
  container, so the image defaults apply.
- `unarr_allowed_hosts` defaults to `*` and sets `SERVER__ALLOWEDHOSTS` on every personality, so
  the web UIs answer on the NAS IP address and hostname even when an imported `config.xml`
  restricts the value. Set a comma separated list of host names or IP addresses to restrict
  access, or `""` to leave each personality's own `config.xml` value alone. A refused request logs
  `The host '...' does not match an allowed host.`
- `unarr_optional_env` holds `RUST_LOG` and every environment override of the originals (except
  `SERVER__ALLOWEDHOSTS`, which has its own variable above), grouped per
  personality, such as `SONARR__SERVER__PORT`, `RADARR__AUTH__APIKEY`, `PROWLARR__LOG__LEVEL` or
  `LIDARR__APP__THEME`. All of them default to an empty value, and empty values are not passed to
  the container, so the role works without defining any of them. Set only what you need, quoted as
  strings:

  ```yaml
  unarr_optional_env:
    RUST_LOG: "info,unarr=debug"
    SONARR__APP__THEME: "dark"
    SONARR__AUTH__APIKEY: "change-me"
  ```

  The full list is in the upstream
  [configuration guide](https://github.com/unarr-hq/unarr/blob/main/docs/configuration.md#the-originals-settings).
  HTTPS is not served: with `SERVER__ENABLESSL` on, Unarr warns to put a reverse proxy in front.
