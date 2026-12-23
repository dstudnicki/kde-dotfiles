# Dunst on KDE Plasma Wayland

Press **Meta+N** to browse the last 200 notifications on Plasma’s primary monitor. Scroll one card at a time or click a card to open its app. Moving the pointer off the panel for two seconds closes it. Returning before then keeps it open.

## Install

Use Dunst as the notification daemon. The panel needs Python 3, PyGObject, GTK 4 and gtk4-layer-shell with its introspection data. Monitor selection uses KScreen, jq and systemd user services.

From the repository’s `dunst/` directory, install the files for your user:

```sh
install -d ~/.config/dunst/dunstrc.d ~/.config/systemd/user
install -m644 dunstrc history.css ~/.config/dunst/
install -m755 show-history remember-source sync-plasma-monitor ~/.config/dunst/
install -m644 dunstrc.d/60-history-source.conf ~/.config/dunst/dunstrc.d/
install -m644 plasma/dunst-plasma-monitor.service plasma/dunst-plasma-monitor.path ~/.config/systemd/user/
install -Dm644 plasma/dunst-history.desktop ~/.local/share/applications/dunst-history.desktop
mkdir -p ~/.local/share/kglobalaccel
ln -sfn ../applications/dunst-history.desktop ~/.local/share/kglobalaccel/dunst-history.desktop
```

Activate the shortcut and monitor tracking from your Plasma session:

```sh
kbuildsycoca6
systemctl --user daemon-reload
systemctl --user enable --now dunst-plasma-monitor.path dunst-plasma-monitor.service
dunstctl reload
```

The service generates `~/.config/dunst/dunstrc.d/50-plasma-monitor.conf` from the active display configuration. Dunst keeps history in memory until it exits.
