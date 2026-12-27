---
title: Порталы
description: Настройте выбор портала рабочего стола для Hyprland.
---
`argvus-portal` устанавливает файлы окружения и выбора портала, используемые стеком порталов рабочего стола XDG. Конфигурация портала Hyprland устанавливается в `/usr/share/argvus/portal/config/xdg-desktop-portal/` в исходниках пакета и проецируется на системную конфигурацию во время упаковки.

Поведение портала также зависит от установленных `xdg-desktop-portal` бэкендов и активного окружения сессии.

## Выбор файлов

`argvus-portal` отдаёт предпочтение средству выбора файлов ARGVUS из пакета `argvus-files`, которое обслуживает `org.freedesktop.impl.portal.FileChooser`. Средство выбора файлов GTK остаётся запасным и отвечает только тогда, когда `argvus-files` не установлен:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Приложения, которые не используют портал, сохраняют собственный диалог выбора файлов.

Чтобы вместо него использовать средство выбора GTK, создайте `~/.config/xdg-desktop-portal/hyprland-portals.conf` со всем содержимым ниже. Этот файл заменяет системную конфигурацию, поэтому в нём должны быть все три строки:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Затем перезапустите портал:

```sh
systemctl --user restart xdg-desktop-portal
```
