# Your billing catalog

This repository is **your** shop: names, prices, which apps sell which SKUs, optional first-login emails.

You **fork** this template, **you fill** it, **you open pull requests**. Your billing contact will sit with you on the JSON. You do **not** get the billing engine, write SQL, or run apply.

When `main` updates, we get a trigger and apply **this repo** to **your billing VM**. That apply is our job. The catalog is yours.

If you are on [`2keyapp/2key-seed-templates`](https://github.com/2keyapp/2key-seed-templates), `products` is empty on purpose — fork it into your org, then fill.

```
you fork → you fill (we help) → you PR → trigger → we apply on your VM
```

## How you work

1. Fork the template (first time) or use your existing fork.
2. Edit root [`catalog.json`](catalog.json) (and [`auth.json`](auth.json) if you need first-login emails). **[docs/recipes.md](docs/recipes.md)** and **[docs/catalog.md](docs/catalog.md)**. Copy [examples/sample-shop/](examples/sample-shop/) for shape, then **rename every key**.
3. Open a pull request into `main`. CI checks the file. If you added SKUs, run `npm ci && npm run validate` and commit `hosts.json` (your billing contact can do this with you).
4. After merge, we apply when the trigger hits **your** VM. Then check the shop.

## Do not

- Rename a live key (`"pgp"` → something else). That is a new SKU, not a rename.
- Delete a key people still pay for. Hide it: `"isActive": false`.
- Hand-edit `hosts.json` or `schemas/`.
- Put passwords or IdP secrets in git.

[docs/auth.md](docs/auth.md) is the first-login file. [docs/stand-up.md](docs/stand-up.md) and [docs/ci-and-ops.md](docs/ci-and-ops.md) are for **us** (help you fill; apply on trigger). You can ignore them.

## STEMSketch AuthZ (not part of the catalog apply)

- `dp-catalog.json` — the STEMSketch AuthZ catalog (export of `@2key/catalog-stemsketch`, generation 1). Billing checks machine credentials against it: set `DP_CATALOG_FILE` to this file. Needs a Better Auth build with the `path_prefix` algebra and `effect: "deny"`; billing refuses to start otherwise.
- `dp-owner-grants.json` — every STEMSketch action, unscoped. The org owner passes it when creating the org (`dp-cli signup --domain <org> --grants dp-owner-grants.json`), so the profiles below fit inside the root.
- Approving an import bot: `dp-cli csr approve <n> --grants dp-catalog.json --profile kb_bot --scope entity=@acme --scope ontology=physics`.

## STEMSketch pricing (open)

- `stemsketch_starter` is the USD 10/month subscription (one user, up to 3 devices).
- Meters `stemsketch.ai.tokens` and `stemsketch.video.minutes` are declared but not sold yet: no packs or prices until pricing is decided.
