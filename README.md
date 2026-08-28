# my-searxng

Personal [SearXNG](https://docs.searxng.org/) theme — **`mocha`**, a
[Catppuccin Mocha](https://catppuccin.com/palette/mocha/) reskin of the stock
`simple` theme. Bind-mounted into the Docker container via NixOS: no image
patching, no build pipeline, survives image upgrades.

```
NixOS host ── docker (searxng) ── caddy reverse proxy ── your domain
                    ↑ ro mounts from this repo
```

## Layout

```
templates/mocha/          Jinja templates (thin copies of simple's, extends retargeted
                          to mocha/base.html which injects the stylesheet)
static/themes/mocha/
├── css/mocha.css         THE theme: ~100 CSS variable remaps + polish layer
├── img/favicon.svg       custom mocha favicon
└── (symlinks)            sxng-core.min.js, sxng-{ltr,rtl}.min.css, chunk/,
                          img/*.png → ../simple/…  (dangling on the host on
                          purpose — they resolve inside the container and
                          auto-track image upgrades)
test/                     throwaway container settings (gitignored, no secrets)
```

## Wiring it into your instance

SearXNG treats every directory under `searx/templates/` as a theme (`os.listdir`),
and `url_for('static')` rewrites bare filenames into `static/themes/<active-theme>/`
— which is why the symlinked compiled assets work.

Bind-mount this repo's `templates/mocha` and `static/themes/mocha` into the
container at those paths (read-only), then set `ui.default_theme: mocha` in your
`settings.yml` — or pick it per-browser via Preferences → Theme.

## Iterating

```bash
# edit templates/mocha/*.html or static/themes/mocha/css/mocha.css, then:
docker restart searxng
# …and hard-refresh the browser (Ctrl+Shift+R) — CSS is cached ~30s
```

Rebuild (`nixos-rebuild switch`) is only needed when adding/removing mounts,
never for content changes.

## Palette map (highlights)

| Role | Var | Hex |
|---|---|---|
| page background | `--color-base-background` | `#1e1e2e` base |
| header / cards | `--color-header-background` | `#181825` mantle |
| search input | `--color-search-background` | `#11111b` crust |
| text | `--color-base-font` | `#cdd6f4` |
| result titles | `--color-result-link-font` | `#89b4fa` blue |
| active tab | `--color-categories-item-selected*` | `#cba6f7` mauve |
| success / error / warning | | `#a6e3a1` / `#f38ba8` / `#f9e2af` |

Full mapping in [`static/themes/mocha/css/mocha.css`](static/themes/mocha/css/mocha.css).

## Theme quirks learned the hard way

- simple's dark palette sits on `:root.theme-dark` (specificity 0,2,0) — the
  override must tie that, not use `html.theme-dark` (0,1,1), or it loses
  regardless of load order.
- `--color-search-shadow` / `--color-autocomplete-shadow` are consumed as
  **complete** `box-shadow` values, not colors.
- this SearXNG version styles active category tabs underline-only (no fill),
  so `--color-categories-item-selected-font` must be readable on dark.
- thumbnails are hidden via `.result a.thumbnail_link { display:none }` —
  video duration badges live inside that wrapper and disappear with them.
- WhiteNoise stats every static file at startup: a broken symlink in the
  theme dir crashes the worker at boot.

## After upgrading the SearXNG image

The symlinks keep assets current automatically, but template copies can drift
from upstream. Diff and port changes:

```bash
for f in base index results preferences stats info 404 page_with_header; do
  docker exec searxng cat /usr/local/searxng/searx/templates/simple/$f.html \
    | diff - templates/mocha/$f.html
done
```

(Intentional diffs: the `extends` lines, `theme-dark` class, stylesheet
injection in `base.html`, colors in `manifest.json`.)

## Verify (throwaway container)

```bash
docker run -d --name searxng-mocha-test -p 127.0.0.1:8888:8080 \
  -v $PWD/templates/mocha:/usr/local/searxng/searx/templates/mocha:ro \
  -v $PWD/static/themes/mocha:/usr/local/searxng/searx/static/themes/mocha:ro \
  -v $PWD/test/settings.yml:/etc/searxng/settings.yml:ro \
  searxng/searxng:2026.8.22-9fea41204
# then curl http://127.0.0.1:8888/ — expect theme-dark + themes/mocha/css/mocha.css
```
