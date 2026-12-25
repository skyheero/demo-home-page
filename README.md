# Demo Home Page

A tiny static page used to try Sveltia CMS with a GitHub content workflow.

## Git flow

1. Open `/demo-home-page/admin/` on the Pine64 portal.
2. Sign in to GitHub with a fine-grained personal access token that can write to this repository.
3. Edit and publish the Home Page entry. Sveltia commits `content/home.json` to `main`.
4. Open or reload `/demo-home-page/`. The page fetches the latest public JSON from this repository.

The public page is served by Pine64 Nginx. The repository is public, so the content and media are public. The CMS token is entered in the browser and is not stored in this repository.

## Files

- `index.html` is the public page.
- `admin/index.html` and `admin/config.yml` are the Sveltia CMS editor and config.
- `content/home.json` is the content edited in Sveltia.
- `media/` holds uploaded public images.

The CMS loads from unpkg. The public page reads JSON from `raw.githubusercontent.com` so content edits can appear on Pine64 without a separate repository sync service.
