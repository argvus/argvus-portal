---
title: Cổng thông tin
description: Cấu hình lựa chọn cổng thông tin máy tính để bàn cho Hyprland.
---

`argvus-portal` cài đặt môi trường và các tệp lựa chọn cổng thông tin được sử dụng bởi ngăn xếp cổng thông tin desktop XDG. Cấu hình cổng thông tin Hyprland được cài đặt dưới `/usr/share/argvus/portal/config/xdg-desktop-portal/` trong nguồn gói và được chiếu tới cấu hình hệ thống trong quá trình đóng gói.

Hành vi của cổng thông tin cũng phụ thuộc vào các backend `xdg-desktop-portal` đã được cài đặt và môi trường phiên hoạt động.

## Bộ chọn tệp

`argvus-portal` ưu tiên bộ chọn tệp ARGVUS của gói `argvus-files`, bộ chọn này cung cấp `org.freedesktop.impl.portal.FileChooser`. Bộ chọn tệp GTK được giữ lại làm phương án dự phòng và chỉ phản hồi khi `argvus-files` chưa được cài đặt:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

Các ứng dụng không dùng cổng thông tin vẫn giữ hộp thoại tệp riêng của chúng.

Để quay lại bộ chọn tệp GTK, hãy tạo `~/.config/xdg-desktop-portal/hyprland-portals.conf` với toàn bộ nội dung dưới đây. Tệp này thay thế cấu hình hệ thống, vì vậy phải có đủ ba dòng:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

Sau đó khởi động lại cổng thông tin:

```sh
systemctl --user restart xdg-desktop-portal
```
