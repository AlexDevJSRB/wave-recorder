# Wave Recorder

Free, local tab audio recording for desktop Google Chrome 116 or later. English and Russian interface. No account or payment required.

**[Download the extension ZIP](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/Wave-Recorder-2.3.0.zip)** · [Optional AI PRO for Mac](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/Wave-Recorder-AI-PRO-Mac-2.0.0.zip) · [SHA-256 checksums](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/SHA256SUMS.txt)

Download the two named release assets as needed. GitHub’s automatically generated Source code archives contain only this guide.

## Install on desktop Chrome

1. Extract **Wave-Recorder-2.3.0.zip** to a permanent folder. It should contain `manifest.json`.
2. Open `chrome://extensions` in the address bar. Turn on Developer mode, select **Load unpacked** and choose the folder.
3. Pin Wave Recorder. Open a tab playing audio, choose MP3, WAV or M4A and click **Start recording**. Only record material you have permission to capture.

Start each tab separately. Use the timer, set track lengths and pauses or schedule recording. Chrome connects to audio when you schedule it. Keep the computer awake and the tab open. Edit, merge and download copies in **My recordings**. Duration depends on available space. Long recordings may be split into parts.

Updates are manual. Back up important recordings, finish active sessions, replace the files in the same folder and reload the extension. **Removing the extension clears its library.**

## Optional AI PRO

On an Apple silicon Mac, download the separate AI PRO ZIP and follow its bilingual README. This script-based kit requires Terminal, uv, Homebrew FFmpeg and space for Python and model downloads. Use your own Wave Recorder extension ID to register the helper with Chrome. Enable AI PRO in the library. It can transcribe speech, suggest titles, create notes and export text. AI-generated content and speaker labels may contain errors. Notes can be in Russian regardless of interface language.

## Privacy and support

The extension uses tabCapture for tab audio you select, offscreen to keep recording with the popup closed, and unlimitedStorage to save large files locally. The optional helper uses nativeMessaging. Neither component uploads recordings, collects browsing history or includes advertising or analytics. The Mac setup downloads dependencies and model files. The helper processes audio and text locally and may create temporary audio files. Deleting a recording removes associated notes in the browser. Downloaded copies remain until you delete them.

Report bugs in [Issues](https://github.com/AlexDevJSRB/wave-recorder/issues). Include browser version, OS, steps and expected behavior. Do not post recordings, private transcripts or credentials.

## Русский

**[Скачать расширение](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/Wave-Recorder-2.3.0.zip)** · [AI PRO для Mac](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/Wave-Recorder-AI-PRO-Mac-2.0.0.zip) · [Контрольные суммы](https://github.com/AlexDevJSRB/wave-recorder/releases/download/v2.3.0/SHA256SUMS.txt)

Для настольного Google Chrome 116 и новее. Текущая версия бесплатна и работает без регистрации. Выбирайте архив с названием Wave Recorder, в автоматически созданных GitHub архивах Source code только инструкция.

1. Распакуйте ZIP расширения в постоянную папку с файлом `manifest.json`.
2. Откройте `chrome://extensions`, включите «Режим разработчика» и нажмите «Загрузить распакованное расширение». Выберите эту папку.
3. Закрепите Wave Recorder. На вкладке со звуком выберите формат и нажмите «Начать запись». Записывайте только с необходимыми разрешениями.

Для каждой вкладки запускайте запись отдельно. Доступны таймер, расписание, отдельные треки, обрезка, объединение и пакетное скачивание. Оставляйте вкладку открытой, а компьютер включённым без сна. Длительность зависит от места на диске. Длинные записи могут делиться на части.

**Перед обновлением** скачайте важные файлы и завершите запись. Замените содержимое прежней папки файлами новой версии и перезагрузите расширение. При удалении расширения библиотека очищается.

**Для AI PRO** нужен отдельный бесплатный комплект на Mac с чипом Apple. Внутри есть инструкция на русском и английском. Требуются Терминал, uv и FFmpeg через Homebrew. При установке загружаются модели и зависимости. Укажите идентификатор своего расширения. В разделе «Мои записи» нажмите FREE и подключите AI PRO.

Аудио и текст обрабатываются локально. История посещений не собирается. Удаление записи в браузере удаляет связанные заметки. Уже скачанные копии останутся на компьютере. [Сообщить о проблеме](https://github.com/AlexDevJSRB/wave-recorder/issues) можно без отправки записей или личных данных.
