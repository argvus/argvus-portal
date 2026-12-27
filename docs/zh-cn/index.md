---
title: 门户
description: 为 Hyprland 配置桌面门户选择。
---
`argvus-portal` 安装 XDG 桌面门户栈使用的环境和门户选择文件。Hyprland 门户配置安装在软件包源中的 `/usr/share/argvus/portal/config/xdg-desktop-portal/` 下，并在打包过程中投射到系统配置中。

门户行为还取决于已安装的 `xdg-desktop-portal` 后端和活动会话环境。

## 文件选择器

`argvus-portal` 优先使用 `argvus-files` 软件包中的 ARGVUS 文件选择器，它提供 `org.freedesktop.impl.portal.FileChooser`。GTK 文件选择器作为后备保留，仅在未安装 `argvus-files` 时响应：

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

不使用门户的应用程序保留各自的文件对话框。

要改用 GTK 文件选择器，请创建 `~/.config/xdg-desktop-portal/hyprland-portals.conf`，内容为下面的完整内容。该文件会替换系统配置，因此必须包含全部三行：

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

然后重启门户：

```sh
systemctl --user restart xdg-desktop-portal
```
