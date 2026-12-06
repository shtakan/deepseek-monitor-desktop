# PROJECT_HANDOFF — DeepSeek-Monitor

Базовая версия документа для продолжения работы в будущих сессиях.
Дата фиксации: 2026-12-06 · Версия: 1.3.8 · **Статус: Tauri 2 shell + free-mode updater; расширение 2.4.5 встроено**.

## 1. Что это

Десктопное приложение для веб-версии `chat.deepseek.com`, собранное сборщиком **Pake**.
Внутрь страницы инжектится расширение **AI Context Monitor**
([shtakan/ai-context-monitor](https://github.com/shtakan/ai-context-monitor), Chrome MV3):
бейдж показывает загрузку контекста, модель, токены и лимит окна, а настройки расширения
открываются поверх страницы вместо попапа Chrome.

## 2. Стек

| Слой | Технология |
|---|---|
| Оболочка приложения | Tauri 2.12.7 — **Rust + WebView2** (Windows), собственный минимальный shell |
| Рантайм страницы | WebView2 / Chromium, `chat.deepseek.com` |
| Расширение внутри страницы | JS (Chrome MV3 `dist`), один инжектируемый бандл |
| Сборка бандла | Node.js, `build-pake-bundle.js` (без внешних зависимостей) |
| Установщик | MSI (Tauri bundler), иконка `icons/app.png` |
| Обновления | `tauri-plugin-updater`, minisign, HTTPS GitHub Releases, passive MSI |

Pake 3.x был прежней оболочкой и остаётся референсом поведения (downloads, popups,
профиль WebView2, browser args). `package.json` (Electron 45, `main.js`) — ранний
прототип, в актуальной сборке не используется.

## 3. Архитектура репозитория

```
ai-desktop-app/
├─ build-pake-bundle.js              # сборщик инжектируемого бандла + инлайн настроек
├─ ai-context-monitor/               # КОПИЯ dist оригинального расширения (см. §4)
│  ├─ manifest.json                  # версия 2.4.5 — источник истины по версии
│  ├─ core/deepseek-*.js             # MAIN-world модули (перехват сети, модель)
│  ├─ polyfill.js                    # шим chrome.* для WebView2 (см. §5)
│  ├─ pake-bundle.deepseek.js        # СГЕНЕРИРОВАННЫЙ бандл — не править руками
│  └─ options/, content.js, options.js, …
├─ src-tauri/                        # Rust/Tauri 2 shell
│  ├─ src/lib.rs                     # главное окно, popups, reserved updater route
│  ├─ src/download.rs                # WebView2 downloads → Downloads
│  ├─ src/updater.rs                 # check/download/install, rollout, snooze, logs
│  ├─ tauri.conf.json                # identifier, MSI, upgradeCode, updater endpoint
│  └─ capabilities/updater.json      # capability только для локального updater-окна
├─ updater-ui/                       # локальное окно обновлений (HTML/CSS/JS)
├─ tools/                            # latest.json, release gate, tests
├─ docs/UPDATER.md                   # контракт обновлений, ключи, canary, rollback
├─ docs/decisions/free-mode-updater.md
├─ icons/app.png                     # исходная иконка приложения
├─ README.md, CHANGELOG.md, LICENSE, PROJECT_HANDOFF.md
└─ PROMPT.md, REPORT-ai-context-monitor.md   # история разработки и отчёт по правкам
```

### `ai-context-monitor/` — копия `dist`

Каталог **не является источником кода**. Это результат `node build.mjs` из репозитория
`ai-context-monitor-clean` (`dist`), скопированный целиком. Ручные правки здесь теряются
при следующем обновлении из источника — исключение составляют `polyfill.js` и
`pake-bundle.deepseek.js` (генерируются/поддерживаются в этом репозитории).

### `polyfill.js` — шим `chrome.*`

Эмулирует браузерные API расширения поверх WebView2 и `localStorage`:

- `chrome.runtime` — `getManifest()`, `getURL()`, `id`, `onMessage`/`sendMessage`;
- `chrome.storage.local` / `.sync` / `.session` — обёртка над `localStorage`
  (session очищается при закрытии приложения, как `chrome.storage.session`);
- `chrome.tabs` / `chrome.action` — заглушки + внутренняя шина сообщений,
  заменяющая IPC между `background` и `content` внутри монолитного файла;
- мост настроек: страница настроек открывается как `srcdoc`-iframe.

Файла `polyfill.js` нет в `dist` расширения-источника, поэтому при обновлении версии
копирование его не обновляет — версию в `chrome.runtime.getManifest()` правят вручную.

### `build-pake-bundle.js` — сборщик

Склеивает модули расширения в один инжектируемый файл в строгом порядке зависимостей
(`MAIN_WORLD_FILES`, до `core/deepseek-intercept.js`), инлайнит страницу настроек
(`options.html` + `options.css` + `options.js` + `polyfill.js`) и UI кнопки в панели бейджа.
Падает с ошибкой, если какой-либо `core/deepseek-*.js` не включён в `MAIN_WORLD_FILES`
(именно пропуск `core/deepseek-files.js` однажды лишил экспорт текстов вложений).

## 4. Сборка

```powershell
# 1. бандл расширения
node .\build-pake-bundle.js
node --check .\ai-context-monitor\pake-bundle.deepseek.js

# 2. версии и приложение + MSI
node .\scripts\check-version-sync.mjs
npm run tauri:build
```

Результат — `src-tauri\target\release\bundle\msi\DeepSeek-Monitor_<version>_x64_en-US.msi`.
Для updater-артефактов задать `TAURI_SIGNING_PRIVATE_KEY` и
`TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (секреты, не коммитить). Перед проверкой новой
сборки **закрыть старую версию приложения**: работающий процесс держит прежний бандл.

Историческая Pake-команда (не используется новым shell):

```powershell
pake https://chat.deepseek.com --name "DeepSeek-Monitor" `
  --identifier com.deepseek.monitor --icon .\icons\app.png `
  --inject .\ai-context-monitor\pake-bundle.deepseek.js
```

Обновление расширения из источника: собрать `dist` в `ai-context-monitor-clean`,
скопировать всё содержимое `dist` в `ai-context-monitor/` с заменой, синхронизировать
версию в `polyfill.js` и `manifest.json`, проверить `MAIN_WORLD_FILES`, пересобрать бандл.
Подробный цикл — в `README.md`, раздел «Обновление расширения».

## 5. Статус

**Updater pilot — 2026-12-04.** Shell переведён на Tauri 2.12.7; free-mode
auto-update проверен локально: check → download → minisign verify → SHA-256 →
ready; битая подпись и SHA-256 отклоняются; downgrade → `uptodate`; kill-switch
(`disabled`, `rollout=0`) и rollout-gate работают; offline даёт ошибку без
падения; удалённая страница получает `Command ... not allowed by ACL` для
updater-команд. QA MSI: `ALLUSERS=1`, passive, production UpgradeCode
`{BE916D6F-40E7-5500-A0DD-3BA602C6984C}` сохранён. Полная установка/UAC-отмена
и Windows 10/11 — ручная матрица: `docs/UPDATER.md` и QA-раздел ниже.
Без production minisign pubkey и GitHub secrets релиз блокируется; локальный QA
идёт с тестовым ключом (overlay, не коммитится).

**Готово (1.3.8).** Поставка встроенного расширения — **2.4.5**; функциональная дельта
относительно 1.0.0 — `CHANGELOG.md`, разделы 1.1.0–1.3.3. Логика приложения не менялась
(правки — метаданные, встроенное расширение и документация), поэтому проверки UI,
выполненные для 1.1.0, остаются в силе:

- приложение запускается, `chat.deepseek.com` открывается, бейдж отрисован в DOM;
- бейдж на тестовом чате: **57.1%**, модель **DeepSeek V4.1 Flash**, токены **570 929**,
  окно **1 000 000** (570 929 / 1 000 000 = 57.1%);
- страница настроек открывается поверх страницы, изменения применяются без перезапуска
  (снятие «Показывать индикатор» скрывает бейдж, возврат — показывает);
- горячие клавиши `Ctrl+Alt+,` (настройки) и `Ctrl+Alt+H` (индикатор) работают,
  в том числе при скрытом индикаторе;
- настройки в `localStorage` профиля WebView2 переживают перезапуск
  (проверено на `showWidget=false`);
- блоки «Думал N секунд» свёрнуты по умолчанию, автосворот не трогает раскрытые вручную;
- MSI собран с кастомной иконкой.

Для 1.1.3 дополнительно проверено:

- `node scripts/check-version-sync.mjs` — exit 0, 10 проверок (app 1.1.3, extension 2.0.36);
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — без ошибок;
- `npx eslint . --ext .js` — 0 ошибок, 3 предупреждения (неиспользуемые `eslint-disable`
  в `core/aistudio-intercept.js`, `core/deepseek-sse.js`, `pake-bundle.deepseek.js`).

### Релиз v1.3.3

Релиз **v1.3.3** (2026-12-02) обновляет поставку встроенного расширения до
**AI Context Monitor 2.4.3** (TypeScript Stages 21–24 + Claude paste-queue
фикс; поведение не менялось). Детали — `CHANGELOG.md`, раздел 1.3.3.

Для 1.3.3 проверено:

- `node scripts/check-version-sync.mjs` — exit 0, 10 проверок (app 1.3.3, extension 2.4.3);
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — без ошибок;
- `npx eslint . --ext .js` — 0 ошибок, 3 предупреждения (unused `eslint-disable`
  в upstream-файлах расширения).

### Релиз v1.3.2

Релиз **v1.3.2** (2026-12-01) обновляет поставку встроенного расширения до
**AI Context Monitor 2.4.2** (TypeScript-миграция MAIN, Stages 12–20; поведение не
менялось). Детали — `CHANGELOG.md`, раздел 1.3.2.

Для 1.3.2 проверено:

- `node scripts/check-version-sync.mjs` — exit 0, 10 проверок (app 1.3.2, extension 2.4.2);
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — без ошибок;
- `npx eslint . --ext .js` — 0 ошибок, 3 предупреждения (unused `eslint-disable`
  в upstream-файлах расширения).

### Релиз v1.2.0

Релиз **v1.2.0** (2026-11-24) обновляет поставку встроенного расширения до
**AI Context Monitor 2.2.0**. Детали — `CHANGELOG.md`, раздел 1.2.0. MSI собран
локально с `--app-version 1.2.0`; `.msi` в git не попадает (`.gitignore`) и
публикуется артефактом релиза.

Для 1.2.0 проверено:

- `node scripts/check-version-sync.mjs` — exit 0, 10 проверок (app 1.2.0, extension 2.2.0);
- `node --check ai-context-monitor/pake-bundle.deepseek.js` — без ошибок;
- `npx eslint . --ext .js` — без новых ошибок.

### Релиз v1.1.8

Релиз **v1.1.8 опубликован** (2026-11-10): тег `v1.1.8` → `9c6343d`, `origin/main` = `9c6343d`,
локальная ветка не впереди (`ahead = 0`). Релиз обновляет поставку встроенного расширения
**AI Context Monitor 2.1.1**, содержит исправление петли определения модели Gemini и чистку
ESLint (детали — `CHANGELOG.md`, раздел 1.1.8). MSI **собран** (`pake`, `--app-version 1.1.8`;
`DeepSeek-Monitor.msi` в корне, 4 165 632 байт, 3.97 MB, 2026-11-10 15:48) и приложен
артефактом к GitHub Release v1.1.8. Сам `.msi` в git не попадает (`.gitignore`) — в поставке
он существует только как артефакт релиза.

Для 1.1.8 проверено:

- `node scripts/check-version-sync.mjs` — exit 0, 10 проверок (app 1.1.8, extension 2.1.1);
- `npx eslint . --ext .js` — 0 ошибок, 3 предупреждения (unused eslint-disable directives
  в `core/deepseek-intercept.js`, `core/deepseek-sse.js`, `core/gemini-ingest.js`).

Не входит в 1.1.8 / открытые задачи:

- публикация репозитория на GitHub — выполнена (релиз v1.1.8); дальнейшие `git push` —
  шаг владельца;
- сборка под macOS/Linux (схема Pake та же, но MSI-путь только для Windows);
- замена/удаление Electron-прототипа (`main.js`, `package.json`) либо его документирование
  как отдельного legacy-режима.

## 6. Правила для будущих сессий

1. Не править `ai-context-monitor/` вручную, кроме `polyfill.js` и сгенерированного бандла.
2. Не трогать `pake-bundle.deepseek.js` напрямую — генерировать `build-pake-bundle.js`.
3. Держать версии `manifest.json`, `polyfill.js`, `package.json`, `src-tauri/tauri.conf.json`
   и `src-tauri/Cargo.toml` согласованными; проверять `npm run check:version`.
4. После изменения бандла — `node --check`, пересборка MSI и переустановка приложения.
5. Updater: production pubkey — только в `src-tauri/tauri.conf.json`; приватный ключ и
   пароль — только в GitHub Secrets / офлайн. Не коммитить `*.key`, `*.sig`, `latest.json`.
6. Контракт обновлений и rollout/kill-switch — `docs/UPDATER.md`; архитектурное решение —
   `docs/decisions/free-mode-updater.md`. Менять UpgradeCode нельзя.
7. Файлы: UTF-8, LF. В git не попадают `node_modules/`, `*.msi`, `*.exe`, `dist/`, `.env`,
   `~AI~/`, `*.log`, `src-tauri/target/`, `src-tauri/gen/`.
