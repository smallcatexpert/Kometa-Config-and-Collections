# Kometa Config and Collections

Kometa manages collections in my Plex movie libraries and reports unmanaged collections in my TV library. PosterFlow handles artwork. The [configuration](config.yml) uses collection files from this repository and has no overlay files or asset directory configured.

## Collections

| File | Collections | How movies are selected |
| --- | --- | --- |
| [Franchises](franchise-collection.yml) | Automatically generated franchise collections | TMDb collection membership |
| [Custom collections](custom-collection.yml) | Cloverfield, Dollars, and Grindhouse | Individual TMDb movie IDs |
| [Dolby Vision FEL and MEL](fel-mel-collection.yml) | Full Enhancement Layer (FEL) and Minimum Enhancement Layer (MEL) | Radarr tags `fel` and `mel` |
| [Home theater reference collections](reference-audio-video-collection.yml) | Reference Audio, Reference Video, and Ultimate Bass | Curated TMDb lists with corresponding Radarr item tags |

Each movie collection needs at least two matching movies in the same Plex library. Kometa syncs membership and removes configured collections once they fall below two matches. The library cleanup also removes Plex collections marked as Kometa-managed that contain fewer than two items. Manual collections outside the configured builders are left alone.

The franchise file uses TMDb membership and leaves artwork to PosterFlow. It adds *A Quiet Place: Day One* to **A Quiet Place** by movie ID. The **Alien** collection also includes the entire TMDb **Prometheus** collection, currently *Prometheus* and *Alien: Covenant*. Title overrides include **Star Wars** and **Hercule Poirot**.

## What Kometa changes

- **Radarr and Sonarr** — Automatic additions, upgrades, and searches are disabled. Kometa preserves monitoring for existing titles. If you enable additions later, new Radarr movies will be monitored with minimum availability set to `released`, and Sonarr will monitor all episodes of new shows.
- **Radarr tags** — FEL and MEL read existing tags. The reference collections apply `reference-audio`, `reference-video`, and `ultimate-bass` to matching movies in Radarr.
- **Notifiarr** — Kometa sends collection changes, deletions, errors, run starts, run completions, and version notices. Clear an event’s value under `webhooks` to silence it.
- **Playlists** — The server-wide playlist report is disabled.

## Set up on Unraid

1. Back up your existing Kometa config. Copy [`config.yml`](config.yml) into the Unraid appdata folder mapped to the Kometa container's `/config`.
2. Match `Movies`, `Movies HD`, and `TV Shows` to your Plex library names. The config loads FEL and MEL in `Movies` only. `TV Shows` is available for Sonarr and Tautulli and reports unmanaged collections without changing them.
3. Set these environment variables on the Kometa container. Keep the real values in Unraid.

   | Variable | Value |
   | --- | --- |
   | `KOMETA_PLEX_URL` | Plex URL reachable from the container |
   | `KOMETA_PLEX_TOKEN` | Plex token |
   | `KOMETA_TMDB_API_KEY` | TMDb API key |
   | `KOMETA_RADARR_URL` | Radarr URL reachable from the container |
   | `KOMETA_RADARR_API_KEY` | Radarr API key |
   | `KOMETA_RADARR_ROOT_FOLDER` | Existing root folder as Radarr sees it |
   | `KOMETA_RADARR_QUALITY_PROFILE` | Existing Radarr quality profile name |
   | `KOMETA_SONARR_URL` | Sonarr URL reachable from the container |
   | `KOMETA_SONARR_API_KEY` | Sonarr API key |
   | `KOMETA_SONARR_ROOT_FOLDER` | Existing root folder as Sonarr sees it |
   | `KOMETA_SONARR_QUALITY_PROFILE` | Existing Sonarr quality profile name |
   | `KOMETA_TAUTULLI_URL` | Tautulli URL reachable from the container |
   | `KOMETA_TAUTULLI_API_KEY` | Tautulli API key |
   | `KOMETA_NOTIFIARR_API_KEY` | Notifiarr API key |

   Without Radarr, remove the `radarr` block and the FEL/MEL file entry. To keep the reference collections without Radarr, use a local copy of their YAML with the `item_radarr_tag` lines removed and point both libraries to that copy.

   Remove the `sonarr` or `tautulli` block if you skip that service. If your Sonarr version uses language profiles, adjust `language_profile` to match your setup. If you skip Notifiarr, remove both `notifiarr` and the `webhooks` block that routes events to it.

4. Start Kometa and check the log after its first run.

## Keeping Unraid in sync

Kometa reads the collection files from `main` on each run. GitHub may cache a previous version for a few minutes after a merge.

Kometa reads `/config/config.yml` locally. When you update [`config.yml`](config.yml) on GitHub, apply the same edits to your Unraid copy. If you fork this repository, change the collection URLs in both movie libraries to point to your fork.

### Move artwork to PosterFlow

If Plex still has Kometa overlays, remove them before your first PosterFlow artwork sync. In your local config, temporarily add `remove_overlays: true` to each affected library, including `TV Shows` if applicable. Run Kometa with the original poster backups still in place, verify the overlays are gone, then remove the temporary settings and run PosterFlow for the libraries it should manage.
