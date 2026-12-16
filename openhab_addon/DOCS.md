# Home Assistant App: openHAB

This app runs **openHAB 5.2.5** (with **Java 21**) inside Home Assistant, including support for openHAB 5.x bindings such as **Home Assistant Bridge (`hassbridge`)**.

## Configuration

The following options are available in the app's **Configuration** tab:

- **`http_port`** (default: `8080`): Port for the openHAB web UI and REST API over HTTP.
- **`https_port`** (default: `8443`): Port for the openHAB web UI and REST API over HTTPS.

## Persistent Data & Backups

Your openHAB configuration and userdata are stored in Home Assistant's `addon_config` directory:

- `/config/conf` — Things, Items, Rules, Scripts, Sitemaps, and `services/addons.cfg`
- `/config/userdata` — JSONDB, Karaf configuration, and logs (`/config/userdata/logs`)
- `/backup/openhab` — Automatic `userdata` backups created during openHAB version upgrades

## Migrating from an Older Version (e.g. openHAB 4.x)

1. Back up your existing `conf` and `userdata` folders.
2. Install this app and copy `conf` and `userdata` into the new app's `addon_config` folder.
3. Before starting, delete `userdata/cache/*` and `userdata/tmp/*` so openHAB cleanly fetches the 5.x versions of your configured bindings, transformations, and UIs.

## Using Home Assistant Bridge (`hassbridge`)

1. Open the openHAB UI (`http://<home-assistant-ip>:8080`).
2. Go to **Settings → Things → + → Home Assistant Bridge**.
3. Connect to your Home Assistant instance using a Long-Lived Access Token.
