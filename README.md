<div align="center">

# 🎹 KNET IDES 3.0

**Music Data Manager, Wave Editor & SysEx Toolkit for Casio CTK-900 / WK-3200 / WK-3700**

[![English](https://img.shields.io/badge/🇺🇸_English-E11D48?style=for-the-badge)](#english)
[![Русский](https://img.shields.io/badge/🇷🇺_Русский-111827?style=for-the-badge)](#russian)
[![Windows](https://img.shields.io/badge/💻_Windows-7%2B-0F172A?style=for-the-badge)](#requirements)
[![.NET](https://img.shields.io/badge/⚙️_.NET_Framework-4.0-7C3AED?style=for-the-badge)](#requirements)

> 🔀 **Switch Language / Переключить язык:** **[🇺🇸 English](#english)** · **[🇷🇺 Русский](#russian)**

</div>

---

<a name="english"></a>

# 🇺🇸 English

**KNET-IDES3.0** is a Windows desktop app written in **C# (.NET Framework 4.0)** that talks directly to the keyboard over a USB-MIDI interface using the documented Casio SysEx protocol (`44 11 02`, `HDR` / `HDS` / `HDA` bulk transfers) — no hidden Casio engines are involved.

> 🎛️ **Includes:** Music Data Manager · Wave Editor · KiberTools · Parameter Editor · Live Mixer

## ✨ What It Does

### 🗂️ Music Data Manager
- Reads the keyboard inventory over MIDI: user tones, user tones with wave, user drum kits, rhythms, and songs — including exact byte sizes and free memory.
- Sends `.CKF` files to the keyboard and reads them back, with a per-slot list, overwrite confirmation, and verified write (slot name is read back after every transfer).
- Clears a slot on the instrument (verified delete, not just a UI refresh).
- Shows a live console log of every MIDI exchange.

### 🌊 Wave Editor
- Maps up to **32 sample zones** across the keyboard, 4 zones per page.
- Loads WAV splits (`16-bit PCM`, mono/stereo, `8 kHz – 48 kHz`), previews them, and plays them through the piano keybed.
- Per zone: low/high key, original note, loop type, amp envelope, filter envelope, playback mode, region trim.
- Converts the zones into a genuine Casio `.CKF` + `.Z06` (`USER TONE WITH WAVE` or `USER DRUM WITH WAVE`) with the Casio conversion engine. The tone voice has 16 wave slots, so a `USER TONE WITH WAVE` supports up to 16 zones.

### 🛠️ KiberTools (Sample / Instrument Editor)
- Browse the instruments built into the app and the ones you import.
- Per-key pitch, pan, choke group, amp/filter presets, waveform trim.
- Builds drum kits natively and writes `.CKF`.

### 🎚️ Parameter Editor / Mixer
- Patch, DSP, system-effect, setup, and MIDI-CC pages with **READ / APPLY / STORE**.
- Per-part pitch (octave, coarse, fine, bend), MIDI device selection, live mixer.

## 📋 Requirements

- 💻 **Windows 7 or newer** (Windows 10/11 recommended)
- ⚙️ **.NET Framework 4.0** (already on Windows 10/11; on Windows 7 install the small offline `.NET 4.0` installer — no SHA-2 update needed, unlike 4.8)
- 🔌 **USB-MIDI interface** (any class-compliant one; pick input/output in **SETTINGS → MIDI DEVICES**)
- 🎹 **Casio CTK-900 / WK-3200 / WK-3700 / (CTK-691 BETA)**

## 🚀 Install

1. Download `KNET-IDES3.0-Setup.exe` from **Releases**.
2. Run it and choose the install folder.
3. Start **KNET-IDES3.0**, connect the keyboard, and press **SEARCH FOR HARDWARE**.

## 🔄 Updates

The app checks for updates in **SETTINGS → check for updates**. It reads a small `version.json` file, compares versions, downloads the new setup, verifies its **SHA-256**, and only then runs it.

The `update/` folder of this repository holds the current `version.json`; older setups stay available in Releases, so you can always go back to a version that worked for you.

```json
{
  "version": "1.0.0",
  "url": "[https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe](https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe)",
  "sha256": "71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7",
  "notes": "First public release."
}

⚠️ Disclaimer
🏷️ Unofficial project. Not made by, endorsed by, or affiliated with CASIO. "Casio", "CTK", "WK", and the model names belong to their owner.

💾 Transfers write to the instrument's user memory. A wrong slot or an interrupted USB transfer can corrupt a tone or a kit. Always keep a backup of your CKF files and verify the slot after a transfer.

🛡️ Use at your own risk. Provided "as is", without warranty of any kind. The author is not responsible for lost data or damage to your keyboard.

🔌 Do not unplug USB during transfer. After an interruption, restart the app, run SEARCH FOR HARDWARE, and re-send (writes stay locked until re-detection).

🎛️ Sound settings (DSP, EQ, volume) are stored on the keyboard; Parameter Editor writes them only after explicit APPLY.

🙌 Credits
👨‍💻 Made by KNET-Sis.

🔧 Casio conversion engine.

📖 Casio MIDI Implementation documentation for the SysEx format.

⬆️ Back to top · 🇷🇺 Русский

🇷🇺 Русский
KNET-IDES3.0 — настольное приложение для Windows на C# (.NET Framework 4.0), которое общается с синтезатором напрямую по USB-MIDI через документированный протокол Casio SysEx (44 11 02, пакетные передачи HDR / HDS / HDA) — без скрытых движков Casio.

🎛️ Внутри: Music Data Manager · Wave Editor · KiberTools · Parameter Editor · Живой микшер

✨ Что оно умеет
🗂️ Music Data Manager
Считывает память инструмента по MIDI: пользовательские тембры, тембры с волной, пользовательские наборы ударных, стили и композиции — включая точный размер в байтах и свободную память.

Отправляет файлы .CKF на синтезатор и считывает их обратно, со списком по слотам, подтверждением перезаписи и проверкой записи (имя слота считывается обратно после каждой передачи).

Очищает слот на инструменте (проверенное удаление, а не просто обновление интерфейса).

Показывает живой консольный лог каждого обмена по MIDI.

🌊 Wave Editor
Распределяет до 32 зон сэмплов по клавиатуре, по 4 зоны на страницу.

Загружает WAV-нарезки (16-bit PCM, моно/стерео, 8 кГц – 48 кГц), даёт предпрослушивание и позволяет играть ими с клавиатуры.

На каждую зону: нижняя/верхняя клавиша, исходная нота, тип зацикливания, огибающая громкости, огибающая фильтра, режим воспроизведения, обрезка области.

Конвертирует зоны в настоящий Casio .CKF + .Z06 (USER TONE WITH WAVE или USER DRUM WITH WAVE) с помощью движка конвертации Casio. У тембра 16 слотов волн, поэтому USER TONE WITH WAVE поддерживает до 16 зон.

🛠️ KiberTools (редактор сэмплов / инструментов)
Просмотр встроенных в приложение и импортированных инструментов.

Питч по клавишам, панорама, группа заглушения, пресеты огибающих/фильтров, обрезка формы волны.

Нативно собирает наборы ударных и записывает .CKF.

🎚️ Parameter Editor / Mixer
Страницы Patch, DSP, системных эффектов, настроек и MIDI-CC с READ / APPLY / STORE.

Питч по партиям (октава, грубо, точно, бенд), выбор MIDI-устройств, живой микшер.

📋 Требования
💻 Windows 7 или новее (рекомендуются Windows 10/11)

⚙️ .NET Framework 4.0 (уже есть в Windows 10/11; на Windows 7 нужен офлайн-установщик .NET 4.0 — обновление SHA-2 не нужно, в отличие от 4.8)

🔌 USB-MIDI интерфейс (любой совместимый; выбор входа/выхода в SETTINGS → MIDI DEVICES)

🎹 Casio CTK-900 / WK-3200 / WK-3700 / (CTK-691 BETA)

🚀 Установка
Скачайте KNET-IDES3.0-Setup.exe из Releases.

Запустите и выберите папку установки.

Откройте KNET-IDES3.0, подключите инструмент и нажмите SEARCH FOR HARDWARE.

🔄 Обновления
Приложение проверяет обновления в SETTINGS → check for updates. Оно читает небольшой файл version.json, сравнивает версии, скачивает новый установщик, проверяет SHA-256 и только после этого запускает.

Папка update/ этого репозитория содержит актуальный version.json; старые сборки остаются в Releases, так что всегда можно вернуться к рабочей версии.

{
  "version": "1.0.0",
  "url": "[https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe](https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe)",
  "sha256": "71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7",
  "notes": "First public release."
}

⚠️ Отказ от ответственности
🏷️ Неофициальный проект. Не создан, не одобрен и не связан с CASIO. "Casio", "CTK", "WK" и названия моделей принадлежат их владельцу.

💾 Передачи записывают в пользовательскую память инструмента. Неверный слот или обрыв USB могут повредить тембр или набор. Всегда делайте бэкап .CKF и проверяйте слот после передачи.

🛡️ Использование на свой страх и риск. ПО предоставляется "как есть", без гарантий. Автор не несёт ответственности за потерю данных или повреждение инструмента.

🔌 Не отключайте USB во время передачи. После сбоя перезапустите приложение, нажмите SEARCH FOR HARDWARE и отправьте заново (запись заблокирована до повторного обнаружения).

🎛️ Параметры звука (DSP, EQ, громкость) хранятся на инструменте; Parameter Editor записывает их только после явного APPLY.

🙌 Авторы
👨‍💻 Автор: KNET-Sis.

🔧 Движок конвертации Casio.

📖 Документация Casio MIDI Implementation для формата SysEx.

⬆️ Наверх · 🇺🇸 English
