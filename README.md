<div align="center">

<img src="assets/banner.svg" alt="Info Display" width="100%">

<p>
  <img src="https://img.shields.io/github/v/release/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="release">
  <img src="https://img.shields.io/github/license/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="license">
  <img src="https://img.shields.io/github/languages/top/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="language">
  <img src="https://img.shields.io/github/stars/PerfLite/CreateAddon_Storage_Panel?style=flat-square" alt="stars">
  <img src="https://img.shields.io/github/downloads/PerfLite/CreateAddon_Storage_Panel/total?style=flat-square" alt="downloads">
</p>

<p>
  <a href="https://github.com/PerfLite/CreateAddon_Storage_Panel/releases/latest"><b>⬇️ Скачать</b></a> ·
  <a href="https://github.com/PerfLite/CreateAddon_Storage_Panel/releases">📦 Все релизы</a>
</p>

</div>

---

Аддон для [Create](https://modrinth.com/mod/create) (Minecraft `1.21.1` / NeoForge), добавляющий две информационные панели: **Storage Panel** (предметы) и **Fluid Panel** (жидкости). Устанавливаются на любую грань блока и показывают состояние хранилища прямо на экране.

## Возможности

- **Storage Panel (латунная рамка):**
  - Текущее количество предметов и максимум (с учётом лимита стака и размера слота).
  - Процент заполнения с цветовой индикацией (зелёный → жёлтый → красный).
  - Прогресс-бар из 5 сегментов.
  - Поддержка **Create** (`Item Vault`), **Create: Connected** (`Item Silo`) и **Create: Deco** (`Shipping Containers`).
- **Fluid Panel (медная рамка с патиной):**
  - Название жидкости.
  - Текущий объём и ёмкость в `mB`.
  - Процент заполнения и прогресс-бар из 5 сегментов.
  - Поддержка мультиблочных **Create** `Fluid Tank`.
- **Размещение и удобство:**
  - Стены, пол, потолок и под водой (`waterloggable`).
  - Поддержка гаечного ключа Create (поворот и снятие).
  - Автоматическое масштабирование длинного текста и локализация (`EN` / `RU`).
  - Расширение совместимости через датапак-теги:
    - `vaultdisplay:supported_storages`
    - `vaultdisplay:supported_tanks`

## Требования

| Зависимость | Версия |
|---|---|
| Minecraft | `1.21.1` |
| NeoForge | `21.1.219+` |
| Create | `6.0.0+` |
| Create: Connected | опционально |
| Create: Deco | опционально |

## Сборка

```bash
./gradlew build
```

Готовый `.jar` появится в `build/libs/`.

## Лицензия

MIT — см. [MODRINTH.md](MODRINTH.md) и метаданные мода.
