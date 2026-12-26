# St John's Photo Club

Jekyll site using the [minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) theme (gem).

## Run locally
    bundle install
    bundle exec jekyll serve

## Docs
- `docs/color-palette.md` - colour palette
- `docs/google-calendar.md` - calendar setup

## Deploy
Push to `main`; GitHub Actions publishes to Pages. In repo Settings, Pages, set Source to "GitHub Actions" and the custom domain to stjohnsphotoclub.com. At your DNS host add A records for the apex (185.199.108.153, .109.153, .110.153, .111.153) and a `www` CNAME to `<user>.github.io`. Enable Enforce HTTPS.
