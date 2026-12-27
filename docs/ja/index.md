---
title: ポータル
description: Hyprlandのデスクトップポータル選択を設定する。
---
`argvus-portal` は、XDG デスクトップポータルスタックで使用される環境およびポータル選択ファイルをインストールします。Hyprland ポータル設定は、パッケージソース内の `/usr/share/argvus/portal/config/xdg-desktop-portal/` にインストールされ、パッケージング時にシステム設定として反映されます。

ポータルの動作は、インストールされている `xdg-desktop-portal` バックエンドおよびアクティブなセッション環境にも依存します。

## ファイル選択

`argvus-portal` は、`argvus-files` パッケージの ARGVUS ファイル選択を優先します。このファイル選択は `org.freedesktop.impl.portal.FileChooser` を提供します。GTK のファイル選択はフォールバックとして残り、`argvus-files` がインストールされていない場合にのみ応答します:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

ポータルを使わないアプリケーションは、独自のファイルダイアログを使い続けます。

GTK のファイル選択に戻すには、以下の内容をすべて含む `~/.config/xdg-desktop-portal/hyprland-portals.conf` を作成します。このファイルはシステム設定を置き換えるため、3 行すべてが必要です:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

その後、ポータルを再起動します:

```sh
systemctl --user restart xdg-desktop-portal
```
