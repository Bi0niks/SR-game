# CHANGELOG
## Проект: Slavic Roguelite

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/).

---

## [Unreleased]

### Added
- Этап 1: базовая настройка проекта (Unity 6000.6.6f1, URP, целевая платформа WebGL).
- Инициализация Git, `.gitignore` для Unity.
- Player Settings (WebGL): Resizable Window, Managed Stripping High, .NET Standard 2.1, IL2CPP Code Optimization Size, Active Input Handling Both.
- Quality (WebGL/Mobile): Hard Only shadows, Shadow Distance 30, Pixel Light Count 4; Render Scale 0.75 в Mobile URP Asset.
- Physics: Gravity (0, -20, 0), Max Angular Velocity 7.
- Layers 6–11: Player, Enemy, Environment, Loot, Projectile, Trigger.
- Tags: Enemy, Boss, Loot, Interactable, Door, Merchant, Checkpoint.
- Input Actions asset `PlayerInputActions` (Action Maps: Player, UI; Generate C# Class).
- Структура папок `Assets/_Project/`.
- `Docs/COMBAT_SYSTEM.md` выделен в отдельный файл (ранее был встроен в `EQUIPMENT_SYSTEM.md`).