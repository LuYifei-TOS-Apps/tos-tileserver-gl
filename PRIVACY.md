# TileServer GL on TOS privacy policy

The NAS administrator operates the service and manages access to its tile archives, style configurations, logs and backups.

## Processing and storage

TileServer GL serves the geographical data, imagery, and styles the administrator configures. Tile archives can contain coordinates and other data supplied by their publishers. The Docker volume mounted at `/data` contains the configuration and locally managed archives. Logs may record request paths and operational details.

## Sharing and external services

The service listens on NAS loopback by default. Clients able to reach the service can request its configured tile data. The bundled raster sample works offline. Custom styles or cloud archives can cause the service or browser to contact the providers identified in their configuration. The starter configuration disables remote and inline static-map marker image inputs. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The NAS administrator manages data visibility, logs, retention and deletion. Remove the relevant archive and associated source configuration to unpublish it, then restart the container. Verify TOS data options before removing the whole Docker volume. Use this repository's issue tracker for packaging support and omit private map data and unredacted logs.
