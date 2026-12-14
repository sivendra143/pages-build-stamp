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

## Publishing from a build-output branch (the `ref` input)

Some repos publish a build output branch rather than the default branch: `nakshatra-siddhashram` builds on `main` (Vite) and serves `gh-pages`. Pass `ref` to build the content that is actually live:

```yaml
name: pages
on:
  push:
    branches: [main]
  schedule:
    - cron: '23 * * * *'
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  pages:
    uses: sivendra143/pages-build-stamp/.github/workflows/stamp-pages.yml@main
    with:
      publish_dir: "."
      mode: "static"
      ref: "gh-pages"
```

`ref` defaults to empty, which means the commit that triggered the run; on a push to the default branch that is the default branch, so callers that do not pass `ref` are unaffected.

Three things this costs and why they are accepted:

- **The schedule is not optional for a build-output branch.** A `push` event only runs the workflow files present in the pushed commit, so a workflow that lives on `main` never runs for a push to `gh-pages`. Putting a copy on `gh-pages` would work until the next build overwrites that branch, which is the failure mode we are avoiding. The hourly schedule on the default branch is the durable way to pick up a new `gh-pages` build. Pushes to the default branch and manual dispatch also deploy.
- **The stamp is the commit whose content is served, not the workflow run's commit.** The stamp reads the short sha of the checked-out ref (`git rev-parse HEAD`). For a ref-pinned deploy the deployments API reports the run's commit on the default branch, so stamp and deployments API differ on purpose. Stamping the run commit would change the stamp on every scheduled redeploy of identical content, which is exactly the false "the build changed" signal the stamp exists to remove. Verify a ref-pinned site by comparing the served bytes, minus the stamp line, with the ref's file at the stamp commit.
- **`publish_dir` is relative to the checked-out ref**, so `.` means the root of `gh-pages`, not of the default branch.

## How to verify a stamped site

Two cases, and mixing them up makes a correct site look broken:

- **Default-branch sites** (no `ref` passed, the 21 in the itprior-innovations account and the 11 under sivendra143): the stamp equals the short sha of the deployments API's newest `github-pages` deployment, and the served page minus the stamp line is byte-identical to the branch file at that commit. Both checks apply.
- **Ref-pinned sites** (`ref` passed, currently only `nakshatra-siddhashram` with `ref: gh-pages`): verify against the ref, not the deployments API. The stamp must equal the head of that ref, and the served page minus the stamp line must be byte-identical to the ref's file at that commit. The deployments API will report the workflow run's commit on the default branch instead, so it will disagree every time. That is expected: on a ref-pinned site the API names a commit whose content was never served.

`nakshatra-siddhashram` is a public repository, so Actions minutes are free and its hourly schedule costs nothing. If a ref-pinned site is ever private, drop its schedule to daily rather than spending a shared free allowance on 720 runs a month.

## Reading a stamp: two accepted shapes

A sweep must accept both, because one site writes its own stamp at build time:

- **Shared workflow shape:** `<meta name="build" content="<short sha> mode: <mode>">`, for example `7fa5f45 mode: static`. The sha is the commit whose content is served.
- **Build-written shape:** `<meta name="build" content="<short sha>">`, a bare sha with no mode, for example `dda0e272` on `people-of-vizag`. That site is a Next static export whose own build writes the tag; its `build-id.txt` carries the same sha and `build-time.txt` the build time. The sha is the source commit the published build came from, not the `gh-pages` commit that holds the output.

Rule to apply:

1. Fetch the page as served, cache-busted, with no JavaScript: `GET <page>?cb=<random>`.
2. Extract the first tag matching `<meta name="build" content="...">` (name and content either quote style, any case).
3. Accept the content as a stamp if it is `^[0-9a-f]{7,40}$` (bare sha) or `^[0-9a-f]{7,40} mode: [A-Za-z0-9._-]+$` (sha plus mode). A bare sha counts: mode is optional metadata, the sha is the stamp.
4. Anything else, including a missing tag, an empty value or a non-hex value, is unstamped.

Two consequences worth knowing:

- Two shapes means a sweep comparing stamps across sites must compare the sha field only, not the whole content string, or `people-of-vizag` will look different from everything else forever.
- On a build-written site the sha names the source commit, so it changes when the source changes, not when `gh-pages` is rewritten. That is still the signal that matters: a new source commit means a new build.
