# RanguCore

**Windows x64 · Rust · v1.4.1** &nbsp; | &nbsp; [Русский](#русский) · [English](#english)

## Русский

**RanguCore** — бесплатная программа для управления несколькими окнами Roblox в Windows. Она показывает, сколько ресурсов использует каждый клиент, помогает расставить окна на одном или нескольких мониторах и ведёт статистику игрового времени по аккаунтам.

Например, можно оставить основное окно на первом мониторе, разместить остальные сеткой на втором и ограничить нагрузку фоновых клиентов на процессор. Сохраните раскладку и закрепите места за аккаунтами, чтобы при следующем запуске не расставлять окна вручную.

**[Скачать RanguCore 1.4.1 для Windows x64 (ZIP)](https://github.com/SainTcxz/RanguCore/releases/download/v1.4.1/RanguCore-v1.4.1-Rust.zip)** · [Что нового в 1.4.1](https://github.com/SainTcxz/RanguCore/releases/tag/v1.4.1)

### Первый запуск

1. Распакуйте весь архив в отдельную папку и запустите `RanguCore.exe`. Устанавливать Rust не нужно.
2. Запустите Roblox и войдите в игру. На вкладке **«Запуск»** появится список открытых окон.
3. Откройте **«Обзор»**, чтобы посмотреть нагрузку на компьютер, или **«Окна»**, чтобы настроить раскладку.

Если обновляете программу, сначала завершите RanguCore через меню в системном трее. Распакуйте архив в папку программы с заменой файлов. Прежние настройки загрузятся автоматически.

### Что можно настроить

| Вкладка | Возможности |
| --- | --- |
| **Обзор** | Следите за FPS каждого клиента, загрузкой CPU и GPU, расходом оперативной памяти и температурой. Для быстрого просмотра включите компактный режим. |
| **Аккаунты** | Смотрите текущую игру и время в игре за сегодня, последние 7 и 30 дней. Задавайте отдельные лимиты CPU и памяти для каждого аккаунта. |
| **Производительность** | Ограничивайте нагрузку фоновых клиентов вручную или автоматически при высокой загрузке процессора. В экономичном режиме сама программа реже обновляет статистику. |
| **Окна** | Перетаскивайте окна в редакторе раскладки, меняйте их размер и задавайте точные координаты. Сохраняйте схемы для повторного использования. |
| **Оформление** | Выбирайте цвета, фон и визуальные эффекты. Сохраняйте темы и делитесь ими. |
| **Настройки** | Выбирайте язык, горячие клавиши и уведомления. Настраивайте автозапуск, порядок вкладок и запуск в трее. Создавайте резервные копии настроек. |

### Как включить FPS и температуру

В разделе **«Производительность» → «Температура и фактический FPS»** включите нужные показатели. Результаты появятся в **«Обзоре»**.

PresentMon входит в комплект. Для измерения FPS могут понадобиться права администратора. Доступность температурных датчиков зависит от оборудования и драйверов. Прочерк означает, что свежих данных пока нет.

---

## English

**RanguCore** is a free Windows app for managing multiple Roblox windows. It shows how much CPU and memory each client uses, helps you arrange windows across one or more monitors, and tracks playtime by account.

For example, you can keep your main game on one monitor, arrange the other windows in a grid on a second monitor, and limit CPU usage for background clients. Save the layout and assign positions to accounts to reuse the same setup next time.

**[Download RanguCore 1.4.1 for Windows x64 (ZIP)](https://github.com/SainTcxz/RanguCore/releases/download/v1.4.1/RanguCore-v1.4.1-Rust.zip)** · [What’s new in 1.4.1](https://github.com/SainTcxz/RanguCore/releases/tag/v1.4.1)

### Getting started

1. Extract the entire archive into a separate folder and run `RanguCore.exe`. You don’t need to install Rust.
2. Open Roblox and join a game. The **Launch** tab lists your open windows.
3. Open **Overview** to check resource usage or **Windows** to arrange your layout.

To update, first exit RanguCore from the system tray menu. Extract the archive into the existing application folder and replace the old files. RanguCore loads your previous settings automatically.

### What you can do

| Tab | Features |
| --- | --- |
| **Overview** | Monitor FPS for each client, CPU and GPU usage, memory, and temperatures. Switch to compact mode for a quick view. |
| **Accounts** | See the current game and playtime for today, the last 7 days, and the last 30 days. Set CPU and memory limits for individual accounts. |
| **Performance** | Limit background CPU usage manually or let RanguCore apply limits when CPU usage is high. Eco mode reduces how often the app refreshes statistics. |
| **Windows** | Drag and resize windows in the layout editor or enter exact coordinates. Save layouts for reuse. |
| **Appearance** | Customize colors, backgrounds, and visual effects. Save and share themes. |
| **Settings** | Choose your language, shortcuts, and notifications. Configure startup, tab order, and system tray behavior. Back up your settings. |

### How to enable FPS and temperature monitoring

Go to **Performance → Temperature and measured FPS** and enable the readings you want. The results appear in **Overview**.

PresentMon is included. Measuring FPS may require administrator privileges. Temperature sensor availability depends on your hardware and drivers. A dash means no recent reading is available.

---

SHA-256 · `RanguCore-v1.4.1-Rust.zip`

```text
f397d623df192bf6dd823bd8b07804cb550871384e8143aa226d1bfc57a21796
```
