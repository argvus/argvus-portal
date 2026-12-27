---
title: Portais
description: Configure portais para Hyprland.
---

`argvus-portal` instala arquivos de ambiente e seleção de portais para o stack XDG. A configuração Hyprland fica em `/usr/share/argvus/portal/config/xdg-desktop-portal/` na origem do pacote e é projetada para a configuração do sistema durante o empacotamento.

## Seletor de arquivos

`argvus-portal` prefere o seletor de arquivos ARGVUS do pacote `argvus-files`, que atende `org.freedesktop.impl.portal.FileChooser`. O seletor GTK continua como alternativa e só responde quando o `argvus-files` não está instalado:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Aplicativos que não usam o portal mantêm o próprio diálogo de arquivos.

Para voltar ao seletor GTK, crie `~/.config/xdg-desktop-portal/hyprland-portals.conf` com todo o conteúdo abaixo. Esse arquivo substitui a configuração do sistema, então deve conter as três linhas:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Depois, reinicie o portal:

```sh
systemctl --user restart xdg-desktop-portal
```
