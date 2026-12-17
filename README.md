# YouT Download

Android video & audio downloader built with **Kotlin**, **Jetpack Compose (Material 3)**, **yt-dlp**, and **FFmpegKit**.
No ads, no analytics, no tracking — all cookies (optional) stay strictly local on your device.

## Features
- Download **MP4** video (`144p`–`1080p`+) and **M4A** audio powered by **yt-dlp** (with automatic & manual in-app engine updates).
- Fast, stutter-free **MP4** muxing via **FFmpegKit** (`-c copy -movflags +faststart`).
- Support for **single videos**, **Shorts**, **playlists**, **channels**, and **built-in YouTube search**.
- **Quick Share** bottom-sheet overlay directly over YouTube.
- Separate default save folders for **Video** and **Audio**, plus automatic subfolders for playlists and channels.
- Clean **M4A** filenames, tags, and embedded album artwork (`jaudiotagger`).
- Download queue with pause/resume, sorting, vertical scrollbar, low-battery auto-pause (`< 15%`), and Light/Dark/System themes.
- In-app **GitHub Releases** update check and one-tap error log sharing.

## Feedback & Bug Reports
Please open an issue in [GitHub Issues](https://github.com/vitalab-dev/yout-download/issues).
When reporting a download error, you can attach `yout_download_error_log.txt` using **Settings → Error Log → Share**.

## License
Licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE).

---

# YouT Download (RU)

Android-приложение для загрузки видео и аудио с YouTube на базе **Kotlin**, **Jetpack Compose (Material 3)**, **yt-dlp** и **FFmpegKit**.
Без рекламы, аналитики и слежки — все данные и необязательные куки входа хранятся только локально на устройстве.

## Возможности
- Загрузка видео (**MP4**, `144p`–`1080p`+) и аудио (**M4A**) через **yt-dlp** с автоматическим и ручным обновлением движка.
- Быстрая и плавная склейка **MP4** через **FFmpegKit** (`-c copy -movflags +faststart`).
- Поддержка одиночных роликов, **Shorts**, **плейлистов**, **каналов** и **поиска прямо с Главной**.
- Быстрая шторка **«Поделиться»** поверх YouTube.
- Раздельные папки по умолчанию для **видео** и **аудио**, автосоздание подпапок для плейлистов и каналов.
- Чистые названия, теги и обложки для музыки (**M4A**).
- Очередь с паузой, докачкой, сортировкой, полосой прокрутки, автопаузой при низком заряде (`< 15%`) и поддержкой светлой/тёмной/системной тем.
- Проверка обновлений через **GitHub Releases** и отправка журнала ошибок файлом `.txt`.

## Отзывы и ошибки
Оставляйте отзывы и баг-репорты в [GitHub Issues](https://github.com/vitalab-dev/yout-download/issues).
При ошибке загрузки можно прикрепить лог через **Настройки → Журнал ошибок → Поделиться**.

## Лицензия
**GNU General Public License v3.0 (GPL-3.0)** — см. [LICENSE](LICENSE).
