---
title: پورٹلز
description: Hyprland ۔ﮟﯾﺩ ﺐﯿﺗﺮﺗ ﻮﮐ ﯼﺭﺎﮐ ﺐﺨﺘﻨﻣ ﯽﮐ ﻞﭨﺭﻮﭘ ﭖﺎﭨ ﮏﺴﯾﮈ ﮯﯿﻟ ﮯﮐ
---

`argvus-portal`XDG ۔ﮯﮨ ﺎﺗﺮﮐ ﻝﺎﭩﺴﻧﺍ ﮟﯿﻠﺋﺎﻓ ﻦﺸﮑﯿﻠﺳ ﻞﭨﺭﻮﭘ ﺭﻭﺍ ﻝﻮﺣﺎﻣ ﮯﻟﺍﻭ ﮯﻧﻮﮨ ﻝﺎﻤﻌﺘﺳﺍ ﮯﮐ ﮏﯿﭩﺳﺍ ﻞ`/usr/share/argvus/portal/config/xdg-desktop-portal/` in the package source and projected to the system configuration during packaging.

۔ﮯﮨ ﺎﺗﻮﮨ ﺮﺼﺤﻨﻣ ﺮﭘ ﻝﻮﺣﺎﻣ ﻦﺸﯿﺳ ﻝﺎﻌﻓ ﺭﻭﺍ ﺯﮉﻨﯾﺍ ﮏﯿﺑ `xdg-desktop-portal` ﮦﺪﺷ ﺐﺼﻧ ﯽﮭﺑ

## فائل منتخب کنندہ

`argvus-portal`، `argvus-files` پیکج کا ARGVUS فائل منتخب کنندہ ترجیح دیتا ہے، جو `org.freedesktop.impl.portal.FileChooser` فراہم کرتا ہے۔ GTK فائل منتخب کنندہ بیک اپ کے طور پر رہتا ہے اور صرف اس وقت جواب دیتا ہے جب `argvus-files` انسٹال نہ ہو:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

پورٹل استعمال نہ کرنے والی ایپلی کیشنز اپنا فائل ڈائیلاگ استعمال کرتی رہتی ہیں۔

GTK فائل منتخب کنندہ پر واپس جانے کے لیے، نیچے دیے گئے پورے مواد کے ساتھ `~/.config/xdg-desktop-portal/hyprland-portals.conf` بنائیں۔ یہ فائل سسٹم کنفیگریشن کی جگہ لیتی ہے، اس لیے اس میں تینوں لائنیں ہونی چاہئیں:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

پھر پورٹل کو دوبارہ شروع کریں:

```sh
systemctl --user restart xdg-desktop-portal
```
