<p align="right">
  <a href="INSTALL.md"><img src="assets/flag-de.png" width="16" height="12" alt="Deutsch" title="Zur deutschen Version wechseln" /></a>  
  <a href="INSTALL.en.md"><img src="assets/flag-gb.png" width="16" height="12" alt="English" title="Switch to English" /></a>  
  <a href="INSTALL.ru.md"><img src="assets/flag-ru.png" width="16" height="12" alt="Русский" title="Переключиться на русскую версию" /></a>
</p>

# vhstack installieren

Die gesamte vhstack-Arbeitsumgebung — **Oh My Posh Prompt**
([`vhstack/termpp`](https://github.com/vhstack/termpp)), **Tmux**
([`vhstack/tmuxpp`](https://github.com/vhstack/tmuxpp)) und **Neovim**
([`vhstack/nvimpp`](https://github.com/vhstack/nvimpp)) — richtet das Skript
[`install.sh`](./install.sh) in einem Schritt ein:

```bash
curl -sL https://raw.githubusercontent.com/vhstack/vhstack/main/install.sh | bash
```

Das Skript übernimmt automatisch:

- **Sicherung** vorhandener Konfigurationen nach `~/.vhstack-backup-<Zeitstempel>`
  (`~/.tmux*`, `~/.config/nvim`, Neovim-Plugindaten, Prompt-Theme sowie eine
  Kopie der `~/.bashrc`/`~/.zshrc`)
- Installation von **Oh My Posh** samt `vhstack.omp.json`-Theme und
  Init-Zeile in `~/.bashrc` bzw. `~/.zshrc`
- **Tmux-Konfiguration**
- Nur unter WSL: **win32yank.exe** für die schnelle Zwischenablage
  ([Details in tmuxpp](https://github.com/vhstack/tmuxpp#win32yankexe-unter-wsl))
- **Neovim-Konfiguration** inklusive Plugin-Synchronisation (headless)
- **xssh-Skript** nach `~/.local/bin` (X11 über Xephyr,
  [Details in termpp](https://github.com/vhstack/termpp))
- **vhstack-update-Befehl** nach `~/.local/bin` für spätere Updates

**Später aktualisieren:** Eine bestehende Installation bringt der Befehl
`vhstack-update` (bzw. [`update.sh`](./update.sh)) auf den aktuellen Stand —
Theme, Tmux- und Neovim-Konfiguration samt Neovim-Plugins, ohne die
`~/.bashrc`/`~/.zshrc` anzufassen. Ersetzte Konfigurationen landen vorher in
`~/.vhstack-backup-update-<Zeitstempel>`:

```bash
vhstack-update   # oder:
curl -sL https://raw.githubusercontent.com/vhstack/vhstack/main/update.sh | bash
```

![vhstack update – alt→neu-Report](assets/update.gif)

Voraussetzungen: `git` und `curl`; `tmux` und `nvim` sollten installiert sein:

```bash
sudo apt update
sudo apt install tmux unzip ripgrep clangd           # Debian/Ubuntu
# Neovim >= 0.10: apt liefert oft zu alte Versionen (Ubuntu 24.04: 0.9.5)
mkdir -p ~/.local/opt ~/.local/bin
curl -L https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz | tar xz -C ~/.local/opt
ln -sf ~/.local/opt/nvim-linux-x86_64/bin/nvim ~/.local/bin/nvim
brew install tmux neovim ripgrep llvm               # macOS
```

> **Tipp:** Danach eine neue Shell starten (oder `source ~/.bashrc`) und `tmux`
> sowie `nvim` einmal öffnen. In Neovim bei Bedarf
> `:MasonInstall clangd cmake-language-server` für den C/C++-LSP ausführen.

## Installierte Pfade

| Komponente | Pfade |
| --- | --- |
| Prompt | `~/.config/ohmyposh/vhstack.omp.json`, Init-Zeilen in `~/.bashrc`/`~/.zshrc`, bei Bedarf `~/.local/bin/oh-my-posh` |
| Tmux | `~/.tmux/`, Symlink `~/.tmux.conf` |
| Zwischenablage (nur WSL) | `%LOCALAPPDATA%\win32yank`, Symlink im PATH, `~/.cache/tmuxpp/` |
| Neovim | `~/.config/nvim/`, Plugin-Daten unter `~/.local/share/nvim`, `~/.local/state/nvim`, `~/.cache/nvim` |
| Werkzeuge | `~/.local/bin/xssh`, `~/.local/bin/vhstack-update` |

`install.sh` ist idempotent: Ein erneuter Lauf aktualisiert die Installation, Bestehendes wandert vorher in ein neues Backup-Verzeichnis. Damit sich die Backups nicht endlos ansammeln, behalten `install.sh` und `vhstack-update` nur das älteste (Stand vor vhstack) und die drei neuesten; ältere werden gelöscht.

## Deinstallation

Ein Befehl entfernt alle oben genannten Komponenten wieder ([`uninstall.sh`](./uninstall.sh)):

```bash
curl -sL https://raw.githubusercontent.com/vhstack/vhstack/main/uninstall.sh | bash
```

Das Skript zeigt zuerst, was es gefunden hat, und fragt nach Bestätigung (ohne Rückfrage: `... | bash -s -- --yes`). Die Backup-Verzeichnisse `~/.vhstack-backup-*` bleiben liegen — dort liegt der Stand von vor der Installation und lässt sich bei Bedarf von Hand zurückkopieren:

```bash
cp -a ~/.vhstack-backup-<Zeitstempel>/.tmux ~/
```

Das Programm `oh-my-posh` selbst bleibt installiert (`~/.local/bin/oh-my-posh`) — bei Bedarf von Hand löschen.
