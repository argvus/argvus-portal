---
title: البوابات
description:                                     .Hyprland ـﻟ ﺐﺘﻜﻤﻟﺍ ﺢﻄﺳ ﺔﺑﺍﻮﺑ ﺭﺎﻴﺘﺧﺍ ﻦﻳﻮﻜﺗ
---

تثبّت `argvus-portal` ملفات البيئة واختيار البوابة التي يستخدمها مكدس XDG لسطح المكتب. يُثبّت تكوين بوابة Hyprland في المسار `/usr/share/argvus/portal/config/xdg-desktop-portal/` ضمن مصدر الحزمة، ثم يُسقَط إلى تكوين النظام أثناء إنشاء الحزمة.

.ﺔﻄﺸﻨﻟﺍ ﺔﺴﻠﺠﻟﺍ ﺔﺌﻴﺑﻭ ﺔﺘﺒﺜﻤﻟﺍ `xdg-desktop-portal` ﺕﺎﻬﺟﺍﻭ ﻰﻠﻋ ﺎًﻀﻳﺃ ﺔﺑﺍﻮﺒﻟﺍ ﻙﻮﻠﺳ ﺪﻤ

## منتقي الملفات

يفضّل `argvus-portal` منتقي الملفات الخاص بـ ARGVUS من حزمة `argvus-files`، وهو الذي يقدّم `org.freedesktop.impl.portal.FileChooser`. يبقى منتقي GTK احتياطياً ولا يستجيب إلا عندما لا تكون `argvus-files` مثبتة:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

التطبيقات التي لا تستخدم البوابة تحتفظ بمربع حوار الملفات الخاص بها.

للعودة إلى منتقي GTK، أنشئ `~/.config/xdg-desktop-portal/hyprland-portals.conf` بالمحتوى الكامل أدناه. هذا الملف يحل محل إعدادات النظام، لذا يجب أن يحتوي على الأسطر الثلاثة:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

ثم أعد تشغيل البوابة:

```sh
systemctl --user restart xdg-desktop-portal
```
