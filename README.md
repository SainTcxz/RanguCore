# RanguCore

**[Скачать RanguCore 1.4.1 · Download for Windows x64 (ZIP)](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-v1.4.1-Rust.zip)**

**[Русский](#русский) · [English](#english)**

## Русский

**RanguCore 1.4.1 · Windows x64 · Rust**

Теперь можно видеть фактический FPS каждого клиента Roblox, настраивать расположение окон мышью и автоматически ограничивать нагрузку фоновых клиентов.

### 📊 Мониторинг производительности

- Встроенный PresentMon измеряет FPS каждого клиента Roblox. Выбирать CSV-файлы вручную больше не нужно.
- RanguCore автоматически ищет доступные датчики температуры процессора и видеокарты. Улучшена поддержка NVIDIA и Libre Hardware Monitor.
- Если Windows не разрешает сбор данных, программа подскажет, каких разрешений не хватает.

### ⚡ Оптимизация

- В умном режиме CPU стало проще распределять ресурсы между фоновыми клиентами.
- Автооптимизация ограничивает нагрузку фоновых окон при высокой загрузке процессора и возвращает обычные лимиты, когда нагрузка снижается.
- Экономичный режим реже обновляет статистику. При сворачивании в трей фоновые измерения приостанавливаются.
- На вкладке «Обзор» появился компактный режим мониторинга.

### 👤 Аккаунты

- Программа лучше распознаёт аккаунты Roblox, запоминает их и показывает аватары в списке.
- Видно название текущей игры и время в игре за сегодня, последние 7 и 30 дней.
- Для каждого аккаунта можно задать отдельные лимиты CPU и оперативной памяти.

### 🖥️ Управление окнами

- В визуальном редакторе раскладок можно перемещать окна и менять их размер мышью или вводить точные координаты.
- Улучшена работа с несколькими мониторами. Позиции окон можно закреплять за аккаунтами.
- Сохранённые раскладки можно применять быстрыми кнопками.
- Список открытых окон теперь находится только на вкладке **«Запуск»**.

### ⚙️ Настройки

- Включайте автозапуск вместе с Windows и запуск в системном трее.
- Меняйте порядок вкладок и скрывайте ненужные.
- Проверяйте наличие обновлений и просматривайте журнал событий и ошибок.
- Импортируйте и экспортируйте настройки, создавайте резервные копии конфигурации.

### 🔔 Уведомления

Отдельно включайте уведомления о запуске и закрытии клиента Roblox, отключении от игры, зависании клиента и высокой нагрузке на процессор.

### 🎨 Интерфейс

Переработали настройки производительности, убрали повторяющиеся элементы управления и сгруппировали связанные параметры. Добавили пояснения к сложным настройкам и улучшили русскую и английскую локализации.

### 📦 Как обновиться

1. Полностью закройте RanguCore через меню в системном трее.
2. Распакуйте `RanguCore-v1.4.1-Rust.zip` и замените старые файлы в папке программы.
3. Запустите `RanguCore.exe`. Прежние настройки загрузятся автоматически.

> **Важно.** Для измерения FPS могут понадобиться права администратора. Доступность температурных датчиков зависит от оборудования и драйверов. Основные функции работают без дополнительных утилит.

---

## English

**RanguCore 1.4.1 · Windows x64 · Rust**

See the actual frame rate of each Roblox client, arrange windows with your mouse, and automatically limit background CPU usage.

### 📊 Performance monitoring

- Built-in PresentMon measures FPS for each Roblox client. You no longer need to select CSV files manually.
- RanguCore automatically detects available CPU and GPU temperature sensors. NVIDIA and Libre Hardware Monitor support has improved.
- If Windows blocks monitoring, the app explains which permissions are missing.

### ⚡ Optimization

- The redesigned smart CPU mode makes it easier to share resources across background clients.
- Automatic optimization limits background CPU usage under heavy load and restores the usual limits when usage drops.
- Eco mode refreshes statistics less often. Background measurements pause when you minimize RanguCore to the system tray.
- The Overview tab now offers a compact monitoring mode.

### 👤 Accounts

- RanguCore recognizes Roblox accounts more reliably, remembers them, and displays their avatars in the account list.
- View the current game title and playtime for today, the last 7 days, and the last 30 days.
- Set individual CPU and memory limits for each account.

### 🖥️ Window management

- Move and resize windows with your mouse in the visual layout editor or enter exact coordinates.
- Multi-monitor support has improved. You can assign window positions to specific accounts.
- Apply saved layouts with quick-access buttons.
- The list of open windows now appears only on the **Launch** tab.

### ⚙️ Settings

- Start RanguCore with Windows or launch it in the system tray.
- Reorder tabs and hide the ones you do not use.
- Check for updates and review the event and error log.
- Import, export, and back up your settings.

### 🔔 Notifications

Choose separately whether to receive alerts when a Roblox client starts, closes, disconnects from a game, or stops responding, and when CPU usage is high.

### 🎨 Interface

We redesigned the performance settings, removed duplicate controls, and grouped related options. We also added explanations for advanced settings and improved the English and Russian translations.

### 📦 How to update

1. Exit RanguCore completely from the system tray menu.
2. Extract `RanguCore-v1.4.1-Rust.zip` and replace the old files in the application folder.
3. Run `RanguCore.exe`. Your existing settings will load automatically.

> **Important.** FPS monitoring may require administrator privileges. Temperature sensor availability depends on your hardware and drivers. Core features work without additional utilities.

---

SHA-256 · `RanguCore-v1.4.1-Rust.zip`

```text
f397d623df192bf6dd823bd8b07804cb550871384e8143aa226d1bfc57a21796
```
