# dotfiles

chezmoi source for the owner's personal settings (Arch Linux, KDE Plasma 6 on Wayland, fish).

- Layout follows chezmoi naming (`dot_config/` → `~/.config/`, `symlink_` …). `.chezmoiignore` keeps `README.md`, `CLAUDE.md` and `old/` out of the home folder.
- Two copies: this working copy and chezmoi's own source `~/.local/share/chezmoi`, synced through GitHub: commit + push here → `chezmoi update`. A file changed in `~` → `chezmoi re-add <file>`.
- Every setting that goes to the home folder is also added here. System-wide (`/etc`) changes are not stored in this repo.
- Commits: conventional commits, English messages. Push only when the owner says so.
- Never commit secrets (SSH keys, passwords, tokens). README stays English.
