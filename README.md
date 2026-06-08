# Ultimate macOS Setup

An opinionated, **reproducible** developer environment for Apple Silicon Macs.
The whole point: turn a clean install from a week of archaeology into two commands.
Everything here lives in version control, so the *next* wipe is painless.

```bash
git clone <your-repo-url> ~/.dotfiles && cd ~/.dotfiles
chmod +x install.sh && ./install.sh
```

The installer is **idempotent** — run it as often as you like. Re-running updates
packages and refreshes the managed shell config without ever duplicating it.

### Customising what runs

Open `install.sh` and flip the flags at the top — every component is `"yes"`/`"no"`:

```bash
INSTALL_VSCODE_EXTENSIONS="no"   # skip the VS Code extensions
CONFIGURE_MACOS_DEFAULTS="no"    # leave system defaults alone
CONFIGURE_TOUCH_ID_SUDO="ask"    # yes · no · ask
ALIAS_CAT_TO_BAT="no"            # keep plain cat
```

Terminal, editor, window-manager and app choices live in the **Brewfile** — edit there
(e.g. swap `aerospace` for `rectangle`, or remove apps you don't want).

> **Review before you run.** This script installs Homebrew and Claude Code via their
> official `curl … | bash` installers and changes some system defaults. Read it first —
> it's short, idempotent, and backs up `~/.zshrc` before touching it.

---

## Contents

- [Assumptions](#assumptions)
- [What gets installed](#what-gets-installed)
- [Using your new tools](#using-your-new-tools)
- [Recommended practices](#recommended-practices)
- [Post-install (only you can do these)](#post-install-only-you-can-do-these)
- [Keeping it reproducible](#keeping-it-reproducible)
- [File layout](#file-layout)
- [Further tweaks](#further-tweaks)
- [License](#license)

---

## Assumptions

- Apple Silicon Mac (M-series), a fresh macOS install, signed into your Apple ID.
- You bring your own SSH-key and secrets workflow (1Password, `ssh-agent`, etc.) — the
  script deliberately doesn't touch keys or credentials.

---

## What gets installed

> The installer bootstraps from a bare machine — it ensures the **Xcode Command Line
> Tools** and **Homebrew** are installed first (both required), then everything below.

### Shell & prompt
| Tool | Why |
|------|-----|
| [oh-my-zsh](https://ohmyz.sh) | zsh framework |
| [Starship](https://starship.rs) | fast prompt, pre-configured to surface git / Python / AWS / Azure context |
| [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) | history-based inline suggestions |
| [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) | command highlighting |
| [fzf-tab](https://github.com/Aloxaf/fzf-tab) | fuzzy tab completion |

### Modern CLI core
| Tool | Replaces / does |
|------|------|
| [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) | grep |
| [fd](https://github.com/sharkdp/fd) | find |
| [bat](https://github.com/sharkdp/bat) | cat (syntax highlighting) |
| [eza](https://github.com/eza-community/eza) | ls (aliased to `ls`/`ll`/`la`/`lt`) |
| [fzf](https://github.com/junegunn/fzf) | fuzzy finder — powers `Ctrl-R` history search |
| [zoxide](https://github.com/ajeetdsouza/zoxide) (`z`) | smarter `cd` |
| [jq](https://jqlang.github.io/jq/) / [yq](https://github.com/mikefarah/yq) | JSON / YAML processing |
| [btop](https://github.com/aristocratos/btop) | system monitor |
| [dust](https://github.com/bootandy/dust) | readable `du` |
| [tealdeer](https://github.com/tealdeer-rs/tealdeer) | fast `tldr` man-page client |
| [tmux](https://github.com/tmux/tmux/wiki) | terminal multiplexer |
| [direnv](https://direnv.net) | per-project environment variables |

### Git & GitHub
| Tool | Why |
|------|-----|
| [git](https://git-scm.com) | newer than the macOS system git |
| [gh](https://cli.github.com) | GitHub CLI — auth, PRs, releases from the terminal |
| [git-delta](https://github.com/dandavison/delta) | beautiful git diffs (wired into your git config) |
| [lazygit](https://github.com/jesseduffield/lazygit) | terminal git UI |

### Python toolchain
| Tool | Why |
|------|-----|
| [uv](https://docs.astral.sh/uv/) | fast package / project / Python-version manager (replaces pip, pipx, pyenv, poetry for most workflows) |
| [ruff](https://docs.astral.sh/ruff/) | linter + formatter |
| [mise](https://mise.jdx.dev) | polyglot runtime version manager (auto-activated in the shell) |

### Apps
- [iTerm2](https://iterm2.com), [VS Code](https://code.visualstudio.com), [Docker Desktop](https://www.docker.com/products/docker-desktop/), [Raycast](https://raycast.com), [AeroSpace](https://github.com/nikitabobko/AeroSpace) (tiling WM)
- [AWS CLI](https://docs.aws.amazon.com/cli/) + [Azure CLI](https://learn.microsoft.com/cli/azure/) — cloud CLIs
- [1Password CLI](https://developer.1password.com/docs/cli/) (`op`)
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) (native installer — no Node, auto-updates)
- [JetBrainsMono Nerd Font](https://www.nerdfonts.com) (for prompt / eza icons)

### VS Code extensions
Python + Pylance, Ruff, Docker, AWS Toolkit, Azure Resource Groups, YAML,
Even Better TOML, GitLens.

### macOS tweaks
Fast key repeat, show file extensions / hidden files / path & status bars, list view,
no `.DS_Store` on network/USB volumes, screenshots → `~/Screenshots`, and optional
**Touch ID for sudo**.

---

## Using your new tools

A quick cheat sheet for the things you don't get from `--help`. Everything below
works out of the box after `exec zsh`.

### AeroSpace — tiling window manager

AeroSpace tiles your windows automatically and is driven entirely from the keyboard.
The modifier is **`alt`** (the Option key). It works with these sensible defaults the
moment you launch it (after granting Accessibility permission) — no config file required.

| Keys | Does |
|------|------|
| `alt` + `h` / `j` / `k` / `l` | Move focus left / down / up / right |
| `alt` + `shift` + `h` / `j` / `k` / `l` | Move the focused window |
| `alt` + `1`…`9` | Jump to workspace 1–9 |
| `alt` + `shift` + `1`…`9` | Send the focused window to workspace 1–9 |
| `alt` + `tab` | Toggle between the last two workspaces |
| `alt` + `slash` (`/`) | Switch tiling: horizontal ↔ vertical |
| `alt` + `comma` (`,`) | Switch to accordion layout |
| `alt` + `-` / `alt` + `=` | Shrink / grow the focused window |
| `alt` + `shift` + `tab` | Move the current workspace to the next monitor |

**Service mode** — press `alt` + `shift` + `;` first, then:

| Key | Does |
|-----|------|
| `f` | Toggle the focused window between floating and tiled |
| `r` | Reset (flatten) the workspace layout |
| `backspace` | Close every window except the focused one |
| `esc` | Reload config and leave service mode |

The installer writes a minimal `~/.aerospace.toml` that enables **start-at-login**;
everything else uses the built-in defaults. Customise by editing that file — see the
[default config](https://nikitabobko.github.io/AeroSpace/guide#default-config-path) for
all options. Prefer simple snap-to-half over tiling? Swap `aerospace` for `rectangle` in
the `Brewfile`.

> **Shortcuts doing nothing?** AeroSpace must be **running** and have **Accessibility
> permission**. Launch it (`open -a AeroSpace`), then enable it under System Settings →
> Privacy & Security → Accessibility. The keys only work while the app is running — which
> is why start-at-login is on by default.

### Raycast — launcher & more

Open it with **`⌘ + Space`** (you'll be prompted to replace Spotlight on first launch).
Beyond launching apps it does clipboard history, window management, snippets, emoji
search, and unit/currency conversion — just start typing. Set up a global hotkey per
feature in its preferences.

### Shell & navigation

| Command | What it does |
|---------|--------------|
| `z <partial-dir>` | Jump to a frequently-used directory by name (zoxide). `z proj` → your projects dir |
| `Ctrl-R` | Fuzzy-search shell history (fzf) |
| `Ctrl-T` | Fuzzy-pick a file path into the current command (fzf) |
| `ll` / `la` / `lt` | Detailed list / all files / 2-level tree (eza) — `ls` is also eza |
| `cat <file>` | Syntax-highlighted view (bat) |
| `rg <pattern>` | Search file *contents* fast (ripgrep) |
| `fd <name>` | Find files by *name* fast (fd) |
| `dust` | Disk usage, sorted and readable |
| `btop` | Live system monitor (CPU / memory / network) |
| `tldr <cmd>` | Practical examples instead of a full man page |

> Tab-completion is fuzzy too (fzf-tab): type a partial path, hit `Tab`, and pick from a menu.

### Git

| Command | What it does |
|---------|--------------|
| `lazygit` | Full terminal UI for staging, committing, branching, rebasing |
| `git diff` / `git log -p` | Now rendered by [delta](https://github.com/dandavison/delta) — side-by-side, syntax-highlighted |
| `gh pr create` / `gh pr view --web` | Open and manage PRs without leaving the terminal |

### Python

| Command | What it does |
|---------|--------------|
| `uv init` / `uv add <pkg>` / `uv run <script>` | Create a project, add deps, run — no manual venv |
| `uv python install 3.12` | Install a Python version on demand |
| `ruff check` / `ruff format` | Lint and format |

### Per-project environments

Drop an `.envrc` in a project dir (e.g. `export AWS_PROFILE=dev`), run `direnv allow`
once, and those variables load automatically whenever you `cd` in — and unload when you leave.

---

## Recommended practices

The script doesn't force these on you, but they're the habits that make the setup
genuinely solid:

- **Use a password manager with an SSH agent.** [1Password](https://developer.1password.com/docs/ssh/)
  is an excellent choice and the one I'd recommend: its SSH agent serves keys to `git`/`ssh`
  without ever writing private keys to disk in plaintext, authorises each use with Touch ID, and
  its [`op` CLI](https://developer.1password.com/docs/cli/) can inject secrets into your shell at
  runtime instead of leaving them in dotfiles. `1password-cli` is already in the Brewfile.
- **Avoid long-lived cloud keys.** If you use the AWS CLI, prefer short-lived credentials over
  static keys in `~/.aws/credentials`: enable [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
  (its built-in directory needs no Active Directory), run `aws configure sso` once, then
  `aws sso login`. The standard credential chain picks the profile up automatically.
- **Keep this repo in version control and commit changes** — that's what makes the next
  reinstall painless (see [Keeping it reproducible](#keeping-it-reproducible)).
- **Turn on FileVault** for full-disk encryption tied to your login (System Settings → Privacy & Security).
- **Never commit secrets.** This repo stores none — keep it that way.

---

## Post-install (only you can do these)

1. Restart your shell: `exec zsh`
2. iTerm2 → Settings → Profiles → Text → set **JetBrainsMono Nerd Font**
3. VS Code → turn on **Settings Sync**, sign into GitHub
4. Launch **AeroSpace** and **Raycast** once, grant Accessibility permissions
5. Confirm **FileVault** is on (System Settings → Privacy & Security)

---

## Keeping it reproducible

This is the part that makes it "ultimate." After installing or removing anything:

```bash
brew bundle dump --force --file=Brewfile   # refresh the manifest
git add -A && git commit -m "update environment" && git push
```

Next machine: clone, run `install.sh`, done. If you later want machine-specific
variations and secret templating, graduate the dotfiles to
[chezmoi](https://chezmoi.io) — the structure here ports cleanly.

---

## File layout

```
.
├── README.md      # this file
├── LICENSE        # MIT
├── Brewfile       # declarative package manifest
└── install.sh     # idempotent installer + configurator
```

## Further tweaks

- **Prefer simple window snapping over tiling?** Swap `aerospace` for `rectangle` in the `Brewfile`.
- The `awscli` / `azure-cli` / cloud VS Code extensions are opinionated — drop them from the
  `Brewfile` and the extension list if you don't live in the cloud.
- The managed shell block is fenced between `# >>> ULTIMATE-MAC-SETUP >>>` markers;
  edit *outside* those markers — anything inside is regenerated on the next run.

---

## License

MIT — see [LICENSE](LICENSE). Fork it, strip it, make it yours.
(Remember to put your name in the `LICENSE` file.)
