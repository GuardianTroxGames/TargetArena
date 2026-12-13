# TargetArena

TargetArena is a self-contained 3D target-range game that runs in a modern
desktop or mobile browser. It includes multiple game modes, maps, difficulty
levels, and touch controls.

## Play

The GitHub Pages site will be available at
<https://guardiantroxgames.github.io/TargetArena/> after Pages is enabled and
the first deployment succeeds.

## Run locally

You can open `index.html` directly, or serve the repository locally:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

The workflow in `.github/workflows/pages.yml` publishes the repository root to
GitHub Pages whenever changes are pushed to `main`. You can also start a
deployment manually from the repository's **Actions** tab.

For the first deployment, set the repository's **Settings → Pages → Build and
deployment → Source** to **GitHub Actions**. The workflow does not require a
build step or external runtime dependencies. After it is enabled, new commits
to `main` deploy automatically.