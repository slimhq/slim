<p align="center">
  <img align="center" width="96" height="96" src="./.github/brand.svg">
  <h2 align="center">Slim</h2>

  <p align="center">Local HTTPS domains, share links and a network debugger for your Mac.</p>

  <p align="center">
    <a href="https://slim.sh"><img src="https://img.shields.io/badge/Visit-slim.sh-black.svg"/></a>
    <a href="https://github.com/slimhq/slim/releases/latest"><img src="https://img.shields.io/github/v/release/slimhq/slim?label=macOS%20app&color=black"/></a>
  </p>
</p>

### What is it?

- Local domains like `myapp.test` with trusted HTTPS, instead of `localhost:3000`
- Share links: put localhost on a public `slim.show` URL or your own domain
- Publish a folder as a site, with passwords, comments and custom domains
- Network debugger: see, filter and rewrite every request your apps make
- A `slim` command line tool for all of it, and for sharing and publishing on Linux
- A native macOS app that updates itself

### Download

Get the macOS app from the [latest release](https://github.com/slimhq/slim/releases/latest) (one universal `.dmg` for Apple Silicon and Intel). Just the command line tool, on macOS or Linux:

```sh
curl -fsSL https://github.com/slimhq/slim/releases/latest/download/install.sh | sh
```

### Changelog

Every release and what changed is on the [releases page](https://github.com/slimhq/slim/releases). The app shows the same notes under **What's new**.

### Feedback and issues

Found a bug or have an idea? [Open an issue](https://github.com/slimhq/slim/issues/new/choose).

---

This repository holds Slim's releases and issue tracker; the source lives elsewhere. The original Go CLI is on the [`go-cli`](https://github.com/slimhq/slim/tree/go-cli) branch.
