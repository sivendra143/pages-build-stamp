# pages-build-stamp

Shared GitHub Actions workflow for the sivendra143 Pages sites.

It stamps every `.html` file in the publish folder with a build meta tag before the site is uploaded and deployed, so a reader (or the regression sweep) can tell which commit a live page came from:

```html
<meta name="build" content="<short sha> mode: <mode>">
```

The tag is part of the served HTML, so it reads with JavaScript off and through a plain cache-busted GET (`?cb=...`).

## Use it in a site repo

`.github/workflows/pages.yml`:

```yaml
name: pages
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  pages:
    uses: sivendra143/pages-build-stamp/.github/workflows/stamp-pages.yml@main
    with:
      publish_dir: .
      mode: static
```

Then set the repo Pages source to GitHub Actions (Settings -> Pages -> Build and deployment -> Source: GitHub Actions). `mode` is a short label (letters, digits, dot, underscore, hyphen); `publish_dir` is repo-relative.

## Safety

- The build fails if the publish folder has no `.html` files.
- The build fails if any `.html` file is missing the stamp after the write.
- The deploy job runs only after the build job succeeds (`needs: build`), so a failed build leaves the previously deployed site serving.
- The stamp carries only the short commit sha and the mode label.

## Rolling back to branch publishing

Switch the Pages source back to "Deploy from a branch" with the same branch and folder. Nothing in the repo has to change. Two things to know:

- The switch on its own does not rebuild: the site keeps serving the last Actions deployment until the next push (or until a legacy build is started). Push any commit to rebuild from the branch.
- While the caller workflow is still in the repo, a push in branch mode also runs it; its deploy step can race the legacy build. If a repo stays on branch publishing, remove or disable `.github/workflows/pages.yml` there.

## Editing these workflow files: the saved token cannot do it

The saved GitHub token for `sivendra143` carries only the `repo` scope. GitHub refuses any create or update under `.github/workflows/` from a token without the `workflow` scope, so:

- Creating or editing `.github/workflows/pages.yml` in a site repo, or this file, needs either the signed-in GitHub web UI (the new-file page accepts `?filename=<path>&value=<url-encoded content>`, then Commit changes -> Commit directly to main) or a token with the `workflow` scope.
- Everything else works with the existing token: Pages settings (`PUT /repos/{owner}/{repo}/pages`), ordinary file commits, reading runs, logs, deployments and pages builds.

No token was changed for this work. Do not mint a new one just for a workflow edit; use the web UI unless someone decides to add the scope deliberately.

## Account note

GitHub shows the two-factor authentication requirement banner on **both** `sivendra143` and `itprior-innovations`: 2FA has to be enabled on each before 24 January 2027 or account actions get restricted. That is the account owner's to do, not an agent's.

## Test history (deliberate, harmless)

`cnox-scroll-showcase` was the proving ground for this workflow before it went on any other site, so its history carries commits that look odd and are intentional:

- `probe` / `remove probe` — a one-line file added and deleted while checking what the saved token could write.
- `test: remove every html file to prove the build guard refuses to deploy` — the deliberately broken commit; its run failed at the no-html guard and the live site kept serving the previous deployment.
- `test: restore index.html` — restored the file byte-for-byte.
- `test: empty commit after switching Pages back to branch publishing` and `test: empty commit to redeploy under GitHub Actions source` — empty commits used to trigger the legacy rebuild and the redeploy during the rollback proof.

The site's content is back to the original, and its current stamp matches its current commit.
