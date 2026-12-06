# Wrapped

A year-in-review page for one Jellyfin server. It reads Playback Reporting and the activity log, and opens from the dashboard.

This build is for **Jellyfin 12.4** only.

## Add it to a server

Sign in as an admin on that server.

1. Open **Dashboard → Plugins → Repositories**.
2. Add a repository. Leave the existing Jellyfin repository in the list.
   - **Name:** `Wrapped`
   - **URL:** `https://raw.githubusercontent.com/cybermonkey144/jellyfin-wrapped-site/plugin/manifest.json`
3. Open the plugin catalog. Install **Wrapped 0.1.0.0**.
4. Restart Jellyfin when it asks.

The server downloads the plugin itself. It has to be able to reach `raw.githubusercontent.com`.

After the restart, open **Dashboard → Plugins → Wrapped**. That entry is in the dashboard drawer, so it is available to admins. It is not a tab on the home screen beside Movies and Shows.

Playback Reporting needs to be installed. Wrapped reads its database. Plays from before that database’s first row are filled in from Jellyfin’s activity log.

With the date fields empty, the window is 1 January of this year through today, in Asia/Jerusalem. The other settings are the 60-second minimum, the 4-hour cap, and whether a longer play is counted as the cap or dropped.

## Where this catalog lives

The manifest above is the `plugin` branch of `jellyfin-wrapped-site`. The GitHub Page stays on `main` and is not part of the plugin install.

`./package.sh` builds `dist/wrapped_0.1.0.0.zip`. `./publish-repo.sh` copies that zip, `manifest.json`, and this README to the `plugin` branch.
