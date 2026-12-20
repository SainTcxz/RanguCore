# RanguCore

**[English](#english) · [Русский](#русский)**

## English

**RanguCore** lets you manage multiple Roblox clients on 64-bit Windows. Monitor system resources, switch between Roblox windows, and track playtime from a single dashboard.

**[Download 1.1 · RAR](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.1.rar)** · **[Download 1.2 for Windows · Rust · ZIP](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-v1.2-Rust.zip)**

### Key features

- Monitor CPU, GPU, and memory usage.
- Limit CPU usage for Roblox clients running in the background.
- Arrange windows automatically and save custom layouts.
- Track playtime for each recognized account.
- Switch between windows, minimize them, and restore them with keyboard shortcuts.
- Customize colors and other visual settings, then save and share your themes.

### Version comparison

**RanguCore 1.1** is the original C# version with a WPF interface. **RanguCore 1.2** is the newer version, rewritten in Rust. It lets you customize keyboard shortcuts and share a CPU budget across background clients. The **Appearance** section now has a dedicated card for choosing what happens when you close the window.

| Feature | 1.1 · Basic (WPF) | 1.2 · Rust |
| --- | --- | --- |
| Language | C# | Rust |
| Interface | WPF | egui with OpenGL rendering |
| Requirements | Windows 10/11 x64, .NET Framework 4.8 | Windows x64 with OpenGL support. No .NET or Rust installation required |
| Background CPU usage | Preset limits of 5%, 15%, or 35% per client | Adjustable delay, separate limit for minimized windows, and a shared CPU budget across clients |
| Keyboard shortcuts | Preset window controls | Customizable local shortcuts and optional global commands |
| System tray | View the client count, minimize windows, and restore them | View the client count, minimize windows, and restore them |
| Themes | RC6 themes, gradients, effects, and photo backgrounds | Import RC6 themes and save Rust edition themes as JSON |

### Which version should I choose?

🔵 **[1.1 · Basic](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.1.rar)** is the earlier version. It remains a practical choice for everyday Roblox window management.

🟣 **[1.2 · Rust](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-v1.2-Rust.zip)** is the newer version. Choose it for customizable shortcuts and more control over CPU limits.

### Getting started

1. If RanguCore is already running, exit it from the system tray menu.
2. Extract the archive you downloaded into a separate folder.
3. Run `RanguCore.exe`. For detailed instructions, open `README.txt` in the same folder.

Both archives include the executable and source code. The instructions bundled with version 1.1 still refer to the old version number, 6.1. The app displays v1.1.

<details>
<summary>SHA-256 checksums</summary>

```text
536ffc3138adbf30b45f20d6db2608dee5183544a7b78bd07052edfc84b9d220  RanguCore-1.1.rar
80c31771959db96bb3dd9a0de048fa41845c092f27f4d58a1d6bdaf5aec89e3f  RanguCore-v1.2-Rust.zip
```
</details>

---

## Русский

**RanguCore** — программа для управления несколькими клиентами Roblox в Windows x64. В одном окне можно следить за нагрузкой на компьютер, переключаться между окнами Roblox и отслеживать игровое время.

**[Скачать 1.1 · RAR](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.1.rar)** · **[Скачать 1.2 на Rust · ZIP](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-v1.2-Rust.zip)**

### Основные возможности

- Отслеживайте загрузку процессора и видеокарты, а также расход оперативной памяти.
- Ограничивайте нагрузку на процессор для фоновых клиентов Roblox.
- Автоматически размещайте окна на экране и сохраняйте свои раскладки.
- Просматривайте статистику игрового времени для каждого распознанного аккаунта.
- Переключайте, сворачивайте и восстанавливайте окна горячими клавишами.
- Настраивайте цвета и оформление интерфейса, сохраняйте темы и делитесь ими.

### Чем отличаются версии

**RanguCore 1.1** — базовая версия на C# с интерфейсом WPF. **RanguCore 1.2** — более новая версия, переписанная на Rust. В ней можно назначать горячие клавиши и гибко распределять нагрузку между окнами. В разделе «Оформление» действие при закрытии окна теперь выбирается в отдельной карточке.

| Характеристика | 1.1 · Базовая (WPF) | 1.2 · Rust |
| --- | --- | --- |
| Язык разработки | C# | Rust |
| Интерфейс | WPF | egui с отрисовкой через OpenGL |
| Требования | Windows 10/11 x64, .NET Framework 4.8 | Windows x64, поддержка OpenGL. Устанавливать .NET и Rust не нужно |
| Нагрузка на процессор в фоне | Готовые лимиты 5, 15 или 35% для каждого клиента | Настраиваемая задержка, отдельный лимит для свёрнутых окон и распределение общего лимита между клиентами |
| Горячие клавиши | Готовые сочетания для управления окнами | Настраиваемые локальные сочетания и отдельно включаемые глобальные команды |
| Системный трей | Счётчик клиентов, сворачивание и восстановление окон | Счётчик клиентов, сворачивание и восстановление окон |
| Темы оформления | Темы RC6, градиенты, эффекты и фотофоны | Импорт тем RC6 и собственные темы Rust в формате JSON |

### Какую версию выбрать?

🔵 **[1.1 · Базовая](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-1.1.rar)** — более ранняя версия. Она по-прежнему подходит для повседневного управления окнами Roblox.

🟣 **[1.2 · Rust](https://github.com/SainTcxz/RanguCore/raw/refs/heads/main/RanguCore-v1.2-Rust.zip)** — более новая версия с настраиваемыми горячими клавишами и гибкими лимитами процессора.

### Запуск

1. Если RanguCore уже работает, завершите его через меню в трее.
2. Распакуйте выбранный архив в отдельную папку.
3. Откройте `RanguCore.exe`. Подробная инструкция находится в `README.txt` рядом с программой.

Оба архива содержат готовую программу и исходный код. В инструкции внутри архива 1.1 сохранилось старое обозначение 6.1. В интерфейсе программы указано v1.1.

<details>
<summary>Контрольные суммы SHA-256</summary>

```text
536ffc3138adbf30b45f20d6db2608dee5183544a7b78bd07052edfc84b9d220  RanguCore-1.1.rar
80c31771959db96bb3dd9a0de048fa41845c092f27f4d58a1d6bdaf5aec89e3f  RanguCore-v1.2-Rust.zip
```
</details>
