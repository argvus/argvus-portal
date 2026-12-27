---
title: Portallar
description: Hyprland için masaüstü portal seçimlerini yapılandırın.
---

`argvus-portal`, XDG masaüstü portal yığını tarafından kullanılan ortam ve portal seçim dosyalarını yükler. Hyprland portal yapılandırması, paket kaynağında `/usr/share/argvus/portal/config/xdg-desktop-portal/` altında yüklenir ve paketleme sırasında sistem yapılandırmasına yansıtılır.

Portal davranışı ayrıca yüklü `xdg-desktop-portal` arka uçlarına ve aktif oturum ortamına bağlıdır.

## Dosya seçici

`argvus-portal`, `argvus-files` paketindeki ARGVUS dosya seçiciyi tercih eder; bu seçici `org.freedesktop.impl.portal.FileChooser` arayüzünü sağlar. GTK dosya seçici yedek olarak kalır ve yalnızca `argvus-files` yüklü değilse yanıt verir:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Portalı kullanmayan uygulamalar kendi dosya iletişim kutusunu kullanmaya devam eder.

GTK dosya seçiciye dönmek için, aşağıdaki tam içerikle `~/.config/xdg-desktop-portal/hyprland-portals.conf` dosyasını oluşturun. Bu dosya sistem yapılandırmasının yerine geçer, bu yüzden üç satırın tamamını içermelidir:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Ardından portalı yeniden başlatın:

```sh
systemctl --user restart xdg-desktop-portal
```
