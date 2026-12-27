---
title: पोर्टल
description: Hyprland के लिए डेस्कटॉप पोर्टल चयन कॉन्फ़िगर करें।
---

`argvus-portal` वातावरण और पोर्टल चयन फ़ाइलें इंस्टॉल करता है जो XDG डेस्कटॉप पोर्टल स्टैक द्वारा उपयोग की जाती हैं। Hyprland पोर्टल कॉन्फ़िगरेशन पैकेज स्रोत में `/usr/share/argvus/portal/config/xdg-desktop-portal/` के तहत इंस्टॉल किया गया है और पैकेजिंग के दौरान सिस्टम कॉन्फ़िगरेशन में प्रोजेक्ट किया जाता है।

पोर्टल का व्यवहार इंस्टॉल किए गए `xdg-desktop-portal` बैकएंड और सक्रिय सत्र वातावरण पर भी निर्भर करता है।

## फ़ाइल चयनकर्ता

`argvus-portal`, `argvus-files` पैकेज के ARGVUS फ़ाइल चयनकर्ता को प्राथमिकता देता है, जो `org.freedesktop.impl.portal.FileChooser` सेवा देता है। GTK फ़ाइल चयनकर्ता विकल्प के रूप में बना रहता है और केवल तभी उत्तर देता है जब `argvus-files` इंस्टॉल नहीं है:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

जो एप्लिकेशन पोर्टल का उपयोग नहीं करते, वे अपना फ़ाइल संवाद बॉक्स रखते हैं।

GTK फ़ाइल चयनकर्ता का उपयोग करने के लिए, नीचे दी गई पूरी सामग्री के साथ `~/.config/xdg-desktop-portal/hyprland-portals.conf` बनाएँ। यह फ़ाइल सिस्टम कॉन्फ़िगरेशन को बदल देती है, इसलिए इसमें तीनों पंक्तियाँ होनी चाहिए:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

फिर पोर्टल को पुनः आरंभ करें:

```sh
systemctl --user restart xdg-desktop-portal
```
