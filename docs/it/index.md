---
title: Portali
description: Configura la selezione del portale desktop per Hyprland.
---
`argvus-portal` installa l'ambiente e i file di selezione del portale utilizzati dallo stack del portale desktop XDG. La configurazione del portale Hyprland viene installata sotto `/usr/share/argvus/portal/config/xdg-desktop-portal/` nella sorgente del pacchetto e proiettata nella configurazione del sistema durante il packaging.

Il comportamento del portale dipende anche dai backend `xdg-desktop-portal` installati e dall'ambiente della sessione attiva.

## Selettore dei file

`argvus-portal` preferisce il selettore dei file ARGVUS del pacchetto `argvus-files`, che fornisce `org.freedesktop.impl.portal.FileChooser`. Il selettore GTK resta come alternativa e risponde solo se `argvus-files` non è installato:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Le applicazioni che non usano il portale mantengono la propria finestra di dialogo per i file.

Per usare invece il selettore GTK, crea `~/.config/xdg-desktop-portal/hyprland-portals.conf` con tutto il contenuto seguente. Questo file sostituisce la configurazione di sistema, quindi deve contenere tutte e tre le righe:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Poi riavvia il portale:

```sh
systemctl --user restart xdg-desktop-portal
```
