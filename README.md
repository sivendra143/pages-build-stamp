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
