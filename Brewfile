# =============================================================================
#  Brewfile — declarative package manifest for the Ultimate macOS Setup
#  Rebuild everything with:  brew bundle install --file=Brewfile
#  Refresh this file with:   brew bundle dump --force --file=Brewfile
# =============================================================================

# --- Taps --------------------------------------------------------------------
tap "nikitabobko/tap"        # AeroSpace tiling window manager

# --- Core dev tooling --------------------------------------------------------
brew "git"                   # newer than the system git
brew "gh"                    # GitHub CLI
brew "wget"
brew "tree"

# --- Modern CLI replacements (the daily drivers) -----------------------------
brew "ripgrep"               # rg   — replaces grep
brew "fd"                    # fd   — replaces find
brew "bat"                   # bat  — replaces cat (syntax highlighting)
brew "eza"                   # eza  — replaces ls
brew "fzf"                   # fuzzy finder (Ctrl-R history, file pickers)
brew "zoxide"                # z    — smarter cd
brew "jq"                    # JSON processor
brew "yq"                    # YAML processor
brew "git-delta"             # gorgeous git diffs
brew "lazygit"               # terminal git UI
brew "btop"                  # system monitor
brew "dust"                  # du, but readable
brew "tealdeer"              # tldr — concise man pages (provides `tldr`)
brew "tmux"                  # terminal multiplexer
brew "direnv"                # per-project environment variables

# --- Shell prompt ------------------------------------------------------------
brew "starship"              # fast, context-aware prompt

# --- Python toolchain --------------------------------------------------------
brew "uv"                    # fast package/project/python-version manager
brew "ruff"                  # linter + formatter
brew "mise"                  # polyglot runtime version manager

# --- Cloud CLIs --------------------------------------------------------------
brew "awscli"                # use with IAM Identity Center (aws sso login)
brew "azure-cli"

# --- GUI apps (casks) --------------------------------------------------------
cask "iterm2"
cask "visual-studio-code"
cask "docker"                # Docker Desktop
cask "raycast"               # launcher + clipboard history + window mgmt
cask "nikitabobko/tap/aerospace"   # keyboard-driven tiling WM
# cask "rectangle"           # ← simpler alternative to AeroSpace; uncomment if preferred
cask "1password-cli"         # `op` CLI (1Password SSH agent assumed already configured)

# --- Fonts -------------------------------------------------------------------
cask "font-jetbrains-mono-nerd-font"   # icons for Starship / eza
