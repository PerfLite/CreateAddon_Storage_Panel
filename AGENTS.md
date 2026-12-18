# AGENTS.md — Карта файлов проекта

Мод **Vault Display** (`vaultdisplay`) — аддон для Create (Minecraft 1.21.1 / NeoForge), добавляющий панели отображения содержимого хранилищ (`StoragePanel`) и жидкостных резервуаров (`FluidPanel`).

## Корень проекта

- `build.gradle`, `settings.gradle`, `gradle.properties` — конфигурация сборки Gradle / NeoForge.
- `gradlew`, `gradlew.bat`, `gradle/wrapper/` — обёртка Gradle.
- `Mod.md`, `MODRINTH.md`, `README.md` — описание и документация мода.
- `assets/banner.svg` — анимированный SVG-баннер для GitHub README.
- `MINECRAFT_ORIENTATION_GUIDE.md` — памятка по ориентации блоков и рендерингу в Minecraft.
- `Концепт.png` — концепт-арт.

## Исходный код (`src/main/java/com/vaultdisplay/`)

- `VaultDisplayMod.java` — точка входа мода, регистрация шины событий и реестров.
- `ClientSetup.java` — клиентская инициализация и привязка рендереров BlockEntity.
- `block/`
  - `StoragePanelBlock.java` — блок панели отображения предметов.
  - `FluidPanelBlock.java` — блок панели отображения жидкостей.
- `blockentity/`
  - `StoragePanelBlockEntity.java` — логика и синхронизация данных панели предметов.
  - `FluidPanelBlockEntity.java` — логика и синхронизация данных панели жидкостей.
- `registry/`
  - `ModBlocks.java` — регистрация блоков.
  - `ModItems.java` — регистрация предметов (BlockItem).
  - `ModBlockEntities.java` — регистрация типов BlockEntity.
  - `ModCreativeTabs.java` — регистрация вкладки творческого режима.
- `renderer/`
  - `StoragePanelRenderer.java` — рендерер `StoragePanelBlockEntity` (отрисовка иконок/количества предметов).
  - `FluidPanelRenderer.java` — рендерер `FluidPanelBlockEntity` (отрисовка уровня и типа жидкости).

## Ресурсы (`src/main/resources/`)

- `META-INF/neoforge.mods.toml`, `META-INF/MANIFEST.MF` — метаданные мода NeoForge.
- `logo.png` — иконка мода.
- `assets/vaultdisplay/`
  - `blockstates/` — `storage_panel.json`, `fluid_panel.json`, `BLOCKSTATES_GUIDE.txt`.
  - `models/block/` — `storage_panel.json`, `fluid_panel.json`.
  - `models/item/` — `storage_panel.json`, `fluid_panel.json`.
  - `textures/block/` — `storage_panel_front.png`, `storage_panel_back.png`, `storage_panel_side.png`, `fluid_panel_front.png`, `fluid_panel_back.png`, `fluid_panel_side.png`.
  - `textures/item/` — `storage_panel.png`, `fliud_panel.png`.
  - `lang/` — `en_us.json`, `ru_ru.json`.
- `data/`
  - `vaultdisplay/loot_table/blocks/` — `storage_panel.json`, `fluid_panel.json`.
  - `vaultdisplay/recipe/` — `storage_panel.json`, `fluid_panel.json`.
  - `vaultdisplay/tags/block/supported_storages.json`, `vaultdisplay/tags/block/supported_tanks.json` — датапак-теги поддерживаемых хранилищ и баков.
  - `vaultdisplay/tags/blocks/mineable/pickaxe.json` и `minecraft/tags/blocks/mineable/pickaxe.json` — теги добычи киркой.

## Справочные и служебные каталоги

- `Create-mc1.21.1-dev/` — исходники Create 1.21.1 для справки (не часть сборки мода).
- `libraries/`, `versions/`, `runs/`, `logs/`, `build/` — зависимости, серверные jar, тестовые запуски, логи и артефакты сборки.
