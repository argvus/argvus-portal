---
title: পোর্টাল
description: Hyprland-এর জন্য ডেস্কটপ পোর্টাল নির্বাচন কনফিগার করুন।
---

`argvus-portal` পরিবেশ এবং পোর্টাল নির্বাচন ফাইল ইন্সটল করে যা XDG ডেস্কটপ পোর্টাল স্ট্যাক দ্বারা ব্যবহৃত হয়। Hyprland পোর্টাল কনফিগারেশন প্যাকেজ সোর্সে `/usr/share/argvus/portal/config/xdg-desktop-portal/`-এর অধীনে ইন্সটল করা হয় এবং প্যাকেজিংয়ের সময় সিস্টেম কনফিগারেশনে প্রক্ষেপিত হয়।

পোর্টালের আচরণও ইনস্টল করা `xdg-desktop-portal` ব্যাকএন্ড এবং সক্রিয় সেশন পরিবেশের উপর নির্ভর করে।

## ফাইল চয়নকারী

`argvus-portal` `argvus-files` প্যাকেজের ARGVUS ফাইল চয়নকারীকে অগ্রাধিকার দেয়, যা `org.freedesktop.impl.portal.FileChooser` পরিষেবা দেয়। GTK ফাইল চয়নকারী ফলব্যাক হিসেবে থাকে, এবং `argvus-files` ইনস্টল না থাকলেই কেবল সেটি উত্তর দেয়:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

পোর্টাল ব্যবহার করে না এমন অ্যাপ্লিকেশন নিজস্ব ফাইল ডায়ালগ রাখে।

GTK ফাইল চয়নকারী ব্যবহার করতে, নিচের সম্পূর্ণ বিষয়বস্তু সহ `~/.config/xdg-desktop-portal/hyprland-portals.conf` তৈরি করুন। এই ফাইল সিস্টেম কনফিগারেশনকে প্রতিস্থাপন করে, তাই এতে তিনটি লাইনই থাকতে হবে:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

এরপর পোর্টাল পুনরায় চালু করুন:

```sh
systemctl --user restart xdg-desktop-portal
```
