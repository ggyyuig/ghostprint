# Deployment checklist

## GitHub Pages (recommended)

1. Create a public GitHub repository and push the project root, including `/.kiro` and `LICENSE`.
2. In repository Settings → Pages, set the source to **GitHub Actions**.
3. Push to `main`; `.github/workflows/deploy-pages.yml` builds `dist/` and publishes it.
4. Put the resulting `https://<account>.github.io/<repo>/` URL in Devpost.

The Vite build uses a relative base, so the app works from a project subpath. No environment variables or secrets are required.

## Static hosts

The same `dist/` directory can be deployed to Netlify, Vercel, Cloudflare Pages, S3, or any static host. Build command: `pnpm build`; publish directory: `dist`.

## Before submitting

- Replace every `REPLACE_*` placeholder in `SUBMISSION.md`.
- Complete the factual Kiro usage record; do not claim a Kiro surface you did not use.
- Test the public URL in a private browser window and keep it accessible through the judging period.
- Upload a public YouTube demo using only original or licensed media.
