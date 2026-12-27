---
title: 포털
description: Hyprland용 데스크톱 포털 선택을 구성하십시오.
---
`argvus-portal`는 XDG 데스크탑 포탈 스택에서 사용되는 환경 및 포탈 선택 파일을 설치합니다. Hyprland 포탈 구성은 패키지 소스의 `/usr/share/argvus/portal/config/xdg-desktop-portal/` 아래에 설치되며 패키징 과정에서 시스템 구성으로 투영됩니다.

포탈 동작은 설치된 `xdg-desktop-portal` 백엔드와 활성 세션 환경에도 의존합니다.

## 파일 선택기

`argvus-portal`은 `argvus-files` 패키지의 ARGVUS 파일 선택기를 우선 사용하며, 이 선택기가 `org.freedesktop.impl.portal.FileChooser`를 제공합니다. GTK 파일 선택기는 대체 수단으로 남아 있으며 `argvus-files`가 설치되지 않은 경우에만 응답합니다:

```text
org.freedesktop.impl.portal.FileChooser=argvus;gtk
```

포털을 사용하지 않는 애플리케이션은 자체 파일 대화 상자를 계속 사용합니다.

GTK 파일 선택기를 사용하려면 아래의 전체 내용으로 `~/.config/xdg-desktop-portal/hyprland-portals.conf` 파일을 만드십시오. 이 파일은 시스템 구성을 대체하므로 세 줄을 모두 포함해야 합니다:

```ini
[preferred]
default=hyprland;gtk
org.freedesktop.impl.portal.FileChooser=gtk
```

그런 다음 포털을 다시 시작하십시오:

```sh
systemctl --user restart xdg-desktop-portal
```
