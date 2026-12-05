# AGENTS.md

`website.js` is a Cloudflare Worker that serves Mithun's Notion pages on his own domain, based on the Fruition template. The settings at the top of the file map URL slugs to Notion page IDs. This repo is **public**.

## Build and test

There is no build or test suite. Before a change is done, `node --check website.js` parses it. Deploying it to Cloudflare is Mithun's step, not an agent's.

## How changes land

- Work on a branch, open a pull request and request Mithun's review. He merges. Never push to `master` and never merge your own PR.
- Put anything Mithun has to decide in the PR description.
- No tokens, addresses or personal data in git, PRs or issues. Anything committed here is public.
