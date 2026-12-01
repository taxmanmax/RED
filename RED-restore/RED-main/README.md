# R.E.D. — Realm of Eternal Dragons

Play the live game: <https://emerald-ops.github.io/RED/>

The Vite application is in [`RED/`](./RED/). Run it locally with:

```sh
cd RED
npm ci
npm run dev
```

The [Knight comparison preview](https://emerald-ops.github.io/RED/knight-preview.html)
loads the supplied Patch Knight alongside the original and V2 models. Build and
type-check the app with `npm run build`. Changes pushed to `main` are published
to GitHub Pages by the workflow in [`.github/workflows/deploy-pages.yml`](./.github/workflows/deploy-pages.yml).

The [character and creature asset gallery](https://emerald-ops.github.io/RED/asset-preview.html)
inspects the current Knight and Elf foundations, Direwolf assets, and dragon GLBs
without changing playable models. It reports embedded clips separately from
code-driven poses. It can also preview an extracted GLB selected from your device;
that file stays in the browser and is not uploaded or included in the public app.

The [Knight animation preview](https://emerald-ops.github.io/RED/animation-preview.html)
retargets a locally selected GLB or FBX onto the existing Knight and mounts the
gameplay Broadsword to `hand_R`. Candidate files remain in the browser and are
not uploaded or bundled with the game; see the asset manifest for compatibility
and license findings.
