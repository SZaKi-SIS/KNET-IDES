Markdown[English](#english) · [Russian](#russian)

---

<a name="english"></a>

# KNET IDES 3.0 · 

Music Data Manager and Wave Editor for the **Casio CTK-900 / WK-3200 / WK-3700** keyboards,
with a sample-to-CKF converter (KiberTools), a Parameter Editor and a mixer.

KNET-IDES3.0 is a Windows desktop app written in C# (.NET Framework 4.0). It talks to the
keyboard directly over a USB-MIDI interface using the documented Casio SysEx protocol
(`44 11 02`, HDR / HDS / HDA bulk transfers) - no hidden Casio engines are involved.

---

## What it does

### Music Data Manager
- Reads the keyboard inventory over MIDI: user tones, user tones with wave, user drum
  kits, rhythms and songs, including their exact byte sizes and free memory.
- Sends `.CKF` files to the keyboard and reads them back, with a per-slot list,
  overwrite confirmation and a verified write (the slot name is read back after
  every transfer).
- Clears a slot on the instrument (verified delete, not just a UI refresh).
- Shows a live console log of every MIDI exchange.

### Wave Editor
- Maps up to **32 sample zones** across the keyboard, 4 zones per page.
- Loads WAV splits (16-bit PCM, mono/stereo, 8 kHz - 48 kHz), previews them and
  plays them through the piano keybed.
- Per zone: low/high key, original note, loop type, amp envelope, filter envelope,
  playback mode, region trim.
- Converts the zones into a genuine Casio `.CKF` + `.Z06` (USER TONE WITH WAVE or
  USER DRUM WITH WAVE) with the Casio conversion engine.
  The tone voice has 16 wave slots, so a USER TONE WITH WAVE supports up to 16 zones.

### KiberTools (sample / instrument editor)
- Browse the instruments built into the app and the ones you import.
- Per-key pitch, pan, choke group, amp/filter presets, waveform trim.
- Builds drum kits natively and writes `.CKF`.

### Parameter Editor / Mixer
- Patch, DSP, system-effect, setup and MIDI-CC pages with READ / APPLY / STORE.
- Per-part pitch (octave, coarse, fine, bend), MIDI device selection, live mixer.

---

## Requirements

- Windows 7 or newer (Windows 10/11 recommended)
- .NET Framework 4.0 (already on Windows 10/11; on Windows 7 install the small offline .NET 4.0 installer - no SHA-2 update needed, unlike 4.8)
- A USB-MIDI interface (any class-compliant one; the app lets you pick the exact
  input/output in **SETTINGS → MIDI DEVICES**)
- A Casio CTK-900 / WK-3200 / WK-3700 / (CTK-691 BETA)

## Install

1. Download `KNET-IDES3.0-Setup.exe` from Releases.
2. Run it and choose the install folder.
3. Start **KNET-IDES3.0**, connect the keyboard and press **SEARCH FOR HARDWARE**.

## Updates

The app checks for updates in **SETTINGS → check for updates**. It reads a small
`version.json` file, compares versions, downloads the new setup, verifies its
SHA-256 and only then runs it.

The `update/` folder of this repository holds the current `version.json`; older
setups stay available in Releases, so you can always go back to a version that
worked for you.

```json
{
  "version": "1.0.0",
  "url": "[https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe](https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe)",
  "sha256": "71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7",
  "notes": "First public release."
}
DisclaimerUnofficial project. It is not made by, endorsed by or affiliated with CASIO."Casio", "CTK", "WK" and the model names belong to their owner.Transfers write to the instrument's user memory. A wrong slot or aninterrupted USB transfer can corrupt a tone or a kit. Always keep a backup ofyour CKF files and verify the slot after a transfer.Use at your own risk. The software is provided "as is", without warranty ofany kind. The author is not responsible for lost data or damage to your keyboard.Do not unplug the USB cable during a transfer. After an interruption, restartthe app, run SEARCH FOR HARDWARE and re-send the file (the app refuses writesuntil the device is re-detected for this reason).Sound settings (DSP, EQ, volume) are stored on the keyboard; the ParameterEditor writes them only after an explicit APPLY.CreditsMade by KNET-Sis.Casio conversion engineCasio MIDI Implementation documentation for the SysEx format.KNET IDES 3.0 ·Менеджер музыкальных данных и волновой редактор для синтезаторов Casio CTK-900 / WK-3200 / WK-3700,с конвертером сэмплов в CKF (KiberTools), редактором параметров и микшером.KNET-IDES3.0 — это десктопное приложение для Windows, написанное на C# (.NET Framework 4.0). Оно общается ссинтезатором напрямую через интерфейс USB-MIDI с использованием документированного протокола Casio SysEx(44 11 02, пакетные передачи HDR / HDS / HDA) — без скрытых движков Casio.Что оно умеетMusic Data ManagerСчитывает содержимое памяти синтезатора по MIDI: пользовательские тембры, тембры с волной, пользовательские наборыударных, стили и композиции, включая их точный размер в байтах и свободную память.Отправляет файлы .CKF на синтезатор и считывает их обратно, со списком по слотам,подтверждением перезаписи и проверкой записи (имя слота считывается обратно послекаждой передачи).Очищает слот на инструменте (проверенное удаление, а не просто обновление интерфейса).Показывает живой консольный лог каждого обмена по MIDI.Wave EditorРаспределяет до 32 зон сэмплов по клавиатуре, по 4 зоны на страницу.Загружает нарезки WAV (16-bit PCM, моно/стерео, 8 кГц - 48 кГц), даёт предпрослушивание ипозволяет играть ими с клавиатуры.На каждую зону: нижняя/верхняя клавиша, исходная нота, тип зацикливания, огибающая громкости, огибающая фильтра,режим воспроизведения, обрезка области.Конвертирует зоны в настоящий Casio .CKF + .Z06 (USER TONE WITH WAVE илиUSER DRUM WITH WAVE) с помощью движка конвертации Casio.У тембра 16 слотов волн, поэтому USER TONE WITH WAVE поддерживает до 16 зон.KiberTools (редактор сэмплов / инструментов)Просмотр встроенных в приложение и импортированных инструментов.Питч по клавишам, панорама, группа заглушения, пресеты огибающих/фильтров, обрезка формы волны.Нативно собирает наборы ударных и записывает .CKF.Parameter Editor / MixerСтраницы Patch, DSP, системных эффектов, настроек и MIDI-CC с READ / APPLY / STORE.Питч по партиям (октава, грубо, точно, бенд), выбор MIDI-устройства, живой микшер.ТребованияWindows 7 или новее (рекомендуются Windows 10/11).NET Framework 4.0 (уже есть в Windows 10/11; на Windows 7 установите небольшой офлайн-установщик .NET 4.0 — обновление SHA-2 не нужно, в отличие от 4.8)Интерфейс USB-MIDI (любой совместимый; приложение позволяет выбрать точныйвход/выход в SETTINGS → MIDI DEVICES)Синтезатор Casio CTK-900 / WK-3200 / WK-3700 / (CTK-691 BETA)УстановкаСкачайте KNET-IDES3.0-Setup.exe из Releases.Запустите его и выберите папку установки.Запустите KNET-IDES3.0, подключите синтезатор и нажмите SEARCH FOR HARDWARE.ОбновленияПриложение проверяет обновления в SETTINGS → check for updates. Оно читает небольшойфайл version.json, сравнивает версии, скачивает новый установщик, проверяет егоSHA-256 и только после этого запускает.Папка update/ этого репозитория содержит актуальный version.json; старыеустановщики остаются доступными в Releases, так что всегда можно вернуться к рабочей версии.{
  "version": "1.0.0",
  "url": "[https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe](https://github.com/SZaKi-SIS/KNET-IDES/releases/download/v1.0.0/KNET-IDES3.0-Setup.exe)",
  "sha256": "71939d3241520b34d2dd4203d9cb7b2e927de5bbd5a54801d9a4ca9bcfd76bb7",
  "notes": "First public release."
}
Отказ от ответственностиНеофициальный проект. Не создан, не одобрен и не связан с CASIO."Casio", "CTK", "WK" и названия моделей принадлежат их владельцу.Передачи записывают в пользовательскую память инструмента. Неверный слот илипрерванная передача по USB могут повредить тембр или набор. Всегда храните резервную копиюваших файлов CKF и проверяйте слот после передачи.Использование на свой страх и риск. Программное обеспечение предоставляется "как есть", без каких-либогарантий. Автор не несёт ответственности за потерю данных или повреждение вашего синтезатора.Не отключайте кабель USB во время передачи. После прерывания перезапуститеприложение, выполните SEARCH FOR HARDWARE и отправьте файл заново (приложение блокирует записьдо повторного обнаружения устройства по этой причине).Параметры звука (DSP, EQ, громкость) хранятся на синтезаторе; ParameterEditor записывает их только после явного APPLY.

## License

KNET-IDES 3.0 - © KNET-Sis.
