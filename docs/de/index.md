---
title: Portale
description: Konfigurieren Sie die Auswahl des Desktop-Portals für Hyprland.
---
`argvus-portal` installiert die Umgebungs- und Portal-Auswahldateien, die vom XDG-Desktop-Portal-Stack verwendet werden. Die Hyprland-Portal-Konfiguration wird unter `/usr/share/argvus/portal/config/xdg-desktop-portal/` in der Paketquelle installiert und während der Paketierung auf die Systemkonfiguration projiziert.

Das Verhalten des Portals hängt auch von den installierten `xdg-desktop-portal`-Backends und der aktiven Sitzungsumgebung ab.

## Dateiauswahl

`argvus-portal` bevorzugt die ARGVUS-Dateiauswahl aus dem Paket `argvus-files`, die `org.freedesktop.impl.portal.FileChooser` bereitstellt. Die GTK-Dateiauswahl bleibt als Ausweichlösung erhalten und antwortet nur, wenn `argvus-files` nicht installiert ist:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Anwendungen, die das Portal nicht verwenden, behalten ihren eigenen Dateidialog.

Um stattdessen die GTK-Dateiauswahl zu verwenden, erstellen Sie `~/.config/xdg-desktop-portal/hyprland-portals.conf` mit dem vollständigen Inhalt unten. Diese Datei ersetzt die Systemkonfiguration und muss daher alle drei Zeilen enthalten:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Starten Sie danach das Portal neu:

```sh
systemctl --user restart xdg-desktop-portal
```
