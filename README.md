# Rust project template

An opinionated [Copier](https://copier.readthedocs.io/en/stable/) template for Rust projects.

## Features

* CLI and autocompletion with [clap](https://github.com/clap-rs/clap).
* Logs with [tracing](https://github.com/tokio-rs/tracing).
* Pre-configured tools for code formatting, quality analysis, documentation and testing:
  * [rustfmt](https://rust-lang.github.io/rustfmt/)
  * [clippy](https://doc.rust-lang.org/nightly/clippy/)
  * [rustdoc](https://doc.rust-lang.org/rustdoc/)
  * [typos](https://github.com/crate-ci/typos)
  * [cargo-audit](https://github.com/RustSec/rustsec/tree/main/cargo-audit)
* Task automation with [just](https://github.com/casey/just).
* [Nix](https://nixos.org/) flake.
* Support for [GitHub actions](https://github.com/features/actions) and [GitHub pages](https://pages.github.com/).

## Quickstart

First, [install Copier 9.19.1 or later](https://copier.readthedocs.io/en/stable/#installation).

Then, to create a new project based on this template, run the following command and fill in the form:

```bash
copier copy 'https://github.com/vivienm/copier-rust' path/to/your/project
```

Go to the project directory and initialize a Git repository:

```bash
cd path/to/your/project
git init -b main
```

If you enabled `nix_flake`, use [Nix with flakes enabled](https://wiki.nixos.org/wiki/Flakes). Track the generated files and enter the development shell, which provides Rust and all required development tools:

```bash
git add .
nix develop
```

Otherwise, install Rust using rustup, then install the required components and development tools:

```bash
rustup component add rustfmt clippy
cargo +stable install --locked just cargo-audit typos-cli
```

If you chose GitHub and work outside the Nix development shell, add `zizmor` to the `cargo +stable install` command. [zizmor installation](https://docs.zizmor.sh/installation/)

Resolve the dependencies allowed by `Cargo.toml`, format the code, and run the checks:

```bash
cargo generate-lockfile
cargo fmt
just ci
```

For GitHub projects, `just ci` also audits GitHub Actions with zizmor. Run `just zizmor` to run the audit on its own.

If you enabled `nix_flake`, validate the flake after adding the lockfiles to Git. For applications, Nix builds the project and runs its tests. For GitHub projects, Nix runs zizmor offline.

```bash
git add flake.lock Cargo.lock
nix flake check
```

`nix run` uses `default-run` from `[package]` in `Cargo.toml` when set and otherwise uses the package name. Set `default-run` if you rename the main executable.

If you chose GitHub, you can update and pin the workflow actions before the first commit. The Nix development shell includes pinact. For other setups, follow the [pinact installation guide](https://github.com/suzuki-shunsuke/pinact/blob/main/INSTALL.md).

```bash
pinact run --update
```

Review the workflow changes before committing. Updates can include new major versions.

If you enabled `github_pages`, set **Source** to **GitHub Actions** under **Settings → Pages → Build and deployment** in your GitHub repository before the first push to its default branch. The generated workflow publishes the library documentation. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow)

You are now ready to start coding!

Run `git add .` after the setup steps, then commit the project files, including `Cargo.lock` and `.copier-answers.yml`, as well as `flake.lock` if you enabled Nix. Copier uses `.copier-answers.yml` to update the project.

Before updating, enter the generated project's directory and make sure its working tree is clean.

Later, to update your project as this template evolves, run:

```bash
copier update --skip-answered
```

After resolving any conflicts, run `cargo update --workspace` and commit `Cargo.lock` with the other changes.
