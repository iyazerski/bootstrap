# Bootstrap

Personal machine bootstrap for macOS and Ubuntu WSL.

## Usage

Run on any macOS or Ubuntu WSL machine:

```sh
curl -fsSL https://raw.githubusercontent.com/iyazerski/bootstrap/main/install.sh | sh
```

It needs only `curl`, `tar`, and `bash`. It downloads this repository's `main` branch to a temporary folder, runs `bootstrap.sh` from there, and then deletes the folder.

From a checkout of this repository, run `./bootstrap.sh` instead.

It is safe to run repeatedly. The script installs or adds what is missing and keeps existing local extras, including extra Homebrew packages. The Starship config is kept in sync with this repository's version.

The script may ask for your password when macOS or Ubuntu needs administrator access, for example to change the default shell.

## What It Does

- Installs Homebrew on macOS and Ubuntu WSL.
- Installs packages from `packages/Brewfile`.
- Installs [Kiri](https://runkiri.com) on macOS for Docker. It ships its own `docker`, Compose, and buildx, so the Brewfile installs those only on Ubuntu WSL. Open Kiri once after the first install to set up the `docker` command, the `kiri` Docker context, and the Docker socket.
- Installs Ubuntu WSL prerequisites from `packages/ubuntu-apt.txt`.
- Installs `uv` with Astral's official installer.
- Installs Python 3.14 with `uv`.
- Installs Rust with `rustup`'s official installer, before the Brewfile, so its `cargo` packages don't pull in Homebrew's `rust`.
- Installs Bun with its official installer into `~/.bun`, with zsh completions.
- Installs global Bun packages from `packages/bun-global.txt`.
- Sets up [pi](https://pi.dev):
  - Installs pi with Bun, and writes `~/.local/bin/pi`, a launcher that runs it on Bun, without Node.js.
  - Makes pi install npm packages with Bun, and keep prompt caches warm between runs.
  - Installs the pi packages listed in `lib/pi.sh`, and moves pi-web-access's tools behind codemode.
  - Caps every model's context window at 300k tokens.
  - Links `~/.agents/AGENTS.md` into pi's agent directory.
  - Adds the `lspyx` MCP server.
- Configures Git Credential Manager.
- Sets Homebrew `zsh` as the default shell.
- Adds missing lines from `config/` files into local config files:
  - `~/.zshrc`
  - `~/.gitconfig`
  - `~/.aliases`
  - `~/.config/git/ignore`
- Replaces `~/.config/starship.toml` with `config/starship.toml` when changed.
