# My Sensume docs

This repository holds the docs of your [Sensume](https://app.sensume.com) account. You own it; Sensume keeps nothing.

- Each doc is a **GitHub issue**. Its title is the title of the doc and its body is the markdown.
- Tags are **labels**; subpages are sub-issues.
- The workflow `.github/workflows/build-index.yml` builds `index.json` from the issues, so readers who are not signed in
  can list docs without using up GitHub's API limit. It runs by itself when an issue changes and once a night.

It is safe to edit docs on github.com by hand. Do not delete `index.json`; the workflow writes it.
