# console-skills-market

Skill package market for the AI group console project (Electron app in D:\控制台).

## Layout

- `index.json` — market index. The installer reads this first, then fetches the matching release asset.
- `skills/<id>/manifest.json` — manifest source for each skill.
- GitHub Releases — one release per skill version. Asset name: `<skill>-<version>.zip`, manifest.json at the zip root.

## How the app pulls

```
GET https://api.github.com/repos/liudagejianghua123/console-skills-market/releases/latest            

```

Pick the asset from `assets[].browser_download_url`, verify sha256, unzip, validate manifest.

Note: unauthenticated GitHub REST API allows 60 requests per hour per IP. Handle `403` together with the `X-RateLimit-Reset` header; never fail silently.

## Manifest fields

`id`, `name`, `version`, `roles[]`, `permissions[]`, `prompt`, `tools[]`.
