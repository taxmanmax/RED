# R.E.D.

R.E.D. is a Three.js fantasy RPG. The application source remains in
[`RED-restore/RED-main/RED`](./RED-restore/RED-main/RED).

The GitHub Pages deployment workflow is ready. Before the first deployment,
enable Pages for this repository and select **GitHub Actions** as the build
source in [Settings → Pages](https://github.com/taxmanmax/RED/settings/pages).
Then run the `Deploy R.E.D. to GitHub Pages` workflow once (or push to `main`).
The site URL will be:

https://taxmanmax.github.io/RED/

After Pages is enabled, every push to `main` builds the application and deploys
the `dist/` output.