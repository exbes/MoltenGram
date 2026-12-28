# MaterialGlass: стабилизация и оптимизация `canary-fix`

[![Branch](https://img.shields.io/badge/branch-canary--fix-6750A4)](https://github.com/exbes/MoltenGram/tree/canary-fix)
[![Commit](https://img.shields.io/badge/commit-4a31b8d-2CA5E0)](https://github.com/exbes/MoltenGram/commit/4a31b8d)
[![Tests](https://img.shields.io/badge/pytest-28%20passed-2E7D32)](tests/test_material_glass_hosts.py)
[![Kotlin](https://img.shields.io/badge/Kotlin%20type--check-0%20errors-7E57C2)](TMessagesProj/src/main/kotlin/app/exteraless/glass)

Этот форк содержит исправления и оптимизацию экспериментальной интеграции **MaterialGlass (Compose `:materialglass`)** в классический View-UI MoltenGram. Ветка основана на свежем upstream `canary` (`b3b391f`) и содержит один коммит с изменениями — `4a31b8d`.

- **Репозиторий:** <https://github.com/exbes/MoltenGram>
- **Ветка с фиксами:** [`canary-fix`](https://github.com/exbes/MoltenGram/tree/canary-fix)
- **Дифф к upstream:** [`5e86c6d...4a31b8d`](https://github.com/exbes/MoltenGram/compare/5e86c6d...4a31b8d)
- **Лицензия:** GPL-3.0 (как у upstream)

---

## Ветки репозитория

| Ветка | Что внутри |
| --- | --- |
| `main` | Bootstrap-коммит с workflow импорта upstream |
| `canary` | Зеркало upstream `canary` (`b3b391f`) без `.github/workflows` |
| `canary-fix` | `canary` + коммит `4a31b8d` с исправлениями MaterialGlass |

> В ветке `canary` и `canary-fix` на GitHub отсутствует `.github/workflows`: серверный `GITHUB_TOKEN` не может пушить workflow-файлы. Для локальной сборки это не мешает; при необходимости workflow можно вернуть отдельным коммитом с токеном, у которого есть scope `workflow`.

---

## С чем пришла интеграция

MaterialGlass — это Compose-библиотека `:materialglass`, встроенная в классический Java/View-UI Telegram через 16 хостов `MaterialGlass*Host.kt`. Библиотека отлично работает в изолированном Compose-экране (`MaterialGlassShowcaseActivity`), но при точечном встраивании в существующий UI проявились системные проблемы:

- **Пропадающие контролы.** Inline-хосты (switch, checkbox, radio, кнопки, слайдеры, segmented, поиск) скрывали нативный View сразу, ещё до того как Compose-хост реально прикрепился и отрисовался. При переиспользовании ячейки, отсоединении или сбое композиции контрол просто исчезал.
- **Дорогой захват фона.** `GlassCapturedBackdrop` вызывал `captureBackdropRegionBitmap()` в `drawBehind`, который на каждый кадр рисовал всё дерево `root.draw(canvas)` в программный `ARGB_8888`-битмап и обходил дерево в поисках `WebView`. Несколько стеклянных элементов — несколько таких захватов на кадр: лаги, память, риск ANR.
- **Хрупкий жизненный цикл.** Ручной `measure/layout`, запись `LifecycleOwner` в `rootView` чужих окон, `post`-колбэки без отмены, отсутствие идемпотентного `dispose`, колбэки после уничтожения хоста, `RenderNode`/Composition, переживающие detachment.
- **Несогласованные настройки.** Миграции читали старые значения из `SharedPreferences` до `commit()`, принудительно включали поверхности и перезаписывали явный выбор пользователя; `glassOn=false` не синхронизировал `glassMessages`; слайдер rim перезаписывал нативный `glassRim`; гонка в `MonetHelper.setCustomSeedColor()`.
- **Мелкие рассинхроны.** `ButtonWithCounterView` не обновлял Compose-кнопку при смене sublabel/neutral; `InlineGlass` не был защищён на API < 33.

---

## Что изменено

### 1. Inline-хосты: fallback и жизненный цикл

Файлы: `MaterialGlassSwitchHost.kt`, `MaterialGlassCheckboxHost.kt`, `MaterialGlassRadioHost.kt`, `MaterialGlassButtonHost.kt`, `MaterialGlassSliderHost.kt`, `MaterialGlassSegmentedHost.kt`, `MaterialGlassSearchHost.kt`.

- Нативный контрол скрывается **только после** того как Compose-хост реально готов: прикреплён, видим, ненулевого размера, `ComposeView` прикреплён, композиция завершена (`SideEffect` + `DisposableEffect`).
- Пока Compose не готов — виден старый контрол, а Compose-обёртка остаётся `INVISIBLE` (измеряется и композится в фоне).
- При выключенном MaterialGlass, `visible=false`, ошибке `ensureComposeOwners`, detach или dispose — нативный контрол возвращается (`VISIBLE`), хост скрывается (`GONE`).
- `ComposeView` создаётся лениво после прикрепления к окну; состояние хранится в теге/`WeakHashMap`, без глобальных утечек; `post`-колбэки отменяются.
- Сохранены все публичные `@JvmStatic`-сигнатуры для Java-вызовов; `syncChecked`/`syncEnabled`/`syncSelected` безопасно работают без хоста.
- Встроены новые upstream-цвета Material 3 для Switch/Checkbox/Radio/Slider.

### 2. Плавающие поверхности: Surface, FAB, Tabs, Header, Chips, Media, Snackbar

Файлы: `MaterialGlassSurfaceHost.kt`, `MaterialGlassFabHost.kt`, `MaterialGlassTabsHost.kt`, `MaterialGlassHeaderButtonHost.kt`, `MaterialGlassFilterChipsHost.kt`, `MaterialGlassMediaControlsHost.kt`, `MaterialGlassSnackbarHost.kt`.

- **Surface (диалоги/шторки/попапы):** идемпотентный `detach/dispose`, отмена `Handler`/`View.post`-колбэков и layout/attach-листенеров, `DisposeOnViewTreeLifecycleDestroyed`, проверка attached/window token/owners до создания `ComposeView`, уведомление `false` при неудаче (вызывающий остаётся на legacy-фоне). Исправлен fallback: если корень фона стал доступен позже, поверхность переключается с `InlineGlass` на captured glass. Сохранены upstream-изменения sizing/popup.
- **FAB:** строгий `isRendered()`, колбэк готовности не чаще одного раза, отмена pending runnable при detach/dispose, защита от кликов после dispose, вынос scrim-анимации в отдельный draw-слой, коалесценция soft-инвалидаций.
- **Tabs:** полный `dispose` с удалением слушателей/колбэков/`ImageReceiver`, no-op после dispose для всех мутаторов, исправлены гонки ready/relayout, троттлинг инвалидаций. Сохранены expressive-инсеты, speed-dial scrim и новые размеры upstream.
- **Header buttons:** строгий `isAttached()`, отложенный reorder (не мутируем детей `ActionBar` из `onLayout`), `DisposeOnViewTreeLifecycleDestroyed`, переиспользование scratch-списка. Сохранены live header pills upstream.
- **Filter chips:** состояние в теге `ComposeView` (без статической карты), нативный `RecyclerView` скрывается только после готовности Compose и возвращается при fallback/detach, отмена pending size update, троттлинг инвалидаций, сохранение backdrop root при detach/reattach.
- **Media controls:** guard'ы равенства перед записью Compose-состояния (меньше рекомпозиций в горячих путях), прогресс читается в фазе draw (перерисовывается только кольцо), стабильные `remember`-модификаторы/лямбды, защита long-press при detach, пропуск инвалидаций на отсоединённом View.
- **Snackbar:** терминальный `detached`, идемпотентный `detach()` с удалением view, no-op после dispose, защита гостевых колбэков, стабильный backdrop-модификатор.

### 3. Производительность захвата фона

Файл: `MaterialGlassTheme.kt`.

| Параметр | Значение |
| --- | --- |
| Минимальный интервал между захватами | `100 мс` |
| TTL кэша снимка | `120 мс` |
| TTL кэша проверки дерева на `WebView` | `300 мс` |
| Кэш проверки для cross-window Surface | `500 мс` |

- Введён `GlassBackdropCapture` с эпохами инвалидации (глобальная + по хосту).
- Захват идёт только по необходимости: первый кадр, смена темы/конфига/размера/смещения, устаревание кэша или инвалидация; в остальное время рисуется кэшированный `ImageBitmap`.
- Серия инвалидаций коалесцируется в один отложенный redraw на границе окна троттлинга; **финальный кадр после скролла/анимации больше не теряется** (`pendingCaptureOnRedraw`).
- Переиспользуются массивы координат, битмапы и `ImageBitmap`; убраны аллокации в `drawBehind`; проверка `hasWindowBoundContent()` не обходит дерево каждый кадр.
- `Capture` не выполняется для отсоединённых/невидимых/нулевых view; `GlassCaptureGuard` и `try/finally` гарантируют баланс при любых исключениях.
- В `GlassSurfaceHost` кросс-оконный захват также троттлится, кэширует eligibility и переиспользует битмапы.

### 4. Настройки и миграции

Файлы: `LiquidGlassConfig.java`, `LiquidGlassSettingsActivity.java`, `MonetHelper.java`.

- Миграции `LiquidGlassConfig` используют эффективные значения, а не устаревшие чтения `SharedPreferences` до `commit()`.
- Автовключение стандартного набора поверхностей происходит только если пользователь их ещё не настраивал (`contains` вместо `getBoolean`); явный выбор, включая «всё выключено», сохраняется.
- `glassBlur=0` больше не перезаписывается при миграции; `glassFolders` не перетирается, если ключ уже есть; `glassClarity` при миграции — `40` в соответствии с дефолтом.
- Включение MaterialGlass Compose — один `commit/reload/notify` вместо 9 тяжёлых перезагрузок темы (`setMaterialGlassComposeEnabled`).
- `glassRim` и `materialGlassRim` независимы: слайдер Compose больше не затирает нативное значение.
- `glassOn=false` синхронизирует и `MG_glassMessages`, и `AppearanceConfig.glassMessages`; `setAllGlassEnabled`/`applyPresetDefaults`/`resetGlass` также синхронизируют оба хранилища.
- `MonetHelper.getCustomSeedColor()/setCustomSeedColor()` синхронизированы, запись в prefs идёт до публикации кэша; одноразовый сброс seed оставлен как задумано разработчиком.

### 5. Прочие исправления

- `ButtonWithCounterView`: вызов `syncMaterialGlassButton()` в `setNeutral()` и `setSubText()` (включая завершение анимации скрытия sublabel) — Compose-кнопка больше не показывает старый sublabel/цвет.
- `InlineGlass` (`:materialglass`): flat-tint fallback на API < 33 (раньше `RuntimeShader` мог упасть на старых устройствах).
- `MaterialGlassShowcaseActivity` не менялась и проходит проверку компилятором.

---

## Проверка

```bash
py -3.11 -m pytest tests/test_material_glass_hosts.py -q
# 28 passed
```

Новые тесты — `tests/test_material_glass_hosts.py` — статические проверки исходников без устройства и Android SDK:

- inline-хосты не скрывают нативный контрол без readiness-проверки и умеют его возвращать;
- захват фона в `MaterialGlassTheme.kt` реально ограничен по времени/кэшу;
- Surface/Header/FAB/Tabs/Media корректно отменяют колбэки и освобождают ресурсы;
- сохранены публичные Java-facing сигнатуры 14 хостов.

Дополнительно все изменённые Kotlin-файлы прошли **полную проверку компилятором** (не только синтаксис): Kotlin 2.2.21 + Compose compiler plugin, Compose 1.12, Material3 1.5, `android.jar` API 37, минимальные стабы для проектных классов.

- 16 хостов в `TMessagesProj/src/main/kotlin/app/exteraless/glass/` — **0 ошибок** (включая `MaterialGlassShowcaseActivity.kt`).
- 34 файла модуля `TMessagesProj_Modules/materialglass` — **0 ошибок**.

> APK локально не собирался и на устройстве изменения не проверялись — сборка и runtime-проверка остаются за разработчиком.

---

## Как собрать и проверить

Требования из корневого `README.md`:

- JDK 21
- Android SDK (`compileSdk 37`), NDK `29.0.14206865`, CMake `3.31.6`
- Python 3.11 для Chaquopy
- `local.properties` с `sdk.dir`, `TELEGRAM_APP_ID`, `TELEGRAM_APP_HASH`

```bash
git clone https://github.com/exbes/MoltenGram.git
cd MoltenGram
git checkout canary-fix
git submodule update --init --recursive --depth=1

# local.properties
# sdk.dir=/path/to/Android/Sdk
# TELEGRAM_APP_ID=123456
# TELEGRAM_APP_HASH=your_app_hash

./gradlew :TMessagesProj:assembleDebug
# или staging-сборка, как в canary CI:
NATIVE_TARGET=arm64-v8a ./gradlew TMessagesProj:assembleStaging -PSTAGING_CODENAME=Cinnamon -PSTAGING_CHANNEL=Canary
```

### Ручная проверка MaterialGlass (Android 14+)

1. Настройки → внешний вид → **Liquid Glass** → включить **Material Glass (Compose)** (и при необходимости отдельные поверхности).
2. Проверить переключатели, чекбоксы, радио, кнопки, слайдеры, поиск, segmented-контролы в списках и настройках — контролы не должны пропадать и должны корректно переиспользоваться при скролле.
3. Проверить FAB, нижние табы, шапку, чипы папок, мини-плеер, диалоги/шторки/попапы, snackbar.
4. Выключить Material Glass на ходу — весь UI должен вернуться к нативным контролам без зависших/пустых мест.
5. Светлая/тёмная тема, смена Monet-палитры, RTL, увеличенный шрифт, поворот, свайп-назад.
6. API < 34 / без GPU-шейдера — должен работать обычный fallback.

---

## Что осталось (не входит в коммит)

- Слайдеры в `LiquidGlassSettingsActivity` всё ещё вызывают тяжёлый `notifyChanged()` на каждый шаг перетаскивания (нужен debounce/commit по отпусканию).
- У медиа-контроллеров нет явного `dispose()`; скрытые Compose-анимации мини-плеера могут продолжать крутиться.
- Часть старых статических тестов репозитория устарела относительно текущего `canary` (не связано с этим коммитом).
- Полная архитектурная переделка MaterialGlass (единый overlay-хост на окно + нативные inline-контролы) — задача для отдельной итерации.

---

## Благодарности

- [AltSquad / MoltenGram](https://github.com/AltSquad/MoltenGram) — upstream-проект
- [dev.supergooey/materialglass](https://github.com/dev-supergooey) — Compose-библиотека MaterialGlass (MIT)
- Telegram for Android, NagramX, exteraless, exteraGram — основа проекта
