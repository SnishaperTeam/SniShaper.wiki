[中文](Linux-Packages) | [English](EN-Linux-Packages) | [Русский](RU-Linux-Packages)

# Пакеты Linux

Помимо архива, SniShaper распространяется для Linux в форматах `.deb`, `.rpm` и AppImage (`amd64` / `arm64`). Определения упаковки — в каталоге `packaging/` репозитория; конвейер релизов собирает и загружает их при каждом релизе; вручную запускаемый рабочий процесс `linux-packages` также доступен.

## Форматы и покрытие

| Формат | Покрытие | Примечания |
| --- | --- | --- |
| `.deb` | Ubuntu 24.04+, Debian 13+ | GUI + CLI, desktop-файл, значок 512x512 |
| `.rpm` | Fedora 40+ | Собирается из той же конфигурации, что и deb |
| AppImage | любой дистрибутив | Один файл без установки, со всеми зависимостями, только GUI |
| Flatpak / Snap | — | Не предоставляются: песочница конфликтует с TUN/системным прокси |

GUI требует GTK4 + WebKitGTK 6.0; зависимости для каждого дистрибутива и различия имён пакетов перечислены в `docs/linux-packages_RU.md` репозитория. Системному прокси и TUN нужны **права администратора**; обычный прокси-режим работает без повышения прав.

## Установка / обновление / удаление

```bash
# deb (той же командой обновляется, заменяя файлы на месте)
sudo apt install ./snishaper_<версия>_amd64.deb
# rpm
sudo dnf install ./snishaper-<версия>_amd64.rpm
# AppImage
chmod +x SniShaper-<версия>-amd64.AppImage && ./SniShaper-<версия>-amd64.AppImage
```

- Обновление: менеджер пакетов заменяет только файлы пакета в `/usr`.
- Удаление: `apt remove snishaper` / `dnf remove snishaper`; AppImage удаляется вместе с файлом.
- **Пользовательские данные никогда не затрагиваются при обновлении и удалении**; при необходимости удаляйте их вручную. Конфигурация и правила хранятся в переносимом виде рядом с бинарным файлом (как в Windows); сертификаты и логи — в `~/.config/snishaper`. Если каталог бинарного файла недоступен для записи (deb/rpm в `/usr`), данные остаются в `~/.config/snishaper`, как раньше.

## Пакет для программных маршрутизаторов (Soft-Router Bundle)

Для программных маршрутизаторов (OpenWrt / мини-ПК на Debian) конвейер релизов дополнительно публикует `snishaper-softrouter-<arch>.tar.gz` (`amd64` / `arm64` / `armv7`): статический CLI без CGO с seed-файлами `config/` и `rules/` и двумя сервисными скриптами — `snishaper.init` (procd для OpenWrt) и `snishaper.service` (systemd). Шаблоны лежат в `packaging/softrouter/` репозитория.

```bash
tar -xzf snishaper-softrouter-amd64.tar.gz -C /opt/snishaper
# OpenWrt (procd)
cp /opt/snishaper/snishaper.init /etc/init.d/snishaper && chmod +x /etc/init.d/snishaper
/etc/init.d/snishaper enable && /etc/init.d/snishaper start
# Debian (systemd)
cp /opt/snishaper/snishaper.service /etc/systemd/system/snishaper.service
systemctl daemon-reload && systemctl enable --now snishaper
```

Сервисные скрипты запускают `snishaper --serve` на переднем плане; `config/` и `rules/` читаются рядом с бинарным файлом (переносимая компоновка). Режиму TUN нужны права root.
