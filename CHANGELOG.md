# Changelog

Все заметные изменения проекта. Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версионирование — [Semantic Versioning](https://semver.org/lang/ru/).

## [1.3.15] - 2026-12-15

### Изменено

- Исправлен drag-and-drop файлов и изображений в чат: добавлен
  `.disable_drag_drop_handler()` в цепочке `WebviewWindowBuilder`, чтобы Tauri
  не перехватывал HTML5 drop.
- Встроенное расширение обновлено до **2.5.2**: полнота истории и badge на
  Gemini, инициализация ChatGPT/Claude, lifecycle виджета Gemini. Разрешения
  не менялись.

## [1.3.14] - 2026-12-13

### Изменено

- Встроенное расширение обновлено до **2.5.1**: quota-aware
  storage, обязательный конверт fullHistory, lifecycle виджета,
  индекс архивов, общие retry/stream-хелперы. Новых пользовательских
  возможностей нет.
- `pake-main-world.json` генерируется из registry расширения;
  PDF-хелпер в DeepSeek-бандле проверяется по символу.

Разрешения манифеста и desktop shell не менялись.

## [1.3.13] - 2026-12-12

### Изменено

- Встроенное расширение обновлено до **2.5.0**: TXT-роли
  `USER:`/`ASSISTANT:` на всех 8 платформах, каталог моделей P1–P3
  (144 → 121), live-фиксы AI Studio, DeepSeek, Qwen, Gemini, Claude и
  Perplexity, clean-core Phase 6.
- `build-pake-bundle.js` переведён на раскладку `core/<platform>/`;
  порядок MAIN-world модулей соответствует `core/platforms/registry.json`.
- Синхронизация расширения удаляет stale-файлы прошлых раскладок.

Разрешения манифеста и desktop shell не менялись.

## [1.3.12] - 2026-12-10

### Изменено

- Встроенное расширение обновлено до **2.4.7**: кэш scroll-контейнера Gemini,
  тихий старт Service Worker (диагностика только под `aiCmDebug`) и
  тестовый слой direct-import для адаптеров. Разрешения манифеста, ключи
  хранилища и проводные события не менялись; desktop shell без изменений.

## [1.3.11] - 2026-12-09

### Исправлено

- Окно «Обновление не установлено» больше не перезаписывается стартовой
  проверкой через 20 секунд: при обнаружении незавершённой установки
  автоматическая проверка в этом запуске пропускается, повтор — по кнопке
  «Проверить снова».

## [1.3.10] - 2026-12-09

### Исправлено

- Если установка обновления была отменена (UAC) или прервана (например,
  нехватка места), при следующем запуске показывается окно «Обновление не
  установлено» с повторной проверкой и ручной загрузкой. Раньше окно
  обновления просто исчезало, и пользователь не знал, что версия не
  изменилась.

## [1.3.9] - 2026-12-06

### Изменено

- Встроенное расширение обновлено до **2.4.6**: диагностическая метрика
  `applyMs` для Qwen (payload → history emit, только под `aiCmDebug`),
  восстановленная evidence P1 Qwen/Firefox и dev-зависимости. Runtime-
  поведение расширения и desktop shell не менялись.

## [1.3.8] - 2026-12-06

### Исправлено

- Закрытие главного окна теперь завершает приложение, даже если окно
  обновления уже создавалось. Ранее скрытое updater-окно удерживало
  процесс, и повторный запуск через single-instance не показывал окно.
- Если главное окно отсутствует, single-instance восстанавливает его
  (`focus_main` → `create_main_window(..., true)`).
- Release workflow: `workflow_dispatch` для существующего тега обновляет
  assets, а не пытается создать релиз заново (`$LASTEXITCODE` вместо
  проверки вывода `gh release view`).

## [1.3.7] - 2026-12-06

### Исправлено

- Release notes в `latest.json` больше не начинаются со строки даты из
  заголовка CHANGELOG: генератор пропускает `## [версия] - дата` и берёт
  только тело раздела.
- Документация updater: отмена UAC оставляет текущую версию и требует
  ручного запуска приложения; beta-канал требует отдельной поддержки
  prerelease в `check-version-sync`.

## [1.3.6] - 2026-12-06

### Миграция

- Первый релиз с auto-update. Пользователям Pake-сборки 1.3.5 нужно один раз
  установить MSI 1.3.6 вручную; профиль WebView2, вход и настройки сохраняются.
  Дальнейшие обновления приложение предлагает само.

### Добавлено

- Free-mode auto-update: проверка GitHub Releases по HTTPS, окно с release
  notes, согласие пользователя, прогресс, passive MSI, UAC, ручной fallback
  и SHA-256. Подпись minisign проверяется до установки; есть каналы
  stable/beta, rollout и kill-switch. Контракт — `docs/UPDATER.md`.
- Ручная проверка обновлений: кнопка «⟳ Обновления приложения» в настройках,
  `Ctrl+Alt+U` и кнопка в окне обновления.

### Изменено

- Оболочка приложения переведена с Pake CLI на собственный минимальный
  Tauri 2.12.7 shell (`src-tauri/`). Инжектируемый бандл расширения не
  переписывался; профиль WebView2, downloads, popups, hotkeys, single instance
  и window state сохранены (Pake — референс поведения).
- Инъекция бандла теперь выполняется на `document_start`
  (`initialization_script`), а не после `DOMContentLoaded`-обёртки Pake.

### Безопасность

- Updater-окно — локальная страница с отдельной capability; удалённая страница
  не имеет доступа к updater-командам (ACL: `Command ... not allowed by ACL`).
- Production-конфиг требует HTTPS и production minisign pubkey; релизный CI
  падает без ключа.

### Ограничения

- Нет Authenticode: Windows показывает «Неизвестный издатель»/SmartScreen.
  Это принятое ограничение free-mode, а не publisher trust.
- Полный UAC-сценарий (установка/отмена) проверяется вручную на Windows 10/11.

## [1.3.5] - 2026-12-04

Обновлён встроенный AI Context Monitor (**2.4.4 → 2.4.5**): внутренняя
централизация (Qwen-runtime вынесен в отдельный модуль, каталоги событий и
ключей storage), тесты и упаковка. Пользовательских изменений поведения нет.

### Изменено

- Встроенное расширение синхронизировано до 2.4.5; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.5`.

### Проверки

- `node scripts/check-version-sync.mjs` — OK.
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — OK.

## [1.3.4] - 2026-12-02

Обновлён встроенный AI Context Monitor (**2.4.3 → 2.4.4**): ускорение Qwen
(P1/P1b), исправление полноты истории Qwen (ложный `[LOW CONFIDENCE]` на
больших чатах) и узкий Claude paste-queue fallback.

### Изменено

- Встроенное расширение синхронизировано до 2.4.4; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.4`.

### Проверки

- `node scripts/check-version-sync.mjs` — OK.
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — OK.

## [1.3.3] - 2026-12-02

Обновлён встроенный AI Context Monitor (**2.4.2 → 2.4.3**): TypeScript-
миграция оставшихся MAIN-кандидатов (Stages 21–24) — AI Studio, Claude,
Qwen, Google Search AI; поведение не менялось. Дополнительно исправлен
Claude paste-queue fallback (`ptext` → `aptext`) с регресс-тестами; для
текущего формата Claude ветка дормантна (работает inline-путь).

### Изменено

- Встроенное расширение синхронизировано до 2.4.3; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.3`.

### Проверки

- `node scripts/check-version-sync.mjs` — app 1.3.3 / ext 2.4.3.
- `node --check ai-context-monitor/pake-bundle.deepseek.js`.
- `npx eslint . --ext .js`.

## [1.3.2] - 2026-12-01

Обновлён встроенный AI Context Monitor (**2.4.1 → 2.4.2**): завершение
TypeScript-миграции MAIN (Stages 12–20), вынос Qwen history parser в
`utils/qwen-history-parser.ts`, in-place TS для `qwen-files`/`gemini-files`.
Поведение не менялось — это типизация и type-stripped сборка.

### Изменено

- Встроенное расширение синхронизировано до 2.4.2; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.2`.

### Проверки

- `node scripts/check-version-sync.mjs` — app 1.3.2 / ext 2.4.2.
- `node --check ai-context-monitor/pake-bundle.deepseek.js`.
- `npx eslint . --ext .js`.

## [1.3.1] - 2026-11-30

Обновлён встроенный AI Context Monitor (**2.4.0 → 2.4.1**): метрика Qwen
(объём переписки, «В модель ушло», сжатие), BUG-28 Firefox SPA, состояние
загрузки полной истории. Для DeepSeek поведение метрики не меняется.

### Изменено

- Встроенное расширение синхронизировано до 2.4.1; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.1`.

### Проверки

- `node scripts/check-version-sync.mjs` — app 1.3.1 / ext 2.4.1.
- `node --check ai-context-monitor/pake-bundle.deepseek.js`.

## [1.3.0] - 2026-11-27

Обновлён встроенный AI Context Monitor (**2.2.0 → 2.4.0**): Stage 0–9
(`content.ts` 3 005, `processAndSend` 397), нативный экспорт Qwen/ChatGPT,
безопасный манифест Qwen JSON `files[]`, PDF reload-fix, browser mediators.

### Изменено

- Встроенное расширение синхронизировано с 2.4.0; `polyfill.js` и
  `pake-bundle.deepseek.js` пересобраны.
- MSI собран с `--app-version 1.3.0`.

### Проверено

- `node scripts/check-version-sync.mjs` — app 1.3.0 / ext 2.4.0.
- `node --check ai-context-monitor/pake-bundle.deepseek.js`.
- `npx eslint . --ext .js`.

## [1.2.0] - 2026-11-24

Обновление поставки встроенного расширения AI Context Monitor (**2.1.1 → 2.2.0**):
единая модель сообщений, LimitModel (окно/порог/лимит аккаунта), токенизатор v3,
активное обновление ChatGPT и context-full, фиксы Gemini/Qwen/GSA, надёжный ручной
экспорт; `gpt-6-mini` закрыт как not-separable.

### Изменено

- Встроенное расширение: 2.1.1 → 2.2.0.
- `pake-bundle.deepseek.js` пересобран из 2.2.0.
- MSI пересобран с `--app-version 1.2.0`.

### Проверено

- `node scripts/check-version-sync.mjs` — 10 проверок, app 1.2.0 / ext 2.2.0.
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — без ошибок.
- `npx eslint . --ext .js` — без новых ошибок.

## [1.1.8] - 2026-11-10

Обновление поставки встроенного расширения AI Context Monitor (2.1.1). Исправление петли определения модели Gemini, чистка ESLint.

## [1.1.7] - 2026-11-09

Обновление поставки встроенного расширения **AI Context Monitor** (2.1.0).
Полная миграция на TypeScript, исправление багов Claude и Gemini.

## [1.1.6] - 2026-11-07

Обновление поставки встроенного расширения **AI Context Monitor** (2.0.40 → 2.0.41).
ESM Phase 2, фикс GSA, оптимизация памяти.

## [1.1.5] - 2026-11-06

Обновление поставки встроенного расширения **AI Context Monitor** (2.0.38 → 2.0.40).
Логика приложения не менялась: правки — метаданные, встроенное расширение и документация.

### Изменено

- Встроенное расширение **AI Context Monitor**: 2.0.38 → 2.0.40.
- Gemini: хронология ходов и владельцев вложений (`core/gemini-ingest.js`,
  `utils/gemini-batchexecute-parser.js`), позиционная идентичность файлов (`core/gemini-files.js`).
- Gemini/PDF: чтение байтов через Range и перенос байтов через Xray-границу Firefox
  (`core/pdf-bytes.js`).
- Google Поиск: префикс-терпимая идентичность хода — база больше не удваивается
  на прерванном стриме (`utils/google-search-folwr-parser.js`).

## [1.1.4] - 2026-11-03

### Changed

- Обновлено встроенное расширение AI Context Monitor до версии 2.0.38 (фиксы Qwen и DeepSeek).

## [1.1.3] - 2026-10-31

Обновление поставки встроенного расширения **AI Context Monitor** (2.0.33 → 2.0.36).
Логика приложения не менялась: правки — метаданные, встроенное расширение и документация.

### Изменено

- Встроенное расширение **AI Context Monitor**: 2.0.33 → 2.0.36.
- BYOK: определение Firefox вынесено в `aiCmIsFirefox()` (BYOK работает и в Chrome).
- AI Studio: история/`convId`, peak-guard, авто-экспорт, вложения Drive.
- Gemini: экспорт вложений, дедупликация, корректный двойной счёт, PDF Range.
- Claude/Perplexity: экспорт диалогов и парсинг ответов; Qwen: пагинация и вложения.

## [1.1.1] - 2026-10-29

Обновление поставки встроенного расширения **AI Context Monitor** (2.0.32 → 2.0.33).
Логика приложения не менялась: правки — метаданные, встроенное расширение и документация.

### Изменено

- Встроенное расширение **AI Context Monitor**: 2.0.32 → 2.0.33.
- Пагинация в Qwen: новые модули `core/qwen-pagination.js` и `core/qwen-files.js` —
  постраничная подгрузка истории диалога вместо обрыва на первом экране.
- Экспорт вложений Qwen: файлы из чата попадают в выгрузку md/json/txt/pdf.

## [1.1.0] - 2026-10-28

Обновление поставки встроенного расширения **AI Context Monitor** (2.0.28 → 2.0.32).
Логика приложения не менялась: правки — метаданные и документация.

### Изменено

- Встроенное расширение **AI Context Monitor**: 2.0.28 → 2.0.32.
- Перехват Google AI Studio: новый MAIN-world модуль `core/aistudio-intercept.js` и адаптер
  `adapters/aistudio-adapter.js` — бейдж и статистика контекста работают и на AI Studio.
- Определение модели в старых чатах: `core/content.js` и `core/deepseek-intercept.js`
  определяют модель и в чатах без `conversation_mode`.
- Экспорт диалога: доработки `options/options.js` и `print/print.js` — выгрузка в
  md/json/txt/pdf с учётом reasoning и вложений.

## [1.0.0] - 2026-10-26

Первый публичный релиз **DeepSeek-Monitor** — десктопное приложение на Pake (Rust + Tauri +
WebView2) для `chat.deepseek.com` со встроенным расширением **AI Context Monitor** (2.0.28).

### Добавлено

- Оболочка Pake для `chat.deepseek.com` и MSI-установщик `DeepSeek-Monitor.msi`
  с кастомной иконкой приложения (`--icon icons/app.png`).
- Инжектируемый бандл `ai-context-monitor/pake-bundle.deepseek.js`, собираемый
  `build-pake-bundle.js`: утилиты расширения, MAIN-world модули DeepSeek и UI в одном файле.
- Полифил `ai-context-monitor/polyfill.js` — эмуляция `chrome.*` (runtime, storage, tabs,
  action) поверх WebView2 и `localStorage`, включая внутреннюю шину сообщений.
- Бейдж загрузки контекста на странице: процент, модель, токены и лимит окна.
- Встроенная страница настроек (`srcdoc`-iframe с инлайн-версией `options.html`,
  `options.css`, `options.js` и `polyfill.js`) вместо попапа расширения Chrome.
- Горячие клавиши: `Ctrl+Alt+,` — открыть/закрыть настройки, `Ctrl+Alt+H` — показать/скрыть
  индикатор.
- Автосворачивание блоков рассуждений «Думал N секунд» нативным кликом по заголовку.
- Исправлено определение модели для старых чатов DeepSeek (без `conversation_mode`)
  в `ai-context-monitor/core/deepseek-intercept.js`.
- Проверка сборщиком списка `MAIN_WORLD_FILES`: пропуск любого `core/deepseek-*.js`
  теперь приводит к ошибке сборки.
- Документация: `README.md` (установка, настройки, пересборка, обновление расширения),
  `PROJECT_HANDOFF.md`, `LICENSE` (MIT), `.gitignore`.

### Известные ограничения

- Экспорт reasoning при выключенной опции экспорта не попадает в файл — штатное поведение
  расширения; при сворачивании DeepSeek убирает текст рассуждения из DOM, поэтому
  DOM-фолбэк без перехвата сети может его не увидеть.
- `polyfill.js` нет в `dist` расширения-источника: при обновлении версии его нужно
  синхронизировать вручную.
