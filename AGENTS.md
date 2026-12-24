# Agent Instructions

## Project Model
- `$HOME` itself is the git repo; each theme branch is a complete desktop configuration. Theme branches are listed in `themes` (`base`, `nord`, `gruvbox`, `everforest`, `tokoyo`, `github`, `dracula`, `catppucino`, `hackerman`, `jade`, `matteblack`, `white`, `rosepine`). `main` and `master` are initial user-settings branches used by the installer, not theme configurations.
- `themes` is the plain list of theme branches, not an executable script.
- Config files are tracked in place, not symlinked. `.gitignore` starts with `*` and whitelists exact paths; the whitelist defines what git tracks.
- `.config/` holds app configs (tmux, eza, micro, nano, neovim, kitty, alacritty, rofi, walker, ghostty, btop, VS Code, GTK, KDE, XFCE, Hyprland, Niri, Waybar, OpenCode); `.themes/`, `.icons/`, and `.local/share/icons/` hold theme assets. `Pictures/<theme>/` holds the background set for each theme, and `.config/theme/palette.json` is the canonical palette for the current branch.
- `post-checkout` reloads the running desktop (`XDG_CURRENT_DESKTOP`); it exits when no `DISPLAY`/`WAYLAND_DISPLAY` is set.

## Commands
| Task | Command |
|------|---------|
| Install into `$HOME` | `curl -fsSL https://linuxthemes.org/install \| sh` |
| Syntax-check scripts | `sh -n install post-checkout && bash -n .bashrc` |
| Check why a path is tracked/ignored | `git check-ignore -v <path>` |

## Themes Aliases
Defined in `.bashrc` (`# --- Themes ---`).

| Alias | Runs |
|---|---|
| `themes-install` | `sh $HOME/install` |
| `themes-update` | `git pull` |
| `themes-switch` | `git checkout` |
| `themes-create` | `git checkout -b` |
| `themes-push` | `git push` |
| `themes-list` | `git branch -r` |

## Key Conventions
- To version a new path, add a whitelist rule to `.gitignore`; do not use `git add -f`.
- Branches are live configurations: switching branches replaces tracked files and triggers `post-checkout`. Commit or stash unrelated changes first.
- `install` rewrites `$HOME/.gitignore` from `origin/base`, commits existing user files as `Themes: Save user settings.`, switches to `base`, and copies `post-checkout` to `.git/hooks/`.
- After editing `post-checkout`, copy it to `.git/hooks/post-checkout` (or rerun `sh install`) so checkouts use the new hook.
- `themes` is a plain list file, not an executable script. Do not execute package managers on its behalf unless explicitly asked.
- Scripts are POSIX `sh` for `install` and `post-checkout`, and Bash for `.bashrc`; preserve compatibility.
- Every theme branch keeps every listed program on the palette in `.config/theme/palette.json`. Theme-specific app configs must reference that palette; shared config files stay identical across branches.
- `base` keeps its branch name while using the Night Lion V2 palette. Theme backgrounds are stored under `Pictures/<theme>/`.

## External References
| Need | File |
|------|------|
| Overview and install | `README.md` |
| Tracked-path whitelist | `.gitignore` |
| Shell aliases | `.bashrc` |
| Bootstrap behavior | `install` |
| Desktop reload hook | `post-checkout` |
| Theme list | `themes` |
| Palette source of truth | `.config/theme/palette.json` |
| Background sets | `Pictures/<theme>/` |
| Consistency checker | `check-consistency` (on `testing`) |

## Commit Attribution
AI commits MUST include:
```
Co-Authored-By: (the agent's name and attribution byline)
```
