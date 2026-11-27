# biokoans

Static website built with [mdbook](https://rust-lang.github.io/mdbook/) from the
markdown files in `src/`. The generated site lands in `book/` and can be hosted
as-is (e.g. on GitHub Pages).

## Layout

- `src/` — markdown content; `SUMMARY.md` defines the table of contents
- `book.toml` — mdbook configuration
- `theme/` — custom mdbook theme (picked up automatically)
- `book/` — generated static site (output of `mdbook build`)
- `mdbook` — local mdbook binary (git-ignored)

## Install the mdbook binary

The repo expects the `mdbook` binary at its root (already in `.gitignore`).
To install it:

```sh
curl -sL https://github.com/rust-lang/mdbook/releases/download/v0.5.4/mdbook-v0.5.4-x86_64-unknown-linux-gnu.tar.gz | tar -xz mdbook
chmod +x mdbook
```

Any recent mdbook release works; the command above fetches v0.5.4 for Linux x86_64.

## Build the static site

```sh
./mdbook build
```

Output is written to `book/` — open `book/index.html` in a browser, or serve the
folder with any static file server.

## Deploy to GitHub Pages

Every push to `main` that touches `src/`, `theme/`, `book.toml` or the workflow
itself runs `.github/workflows/deploy.yml`: it downloads mdbook v0.5.4, runs
`mdbook build`, and publishes `book/` to GitHub Pages with the official
`actions/upload-pages-artifact` + `actions/deploy-pages` actions. Only the
markdown and theme are in git; the HTML is rendered in CI.

One-time setup: in the repo settings under **Pages → Build and deployment →
Source**, select **GitHub Actions**. No secrets are needed.

## Develop locally

```sh
./mdbook serve
```

Then open http://localhost:3000 — the page reloads automatically whenever a
file in `src/` changes.
