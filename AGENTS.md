# Agent Instructions


- when making non color theme changes, apply to all branches
- always check non theme changes are in sync across all branches
- always check all programs themes are in sync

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

---
name: ask
description: Routes every user-facing option, choice, or clarification through the ask feature instead of plain text lists or chat output. Use whenever a decision needs input from the user.
---

# Ask Skill

## Instructions

- Always use the ask feature when presenting options, choices, or decisions to the user.
- Never present options as plain text, markdown lists, or chat output when the ask tool is
  available.

---
name: commits
description: "Enforces tag-prefixed commit messages in the form `tag: statement of change` with no description, using add/update/remove/move/feature/fix/style/version and proposing a new tag when none fit. Use whenever writing a git commit message."
---

# Commits Skill

## Instructions

- Do not co author.
- Never write descriptions.
- Use the user defined commit message format: `tag: statement of change`
- Use one of the default tags:

```sh
add:
update:
remove:
move:
feature:
fix:
style:
version:
```

- If a tag does not exist in the list above, suggest one and wait for approval before
  using it.
- The message is the tag, a colon, and the statement of change — nothing else.
- Always commit to the current branch.
- Never create a new branch unless asked.
- Do not push.

## Examples

```sh
add: skills catalog
update: branch cleanup notes
remove: unused themes
move: scripts into taskfile
feature: skill discovery cache
fix: branch detection in post-checkout
```

