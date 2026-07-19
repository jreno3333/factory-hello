# factory-hello

A throwaway app to demonstrate the app-factory end-to-end loop: **build → PR → CI → merge → deploy → live URL**, on the free tier (GitHub Pages, no paid accounts).

- `index.html` — the whole app (self-contained).
- `.github/workflows/ci.yml` — runs on every PR.
- `.github/workflows/deploy-pages.yml` — deploys to GitHub Pages on merge to `main`.

Drive changes to it from the Claude app on your phone (agent opens a PR); watch CI, merge, and see the live URL update.
