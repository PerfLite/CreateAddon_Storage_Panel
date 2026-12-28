<div align="center">

<img src="assets/banner.svg" alt="Info Display" width="100%">

<p>
  <a href="#english">🇬🇧 English</a> ·
  <a href="#русский">🇷🇺 Русский</a>
</p>

<p>
  <img src="https://img.shields.io/github/license/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="license">
  <img src="https://img.shields.io/github/languages/top/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="language">
</p>

<p>
  <a href="https://modrinth.com/mod/create-addon-info-display"><img src="https://img.shields.io/modrinth/dt/create-addon-info-display?logo=modrinth&style=flat-square&color=00AF5C&label=downloads" alt="Modrinth downloads"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/create-addon-info-display"><img src="https://img.shields.io/curseforge/dt/1549708?logo=curseforge&style=flat-square&color=F16436&label=downloads" alt="CurseForge downloads"></a>
</p>

<p>
  <a href="https://modrinth.com/mod/create-addon-info-display"><img src="https://img.shields.io/badge/Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white" alt="Modrinth"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/create-addon-info-display"><img src="https://img.shields.io/badge/CurseForge-F16436?style=for-the-badge&logo=curseforge&logoColor=white" alt="CurseForge"></a>
</p>

</div>

## ⬇️ Download / Скачать

| File / Файл | Description / Описание | Link / Ссылка |
|---|---|---|
| `Create-addon-Info-Display-Neoforge-1.21.1-1.1.1.jar` | Info Display mod for Minecraft `1.21.1` (NeoForge) · Мод Info Display для Minecraft `1.21.1` (NeoForge) | <a href="https://modrinth.com/mod/create-addon-info-display"><img src="https://img.shields.io/badge/Modrinth-00AF5C?style=flat-square&logo=modrinth&logoColor=white" alt="Modrinth"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/create-addon-info-display"><img src="https://img.shields.io/badge/CurseForge-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="CurseForge"></a> |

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
