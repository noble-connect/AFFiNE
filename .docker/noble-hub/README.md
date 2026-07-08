# Noble Hub Overlay Image

Custom Docker image that overlays Noble Medical Group branding + auth gate on top of the official `ghcr.io/toeverything/affine:stable` image.

## What it does

1. **Text rebrand** — `AFFiNE` / `Affine` display strings → `Noble Hub` (preserves code identifiers like `AffineCloud`)
2. **Auth gate** — Anonymous visitors are redirected to `/sign-in` before any Demo Workspace is shown. Prevents the "public sign-in-not-required" UX that upstream ships with self-host mode.
3. **Local asset serve** — Rewrites CDN URLs (`prod.affineassets.com`) to serve from our own domain.
4. **Optional overrides** — Any files placed under `overrides/` get copied over `/app/static/` in the final image (custom favicons, logos, static pages).

## Image tag

Published to `ghcr.io/noble-connect/affine:latest` by the workflow at `.github/workflows/build-noble-hub.yml` on every push to the `noble-hub` branch.

## How to customize

- **Static assets** (favicon, logo images, custom pages): drop into `overrides/` mirroring the container's `/app/static/` structure. E.g. `overrides/favicon.ico` overrides the AFFiNE favicon.
- **Sed patterns**: edit the `RUN sed -i ...` block in `Dockerfile` to add/modify text substitutions.
- **Auth gate logic**: edit `auth-gate.js`. Runs BEFORE the AFFiNE app boots.

## Development workflow

```bash
git checkout noble-hub
# ...edit files under .docker/noble-hub/...
git commit -am "customization: <what you changed>"
git push origin noble-hub
```

GitHub Actions builds the image (~3-5 min), pushes to `ghcr.io/noble-connect/affine:latest`. EasyPanel auto-pulls on next deploy trigger, or you can force a deploy from the EasyPanel dashboard.

## Syncing with AFFiNE upstream

To pick up a new AFFiNE release:

```bash
git fetch upstream
git checkout noble-hub
git merge upstream/canary
git push origin noble-hub
```

The overlay approach means we don't fight merge conflicts on 10,000+ upstream files — we only maintain the small overlay layer.
