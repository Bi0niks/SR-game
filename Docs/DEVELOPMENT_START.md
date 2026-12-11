# ИНСТРУКЦИИ ДЛЯ НАЧАЛА РАЗРАБОТКИ
## Проект: Slavic Roguelite
## Версия: 1.0
## Дата: 10.12.2026

---

## 🎯 ШАГ 1: СОЗДАНИЕ ПРОЕКТА

### 1.1. Создать новый проект в Unity
1. Открыть Unity Hub
2. Нажать "New Project"
3. Выбрать шаблон "Universal 3D" (URP)
4. Версия: 6000.6.6f1
5. Название: "SlavicRoguelite" (без пробелов!)
6. Путь: отдельная папка, например D:\UnityProjects\SlavicRoguelite\
7. Нажать "Create Project"

### 1.2. Настроить Player Settings
Edit → Project Settings → Player → WebGL Tab
Resolution and Presentation:
├── Default Canvas Width: 1280
├── Default Canvas Height: 720
├── Resizable Window: ✅ (включить)
├── Run In Background: ❌ (ОБЯЗАТЕЛЬНО ВЫКЛЮЧИТЬ!)
├── Compression Format: Brotli
└── Decompression Fallback: ✅ (для совместимости)
Publishing Settings:
├── Code Optimization: Size
├── Managed Stripping Level: High
├── Auto Streaming: ❌
└── Scripting Backend: IL2CPP (для релиза)
Other Settings:
├── Color Space: Linear (URP требует)
├── API Compatibility Level: .NET Standard 2.1
└── Allow 'unsafe' Code: ❌


### 1.3. Настроить качество графики
Edit → Project Settings → Quality
WebGL уровень (Medium):
├── Anti Aliasing: Disabled
├── VSync Count: Don't Sync
├── Texture Quality: Full Res
├── Anisotropic Textures: Per Texture
├── Shadows: Hard Only
├── Shadow Resolution: Medium
├── Shadow Distance: 30
├── Pixel Light Count: 4
└── Render Scale: 0.75 (для PS1-эффекта)


### 1.4. Установить Input System
1. Window → Package Manager
2. Найти "Input System"
3. Нажать "Install"
4. Перезагрузка Unity (автоматически)
5. Edit → Project Settings → Player → Other Settings
6. Active Input Handling: Both (для совместимости)

### 1.5. Создать Input Actions Asset
1. Assets → Create → Input Actions
2. Назвать: PlayerInputActions
3. Добавить Action Maps: Player, UI
4. Включить "Generate C# Class"
5. Сохранить

### 1.6. Настроить Physics
Edit → Project Settings → Physics
├── Gravity: (0, -20, 0)
├── Bounce Threshold: 2
├── Sleep Threshold: 0.005
└── Max Angular Velocity: 7
Layers:
├── Layer 6: Player
├── Layer 7: Enemy
├── Layer 8: Environment
├── Layer 9: Loot
├── Layer 10: Projectile
└── Layer 11: Trigger
Tags:
├── Player
├── Enemy
├── Boss
├── Loot
├── Interactable
├── Door
├── Merchant
└── Checkpoint


### 1.7. Создать структуру папок
Assets/
├── _Project/
│ ├── Scripts/
│ │ ├── Core/
│ │ ├── Player/
│ │ ├── Enemy/
│ │ ├── Combat/
│ │ ├── Dungeon/
│ │ ├── Items/
│ │ ├── Meta/
│ │ ├── VFX/
│ │ ├── Audio/
│ │ ├── UI/
│ │ └── Yandex/
│ ├── Prefabs/
│ │ ├── Player/
│ │ ├── Enemy/
│ │ ├── Items/
│ │ ├── UI/
│ │ └── Environment/
│ ├── Scenes/
│ │ ├── Hub/
│ │ ├── Dungeon/
│ │ └── Test/
│ ├── ScriptableObjects/
│ │ ├── Items/
│ │ ├── Enemies/
│ │ └── Upgrades/
│ ├── Art/
│ │ ├── Models/
│ │ ├── Textures/
│ │ ├── Materials/
│ │ ├── Shaders/
│ │ ├── Animations/
│ │ └── UI/
│ ├── Audio/
│ │ ├── Music/
│ │ └── SFX/
│ └── Resources/
├── Plugins/
└── StreamingAssets/

### 1.8. Скопировать документы проекта
В корень проекта (рядом с папкой Assets) скопировать:
- PROJECT_SPECIFICATION.md
- CHARACTER_BIBLE.md
- DIALOGUES.md
- EQUIPMENT_SYSTEM.md
- COMBAT_SYSTEM.md
- .qwen_rules.md
- CHANGELOG.md

### 1.9. Инициализировать Git
В корне проекта:
```bash
git init