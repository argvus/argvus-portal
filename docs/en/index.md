---
title: Portals
description: Configure desktop portal selection for Hyprland.
---

`argvus-portal` installs the environment and portal selection files used by the XDG desktop portal stack. The Hyprland portal configuration is installed under `/usr/share/argvus/portal/config/xdg-desktop-portal/` in the package source and projected to the system configuration during packaging.

Portal behavior also depends on the installed `xdg-desktop-portal` backends and the active session environment.

## File chooser

`argvus-portal` prefers the ARGVUS file chooser from the `argvus-files` package, which serves `org.freedesktop.impl.portal.FileChooser`. The GTK file chooser stays as the fallback, and it answers only when `argvus-files` is not installed:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Applications that do not use the portal keep their own file dialog.

To use the GTK file chooser instead, create `~/.config/xdg-desktop-portal/hyprland-portals.conf` with the whole content below. This file replaces the system configuration, so it must contain all three lines:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Then restart the portal:

```sh
systemctl --user restart xdg-desktop-portal
```
