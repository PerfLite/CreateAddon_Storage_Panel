<div align="center">

<img src="assets/banner.svg" alt="Info Display" width="100%">

<p>
  <a href="#english">🇬🇧 English</a> ·
  <a href="#русский">🇷🇺 Русский</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="release">
  <img src="https://img.shields.io/github/license/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="license">
  <img src="https://img.shields.io/github/languages/top/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="language">
  <img src="https://img.shields.io/github/stars/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="stars">
  <img src="https://img.shields.io/github/downloads/PerfLite/CreateAddon_Storage_Panel/total?style=flat-square" alt="downloads">
</p>

<p>
  <a href="https://modrinth.com/mod/create-addon-info-display"><b>🟢 Modrinth</b></a> ·
  <a href="https://github.com/PerfLite/CreateAddon_Storage_Panel/releases/latest"><b>⬇️ Download / Скачать</b></a> ·
  <a href="https://github.com/PerfLite/CreateAddon_Storage_Panel/releases">📦 All releases / Все релизы</a>
</p>

</div>

## ⬇️ Download / Скачать

| File / Файл | Description / Описание | Link / Ссылка |
|---|---|---|
| `Create-addon-Info-Display-Neoforge-1.21.1-1.1.1.jar` | Info Display mod for Minecraft `1.21.1` (NeoForge) · Мод Info Display для Minecraft `1.21.1` (NeoForge) | [Modrinth](https://modrinth.com/mod/create-addon-info-display) · [GitHub](https://github.com/PerfLite/CreateAddon_Storage_Panel/releases/latest/download/Create-addon-Info-Display-Neoforge-1.21.1-1.1.1.jar) |

> Older versions and changelogs: [Releases](https://github.com/PerfLite/CreateAddon_Storage_Panel/releases) ·
> Старые версии и список изменений: [Релизы](https://github.com/PerfLite/CreateAddon_Storage_Panel/releases)

---

## English

Addon for [Create](https://modrinth.com/mod/create) (Minecraft `1.21.1` / NeoForge) that adds two information display panels: **Storage Panel** (items) and **Fluid Panel** (fluids). Place them on any block face to view real-time storage data directly on the screen.

### Features

- **Storage Panel (brass frame):**
  - Current item count and maximum capacity (respecting stack & slot limits).
  - Fill percentage with color-coded indicator (green → yellow → red).
  - 5-segment progress bar.
  - Supports **Create** (`Item Vault`), **Create: Connected** (`Item Silo`), and **Create: Deco** (`Shipping Containers`).
- **Fluid Panel (copper frame with patina):**
  - Fluid name, current amount, and capacity in `mB`.
  - Fill percentage and 5-segment progress bar.
  - Supports multi-block **Create** `Fluid Tank`.
- **Placement & Utilities:**
  - Walls, floor, ceiling, and underwater (`waterloggable`).
  - Create Wrench support (rotate and pick up).
  - Auto-fitting text and localization (`EN` / `RU`).
  - Extensible via datapack block tags: `vaultdisplay:supported_storages`, `vaultdisplay:supported_tanks`.

### Requirements

| Dependency | Version |
|---|---|
| Minecraft | `1.21.1` |
| NeoForge | `21.1.219+` |
| Create | `6.0.0+` |
| Create: Connected | optional |
| Create: Deco | optional |

### Build

```bash
./gradlew build
```

---

## Русский

Аддон для [Create](https://modrinth.com/mod/create) (Minecraft `1.21.1` / NeoForge), добавляющий две информационные панели: **Storage Panel** (предметы) и **Fluid Panel** (жидкости). Устанавливаются на любую грань блока и показывают состояние хранилища прямо на экране.

### Возможности

- **Storage Panel (латунная рамка):**
  - Текущее количество предметов и максимум (с учётом лимита стака и размера слота).
  - Процент заполнения с цветовой индикацией (зелёный → жёлтый → красный).
  - Прогресс-бар из 5 сегментов.
  - Поддержка **Create** (`Item Vault`), **Create: Connected** (`Item Silo`) и **Create: Deco** (`Shipping Containers`).
- **Fluid Panel (медная рамка с патиной):**
  - Название жидкости, текущий объём и ёмкость в `mB`.
  - Процент заполнения и прогресс-бар из 5 сегментов.
  - Поддержка мультиблочных **Create** `Fluid Tank`.
- **Размещение и удобство:**
  - Стены, пол, потолок и под водой (`waterloggable`).
  - Поддержка гаечного ключа Create (поворот и снятие).
  - Автоматическое масштабирование длинного текста и локализация (`EN` / `RU`).
  - Расширение совместимости через датапак-теги: `vaultdisplay:supported_storages`, `vaultdisplay:supported_tanks`.

### Требования

| Зависимость | Версия |
|---|---|
| Minecraft | `1.21.1` |
| NeoForge | `21.1.219+` |
| Create | `6.0.0+` |
| Create: Connected | опционально |
| Create: Deco | опционально |

### Сборка

```bash
./gradlew build
```

## License / Лицензия

MIT
