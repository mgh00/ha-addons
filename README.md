# mgh00 Home Assistant add-ons

## Claude Terminal

The community [Advanced SSH & Web Terminal](https://github.com/hassio-addons/addon-ssh)
add-on with Chromium, Xvfb, GitHub CLI, ripgrep and tmux baked into the image,
so the add-on starts in seconds instead of reinstalling ~1.2 GB of packages
on every restart. Claude Code itself lives in `/data` and updates itself.

### How updates work

| What | How |
|---|---|
| Upstream add-on release | Dependabot opens a PR bumping `FROM` in `claude-terminal/Dockerfile`. Check upstream's `config.yaml` for permission changes, then merge. |
| Alpine / Chromium patches | CI rebuilds from scratch on the 1st of each month. |
| Build and release | `.github/workflows/build.yaml` builds, smoke-tests, pushes `ghcr.io/mgh00/amd64-claude-terminal:<version>`, then bumps `version` in `config.yaml`. |
| Install on the box | Home Assistant shows **Update**; turn on **Auto update** to install releases automatically. |

Run a build by hand from the Actions tab (**Run workflow**).

To roll back, set `version` in `config.yaml` to an earlier tag that still
exists on ghcr.io and commit.

### Install

Settings → Add-ons → Add-on Store → ⋮ → Repositories → add
`https://github.com/mgh00/ha-addons`.
