---
title: Portais
description: Configure portais para Hyprland.
---

`argvus-portal` instala ficheiros de ambiente e seleção de portais para o stack XDG. A configuração Hyprland fica em `/usr/share/argvus/portal/config/xdg-desktop-portal/` na origem do pacote e é projetada para a configuração do sistema durante o empacotamento.

## Seletor de ficheiros

`argvus-portal` dá preferência ao seletor de ficheiros ARGVUS do pacote `argvus-files`, que serve `org.freedesktop.impl.portal.FileChooser`. O seletor GTK mantém-se como alternativa e só responde quando o `argvus-files` não está instalado:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

As aplicações que não usam o portal mantêm o seu próprio diálogo de ficheiros.

Para voltar ao seletor GTK, crie `~/.config/xdg-desktop-portal/hyprland-portals.conf` com todo o conteúdo abaixo. Este ficheiro substitui a configuração do sistema, por isso deve conter as três linhas:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Depois, reinicie o portal:

```sh
systemctl --user restart xdg-desktop-portal
```
