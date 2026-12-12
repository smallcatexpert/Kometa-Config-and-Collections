# Kometa Config and Collections

Kometa manages collections in my Plex movie libraries and reports unmanaged collections in my TV library. PosterFlow handles artwork. The [config template](config.yml.template) uses collection files from this repository and has no overlay files or asset directory configured.

## Collections

| File | Collections | How movies are selected |
| --- | --- | --- |
| [Franchises](franchise-collection.yml) | Automatically generated franchise collections | TMDb collection membership |
| [Custom collections](custom-collection.yml) | Cloverfield, Dollars, and Grindhouse | Individual TMDb movie IDs |
| [Dolby Vision FEL and MEL](fel-mel-collection.yml) | Full Enhancement Layer (FEL) and Minimum Enhancement Layer (MEL) | Radarr tags `fel` and `mel` |
| [Home theater reference collections](reference-audio-video-collection.yml) | Reference Audio, Reference Video, and Ultimate Bass | Curated TMDb lists with corresponding Radarr item tags |

Each collection needs at least two matching movies in the same Plex library. Kometa syncs membership and removes configured collections once they fall below two matches. The library cleanup also removes Plex collections marked as Kometa-managed that contain fewer than two items. Manual collections outside the configured builders are left alone.

The franchise file uses TMDb membership without pulling in TMDb collection artwork. It preserves the configured Hercule Poirot title and uses TMDb's groupings. The built-in franchise preset's extra movies and merged groups are no longer applied, so some memberships may change on the first run.

## Set up on Unraid

1. Back up your existing Kometa config. Copy [`config.yml.template`](config.yml.template) to `config.yml` in the Unraid appdata folder mapped to the Kometa container's `/config`.
2. Match `Movies`, `Movies HD`, and `TV Shows` to your Plex library names. The template loads FEL and MEL in `Movies` only. `TV Shows` is available for Sonarr and Tautulli and reports unmanaged collections without changing them.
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

   Remove the `sonarr`, `tautulli`, or `notifiarr` block for any of those services you don't use. If your Sonarr version uses language profiles, adjust `language_profile` to match your setup. Webhook events are blank by default. To route an event to Notifiarr, set its value to `notifiarr` in your local config, for example `error: notifiarr` under `webhooks`.

4. Start Kometa and check the log after its first run. The collection URLs track `main`, so merged changes are picked up on the next run.

### Move artwork to PosterFlow

If Plex still has Kometa overlays, remove them before your first PosterFlow artwork sync. In your local config, temporarily add `remove_overlays: true` to each affected library, including `TV Shows` if applicable. Run Kometa with the original poster backups still in place, verify the overlays are gone, then remove the temporary settings and run PosterFlow for the libraries it should manage.
