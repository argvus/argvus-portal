---
title: Portails
description: Configurer la sélection du portail de bureau pour Hyprland.
---
`argvus-portal` installe les fichiers d'environnement et de sélection de portail utilisés par la pile de portails de bureau XDG. La configuration du portail Hyprland est installée sous `/usr/share/argvus/portal/config/xdg-desktop-portal/` dans la source du paquet et projetée dans la configuration du système lors de l'empaquetage.

Le comportement du portail dépend également des backends `xdg-desktop-portal` installés et de l'environnement de session actif.

## Sélecteur de fichiers

`argvus-portal` privilégie le sélecteur de fichiers ARGVUS du paquet `argvus-files`, qui assure `org.freedesktop.impl.portal.FileChooser`. Le sélecteur de fichiers GTK reste en repli et ne répond que lorsque `argvus-files` n'est pas installé :

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Les applications qui n'utilisent pas le portail conservent leur propre boîte de dialogue de fichiers.

Pour utiliser à la place le sélecteur de fichiers GTK, créez `~/.config/xdg-desktop-portal/hyprland-portals.conf` avec tout le contenu ci-dessous. Ce fichier remplace la configuration du système ; il doit donc contenir les trois lignes :

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Redémarrez ensuite le portail :

```sh
systemctl --user restart xdg-desktop-portal
```
