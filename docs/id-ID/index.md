---
title: Portal
description: Konfigurasikan pemilihan portal desktop untuk Hyprland.
---

`argvus-portal` menginstal lingkungan dan berkas pemilihan portal yang digunakan oleh tumpukan portal desktop XDG. Konfigurasi portal Hyprland diinstal di bawah `/usr/share/argvus/portal/config/xdg-desktop-portal/` dalam sumber paket dan diproyeksikan ke konfigurasi sistem selama pengemasan.

Perilaku portal juga tergantung pada backend `xdg-desktop-portal` yang terpasang dan lingkungan sesi yang aktif.

## Pemilih berkas

`argvus-portal` mengutamakan pemilih berkas ARGVUS dari paket `argvus-files`, yang melayani `org.freedesktop.impl.portal.FileChooser`. Pemilih berkas GTK tetap sebagai cadangan dan hanya merespons jika `argvus-files` tidak terpasang:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Aplikasi yang tidak memakai portal tetap menggunakan dialog berkasnya sendiri.

Untuk memakai pemilih berkas GTK, buat `~/.config/xdg-desktop-portal/hyprland-portals.conf` dengan seluruh isi di bawah. Berkas ini menggantikan konfigurasi sistem, jadi harus berisi ketiga baris:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Kemudian mulai ulang portal:

```sh
systemctl --user restart xdg-desktop-portal
```
