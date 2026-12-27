---
title: Portales
description: Configurar la selección del portal de escritorio para Hyprland.
---
`argvus-portal` instala el entorno y los archivos de selección de portal utilizados por la pila de portales de escritorio XDG. La configuración del portal de Hyprland se instala bajo `/usr/share/argvus/portal/config/xdg-desktop-portal/` en la fuente del paquete y se proyecta a la configuración del sistema durante el empaquetado.

El comportamiento del portal también depende de los backends `xdg-desktop-portal` instalados y del entorno de sesión activo.

## Selector de archivos

`argvus-portal` prefiere el selector de archivos de ARGVUS del paquete `argvus-files`, que atiende `org.freedesktop.impl.portal.FileChooser`. El selector de archivos GTK se mantiene como alternativa y solo responde cuando `argvus-files` no está instalado:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Las aplicaciones que no usan el portal mantienen su propio diálogo de archivos.

Para usar en su lugar el selector de archivos GTK, cree `~/.config/xdg-desktop-portal/hyprland-portals.conf` con todo el contenido siguiente. Este archivo reemplaza la configuración del sistema, por lo que debe contener las tres líneas:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Después, reinicie el portal:

```sh
systemctl --user restart xdg-desktop-portal
```
