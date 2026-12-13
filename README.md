# Lampa + Filmix: every episode plays the same wrong video — fix

**RU:** Lampa (Онлайн Мод, источник Filmix) на NVIDIA Shield вместо нужной серии показывает один и тот же посторонний ролик. Ниже — что помогло.
**EN:** Lampa (Online Mod, Filmix source) on NVIDIA Shield plays the same unrelated video for every episode. The fix is below.

---

## 🇷🇺 Проблема

- **Устройство:** NVIDIA Shield TV Pro
- **Приложение:** Lampa 1.14.0 (604), плагин «Онлайн Мод» от 06.12.2026
- **Источник:** Filmix, качество 480p

Разные серии **разных сериалов** открывают **одно и то же чужое видео**. Имена файлов у серий разные, но размер ответа сервера одинаковый (`Content-Range` — 646 888 299 байт), то есть приходит один и тот же файл-заглушка.

Что **не** помогло:
- смена плеера (VLC ↔ встроенный);
- выбор другой озвучки;
- ручной поиск тайтла заново.

## ✅ Решение (заняло пару минут)

1. В Lampa: **Настройки → Онлайн Мод → Filmix → «Добавить устройство на Filmix»**.
2. Привяжите устройство к своему аккаунту Filmix по инструкции на экране. Хватает **бесплатного** аккаунта — PRO не нужен.
3. **Важно:** в уже открытом списке серий ошибка остаётся. Выйдите на **карточку фильма/сериала**, снова откройте **«Смотреть → Онлайн → Filmix»** и выберите серию заново.
4. Теперь серии воспроизводятся правильно.

## Что пока неизвестно

- Точная причина на стороне источника. Похоже, без привязанного устройства Filmix отдаёт заглушку вместо нужного файла.
- Насколько это решение постоянное.

Если решение не сработало или вы нашли причину — откройте Issue в этом репозитории.

---

## 🇺🇸 Problem

- **Device:** NVIDIA Shield TV Pro
- **App:** Lampa 1.14.0 (604), "Online Mod" plugin dated 2026-12-06
- **Source:** Filmix, 480p

Different episodes of **different shows** all play **the same unrelated video**. The episode file names differ, but the server returns the same response size (`Content-Range` 646,888,299 bytes) — the same placeholder file every time.

Did **not** help: switching player (VLC ↔ built-in), changing the voice track, searching the title again.

## ✅ Fix

1. In Lampa: **Settings → Online Mod → Filmix → "Add device to Filmix"** (Добавить устройство на Filmix).
2. Link the device to your Filmix account following the on-screen steps. A **free** account is enough — no PRO needed.
3. **Important:** the episode list that is already open keeps the bug. Go back to the **title card**, reopen **Watch → Online → Filmix**, and pick the episode again.
4. Episodes now play correctly.

## Unknown

- The exact upstream cause (looks like Filmix serves a placeholder to unlinked devices).
- Whether the fix is permanent.

Tested 2026-12-13. Plugin repository: https://github.com/nb557/plugins
