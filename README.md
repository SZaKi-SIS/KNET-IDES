
| [<br>

<br>**🇺🇸 ENGLISH**<br>

<br>

 | [<br>

<br>**🇷🇺 РУССКИЙ**<br>

<br>

 |
| --- | --- |


# KNET IDES 3.0

**Direct USB-MIDI SysEx toolkit, Wave Editor, and Music Data Manager for Casio CTK-900, WK-3200, and WK-3700.**

Built in **C# (.NET Framework 4.0)** to talk straight to the hardware over the documented Casio SysEx protocol (`44 11 02`, `HDR` / `HDS` / `HDA` bulk transfers). No hidden Casio engines, no black-box wrappers.

> **Core modules:** Music Data Manager · Wave Editor · KiberTools · Parameter Editor · Live Mixer

## What It Does

* **Music Data Manager:** Full MIDI inventory scan (user tones, wave tones, drum kits, rhythms, songs, exact byte sizes, free memory). Verified `.CKF` read/write with slot listing, overwrite confirmation, slot name read-back, real hardware slot clearing, and a live MIDI console log.
* **Wave Editor:** Up to **32 sample zones** (4 per page). Loads `16-bit PCM` WAV splits (mono/stereo, `8 kHz – 48 kHz`), previews audio, triggers zones from the piano keybed, and edits low/high key, root note, loop type, amp/filter envelopes, playback mode, and trim. Exports genuine Casio `.CKF` + `.Z06` (`USER TONE WITH WAVE` or `USER DRUM WITH WAVE`; 16 wave slots per tone voice = up to 16 zones).
* **KiberTools:** Browse built-in and imported instruments, tune per-key pitch, pan, choke groups, amp/filter presets, and trim waveforms. Builds drum kits natively into `.CKF`.
* **Parameter Editor / Mixer:** Patch, DSP, system-effect, setup, and MIDI-CC pages with **READ / APPLY / STORE**, per-part pitch (octave, coarse, fine, bend), MIDI port selection, and live mixing.

## Requirements

* **OS:** Windows 7 or newer (Windows 10/11 recommended)
* **Runtime:** .NET Framework 4.0 (preinstalled on Windows 10/11; Windows 7 offline installer needs no SHA-2 update, unlike 4.8)
* **Interface:** Class-compliant USB-MIDI (**SETTINGS → MIDI DEVICES**)
* **Hardware:** Casio CTK-900, WK-3200, WK-3700, and CTK-691 (BETA)

## Install

1. Grab `KNET-IDES3.0-Setup.exe` from Releases.
2. Run the installer and pick your target directory.
3. Plug in the keyboard, launch **KNET-IDES3.0**, and hit **SEARCH FOR HARDWARE**.

## Updates

Checks **SETTINGS → check for updates** against `version.json` in `update/`, compares versions, downloads the installer, verifies **SHA-256**, and only then launches it. Older builds stay in Releases for rollback.

> `{"version":"1.0.0","url":"[https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe](https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe)","sha256":"71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7","notes":"First public release."}`

## Disclaimer

* **Unofficial project.** Not made by, endorsed by, or affiliated with CASIO. *Casio*, *CTK*, and *WK* belong to their respective owners.
* **Direct memory writes.** Wrong slot selection or a dropped USB transfer can corrupt tones or kits. Keep `.CKF` backups and verify every slot.
* **No warranty.** Provided *"as is"* at your own risk; the author is not liable for data loss or hardware damage.
* **Cable discipline.** Never pull USB mid-transfer. After an interruption, restart, run **SEARCH FOR HARDWARE**, and resend (writes stay locked until re-detection).
* **Sound state.** DSP, EQ, and volume stay on the instrument; Parameter Editor writes them only on explicit **APPLY**.

## Credits

* **Author:** KNET-Sis
* **Engine:** Casio conversion engine
* **Reference:** Casio MIDI Implementation (SysEx format)

[Top](https://www.google.com/search?q=%23knet-ides-30) · [Русский](https://www.google.com/search?q=%23russian)

---

# KNET IDES 3.0

**Прямой USB-MIDI SysEx-инструментарий, волновой редактор и менеджер данных для Casio CTK-900, WK-3200 и WK-3700.**

Написан на **C# (.NET Framework 4.0)** и общается с железом напрямую по документированному протоколу Casio SysEx (`44 11 02`, пакетные передачи `HDR` / `HDS` / `HDA`). Без скрытых движков Casio и мутных прокладок.

> **Внутри:** Music Data Manager · Wave Editor · KiberTools · Parameter Editor · Живой микшер

## Возможности

* **Music Data Manager:** Полное чтение памяти по MIDI (пользовательские тембры, тембры с волной, наборы ударных, стили, композиции, точный размер в байтах, свободная память). Проверка записи `.CKF` со списком слотов, подтверждением перезаписи, обратным чтением имени слота, реальной очисткой на железе и живым консольным логом MIDI.
* **Wave Editor:** До **32 зон сэмплов** (по 4 на страницу). Загрузка WAV (`16-bit PCM`, моно/стерео, `8 кГц – 48 кГц`), предпрослушка, игра с клавиатуры, настройка диапазона нот, исходного тона, петли, огибающих громкости/фильтра, режима воспроизведения и обрезки. Экспорт в Casio `.CKF` + `.Z06` (`USER TONE WITH WAVE` или `USER DRUM WITH WAVE`; 16 слотов волн у тембра = до 16 зон).
* **KiberTools:** Встроенные и импортированные инструменты, питч по клавишам, панорама, группы заглушения, пресеты огибающих/фильтров и обрезка волны. Нативная сборка ударных в `.CKF`.
* **Parameter Editor / Mixer:** Страницы Patch, DSP, системных эффектов, настроек и MIDI-CC с **READ / APPLY / STORE**, питч по партиям (октава, грубо, точно, бенд), выбор MIDI-портов и живой микшер.

## Требования

* **ОС:** Windows 7 и новее (рекомендуются Windows 10/11)
* **Платформа:** .NET Framework 4.0 (уже есть в Windows 10/11; для Windows 7 нужен офлайн-установщик без SHA-2, в отличие от 4.8)
* **Интерфейс:** Совместимый USB-MIDI (**SETTINGS → MIDI DEVICES**)
* **Железо:** Casio CTK-900, WK-3200, WK-3700 и CTK-691 (BETA)

## Установка

1. Скачайте `KNET-IDES3.0-Setup.exe` из Releases.
2. Запустите установщик и выберите папку.
3. Подключите инструмент, откройте **KNET-IDES3.0** и нажмите **SEARCH FOR HARDWARE**.

## Обновления

Проверяет **SETTINGS → check for updates** по `version.json` из `update/`, сверяет версии, качает установщик, проверяет **SHA-256** и только потом запускает. Старые сборки остаются в Releases для отката.

> `{"version":"1.0.0","url":"https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe","sha256":"71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7","notes":"First public release."}`

## Отказ от ответственности

* **Неофициальный проект.** Не создан, не одобрен и не связан с CASIO. *Casio*, *CTK* и *WK* принадлежат правообладателям.
* **Прямая запись в память.** Ошибочный слот или обрыв USB могут угробить тембр или кит. Держите бэкапы `.CKF` и проверяйте слоты.
* **Без гарантий.** Предоставляется *«как есть»* на ваш страх и риск; автор не отвечает за потерю данных или повреждение железа.
* **Кабель USB.** Не дёргайте кабель во время передачи. После сбоя перезапустите, нажмите **SEARCH FOR HARDWARE** и отправьте заново (запись заблокирована до повторного обнаружения).
* **Параметры звука.** DSP, EQ и громкость хранятся на инструменте; Parameter Editor пишет их только по явному **APPLY**.

## Авторы

* **Автор:** KNET-Sis
* **Движок:** Casio conversion engine
* **Документация:** Casio MIDI Implementation (формат SysEx)

[Наверх](https://www.google.com/search?q=%23knet-ides-30) · [English](https://www.google.com/search?q=%23english)
