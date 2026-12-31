# merwrepo — Sileo / Cydia source

Общий репозиторий твиков merwleem. Работает и в Sileo, и в Cydia.

## Адрес источника

```
https://merwleem.github.io/merwrepo/
```

**Sileo:** Sources → `+` → Enter URL → вставить ссылку → Refresh.
**Cydia:** Sources → Edit → Add → вставить ссылку → Add Source → Refresh.

## Сейчас в репозитории

- **[Orbit12 3.0 Beta 3](https://merwleem.github.io/merwrepo/Orbit12_3.0.0-beta3_iphoneos-arm.deb)** — iOS 12, rootful, arm64. Иконки и док уменьшаются пропорционально. При сворачивании дуги возвращаются штатные часы на своём месте. Модуль PreferenceLoader убран. Чтобы открыть меню Orbit12, удерживайте правый край строки состояния на рабочем столе. Экспериментальная сборка для SpringBoard и приложений UIKit. На устройстве не проверена. После установки выполните Respring.
- **[Orbit12 3.0 Beta 2](https://merwleem.github.io/merwrepo/Orbit12_3.0.0-beta2_iphoneos-arm.deb)** — iOS 12, rootful, arm64, PreferenceLoader. Двойное касание по всей строке в приложениях и более плавные переходы. Для устранения сбоя при запуске «Настроек» в этом приложении отключены дуга и панель. Экспериментальная сборка для SpringBoard и приложений UIKit. На устройстве не проверена. После установки выполните Respring.
- **[Orbit12 3.0 Beta 1](https://merwleem.github.io/merwrepo/Orbit12_3.0.0-beta1_iphoneos-arm.deb)** — iOS 12, rootful, arm64, PreferenceLoader. Дуга, шесть ярлыков, отдельное место справа в совместимых приложениях и настройка штатного Пункта управления. Экспериментальная сборка для SpringBoard и приложений UIKit. На устройстве не проверена. После установки выполните Respring.
- **[Orbit12 2.0 Beta 1](https://merwleem.github.io/merwrepo/Orbit12_2.0.0-beta1_iphoneos-arm.deb)** — iOS 12, rootful, arm64, PreferenceLoader. Анимированный статус-бар, боковые ярлыки и настраиваемый Пункт управления. После установки выполните Respring. На физическом устройстве сборка пока не проверена.

- **[flowly 2.19.16 · Legacy · iOS 6–10](https://merwleem.github.io/merwrepo/ru.merwleem.flowly.legacy_2.19.16-1_iphoneos-arm.deb)** — Rootful · armv7 и arm64. Если порт 42781 занят, Legacy находит резервный порт автоматически. Для просмотра экрана Android обновите оба устройства до 2.19.16.
- **[flowly 2.19.10 · iOS 10+ · Rootful](https://merwleem.github.io/merwrepo/ru.merwleem.flowly_2.19.10-2_iphoneos-arm.deb)** — Только 64-битные устройства. Прямые касания с Android, iOS и Windows без VNC и AssistiveTouch. Управление экспериментальное, нужен совместимый джейлбрейк. Доступ разрешается на один сеанс; системные касания на физическом устройстве пока не проверены.
- **[flowly 2.19.10 · iOS 15+ · Rootless](https://merwleem.github.io/merwrepo/ru.merwleem.flowly_2.19.10-2_iphoneos-arm64.deb)** — arm64 · установка в /var/jb. Прямые касания с Android, iOS и Windows без VNC и AssistiveTouch. Управление экспериментальное, нужен совместимый джейлбрейк. Доступ разрешается на один сеанс; системные касания на физическом устройстве пока не проверены.

- **iOS13 Volume HUD** 1.9.5 — rootful iOS 12, MobileSubstrate, PreferenceLoader, arm64 (A7–A11). [Deb](https://merwleem.github.io/merwrepo/com.local.ios13volumehud_1.9.5_iphoneos-arm.deb).
  Исправлена видимость HUD при удержании кнопки; мягче свайп; заливка без пробега с нуля; кнопка сброса X/Y/длины.

## Файлы

- `Packages`, `Packages.gz`, `Packages.bz2` — метаданные;
- `Release` — MD5/SHA1/SHA256 контрольные суммы;
- `com.local.ios13volumehud_1.9.5_iphoneos-arm.deb` — пакет.

iOS13 Volume HUD собран с meow by sqmrak, https://github.com/sqmrak/meow.
