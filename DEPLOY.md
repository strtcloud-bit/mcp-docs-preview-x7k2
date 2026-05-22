# Deploying the ASCN docs

Two paths. Pick A if you want a turnkey setup; pick B if you want full control.

## Path A — Mintlify hosted (recommended)

Free for OSS, fastest path to a public docs site.

1. Sign up at <https://mintlify.com>.
2. Connect this GitHub repo to your Mintlify workspace.
3. In the Mintlify dashboard, set the **docs root** to `ascn-data-mcp/docs/v2/` (or `docs/v2/` if you split the repo).
4. Push to `main` — Mintlify auto-builds and deploys to `<orgname>.mintlify.app`.
5. Add the custom domain `docs.ascn.ai`:
   - In Mintlify: **Settings → Custom Domain → Add `docs.ascn.ai`**.
   - In your DNS: add a `CNAME` record `docs` → `cname.mintlify.app` (or the host Mintlify shows).
   - TLS is provisioned automatically.

PRs get preview URLs by default. Pull-request previews share the same theme as production.

## Path B — Self-host on Vercel (or any static host)

Build a static site locally and ship it anywhere.

1. Build:

   ```bash
   cd docs/v2
   npx mintlify build
   ```

   Output lands in `dist/`.

2. Deploy to Vercel:
   - **Framework preset**: Other
   - **Root directory**: `docs/v2`
   - **Build command**: `npx mintlify build`
   - **Output directory**: `dist`
   - Add domain `docs.ascn.ai` in Vercel settings, point DNS at Vercel.

Any other static host (Netlify, Cloudflare Pages, S3+CloudFront) works the same way — just upload the contents of `dist/`.

## CI: broken-link check

`.github/workflows/docs-preview.yml` runs `mintlify broken-links` on every PR that touches `docs/v2/`. It fails the build if any internal link is dead.

## Troubleshooting

- **Build fails with "page not found in navigation"** — every page listed in `docs.json` must exist as a file. Run `npx mintlify dev` locally to surface the same error.
- **Component renders as raw JSX** — the file is probably `.md` instead of `.mdx`. Rename it.
- **Logo doesn't show** — paths in `docs.json` are absolute from the docs root. `/logo/light.svg` resolves to `docs/v2/logo/light.svg`.
