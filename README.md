# media-json-sync

media-json-sync is a small automation that keeps a `menus.json` file up to date from an upstream source. A scheduled GitHub Actions workflow (`.github/workflows/sync.yml`) fetches `https://moviecdi.cloudbd.one/static-api/menus.json` every six hours (and on manual trigger) and commits the result as `menus.json`. Note: the `menus.json` currently in the repository is not menu data — it is a Cloudflare "Attention Required" error page, because the upstream host blocked the last fetch; the next scheduled run will overwrite it if the fetch succeeds.
