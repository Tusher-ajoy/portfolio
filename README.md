# tusher.dev

Personal portfolio of Tusher Das. A single static page (`index.html`): no build step, no dependencies.

## Update the site

1. Edit `index.html`.
2. Open it in your browser to check the change (double-click the file, or run `python3 -m http.server` in this folder and visit http://localhost:8000).
3. Commit and push:

   ```bash
   git add -A
   git commit -m "Update portfolio"
   git push
   ```

Cloudflare Pages redeploys automatically after every push to `main`, usually within a minute. Pushing a different branch or opening a pull request gives you a private preview URL, so you can check a change before it goes live.

## How the pipeline works

- **GitHub** holds the code.
- **GitHub Actions** (`.github/workflows/validate.yml`) checks the HTML on every push and pull request. A failed check shows a red cross on the commit.
- **Cloudflare Pages** is connected to this repository. Production branch: `main`. Build command: none. Output directory: `/` (the repository root).
- **tusher.dev** is a custom domain on that Pages project. HTTPS is automatic.

## Roll back

In Cloudflare: Workers & Pages → your project → Deployments → pick an older deployment → "Rollback to this deployment". Or run `git revert HEAD && git push`.
