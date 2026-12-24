# Lighting Control

**Windows x64 · Lenovo Legion 7 16ITHg6 · 307 LEDs**

[Download the latest release](https://github.com/CapStarCat/Lighting-control/releases/latest) · [Report a problem](https://github.com/CapStarCat/Lighting-control/issues)

## Who this is for

I made Lighting Control for my own Legion 7. It is for people who want to layer lighting effects, customize individual keys and case zones, or switch profiles automatically when an app runs. Version 2.3.4 includes 36 presets and a layer editor. It is free for personal, noncommercial use with no time limit, activation or subscription. Optional extras may be offered separately in the future.

**Other laptop models are experimental. Bugs and conflicts with other RGB utilities are possible.** Close competing lighting controls before testing. Closing the main window normally leaves the app running. Use **Exit** in the system tray to stop it.

## What the app accesses

| Feature | Access and purpose |
| --- | --- |
| Keyboard and case | Sends lighting commands to the device controller. A global Windows keyboard hook receives key events while the app runs for reactive effects and shortcuts. |
| Diagnostics | The lighting response log records counters and timing statistics. Version 2.3.4 removes individual key identifiers and press times from this log. Older logs may still contain them. |
| Audio effects | Analyze system playback through Windows loopback capture. The source is the output mix, not the microphone. |
| Screen effects and app rules | Screen effects sample pixels and can read the foreground window title. Profile rules check running processes and the active app. |
| Local files | Installs under `%LOCALAPPDATA%\Programs\LightingControl`. Profiles, settings and logs are under `%LOCALAPPDATA%\LightingControl`. Review logs before sharing them. |

## Download and verify

Choose **LightingControl-2.3.4.exe** and **SHA256SUMS.txt** in the release assets. The GitHub-generated source archives contain the public documentation only. The app is proprietary. Its source is private.

This Windows build is unsigned. To check the downloaded file, run the following in PowerShell in the download folder and compare the result with SHA256SUMS.txt.

```powershell
(Get-FileHash .\LightingControl-2.3.4.exe -Algorithm SHA256).Hash
```

A matching digest confirms that the files match. It does not establish that a program is safe. Read the agreement before installing. License details and third-party notices are available in the app settings.

## Feedback

Please keep feedback constructive, factual and respectful. Include the laptop model, app version, preset, steps to reproduce, expected behavior and actual behavior. Do not post private data in public issues. Support, fixes and updates are not guaranteed.

---

## Для кого эта программа

Я сделал Lighting Control для своего Lenovo Legion 7 16ITHg6. Она пригодится тем, кому в штатной утилите не хватает настройки отдельных клавиш и зон корпуса, сочетания эффектов по слоям и автоматического выбора профиля для каждого приложения.

**Все функции версии 2.3.4 бесплатны для личного некоммерческого использования без ограничения по времени.** Подписка и активация не нужны. В будущем могут появиться отдельные платные дополнения. Поддержка других моделей экспериментальная. Возможны ошибки и конфликты с другими утилитами подсветки. Чтобы полностью закрыть программу, выберите **Exit** в системном трее.

### Доступ к данным

- Пока программа запущена, она получает системные события клавиатуры для эффектов и горячих клавиш. В версии 2.3.4 из диагностики отклика убраны названия отдельных клавиш и время их нажатия. В старых журналах эти сведения могут сохраниться.
- Аудиоэффекты анализируют воспроизводимый звук. Экранные эффекты считывают цвета пикселей и могут получать заголовок активного окна. Правила профилей проверяют запущенные приложения.
- Профили, настройки и журналы хранятся в `%LOCALAPPDATA%\LightingControl`. Проверьте содержимое журналов перед отправкой.

### Как проверить файл и сообщить об ошибке

Скачайте EXE и SHA256SUMS.txt из раздела [Releases](https://github.com/CapStarCat/Lighting-control/releases/latest). Цифровой подписи у сборки нет. Выполните команду PowerShell выше и сравните результат с контрольной суммой. Совпадение подтверждает идентичность файла, но не гарантирует его безопасность. Исходный код приложения закрыт.

Пожалуйста, описывайте проблему конструктивно и по фактам, без перехода на личности. Укажите модель ноутбука, версию, пресет, шаги для повторения ошибки, ожидаемый и фактический результат. Не публикуйте личные данные. Поддержка, исправления и обновления не гарантируются.

© 2026 CapStarCat
