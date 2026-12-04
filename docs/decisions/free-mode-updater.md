# ADR — free-mode auto-update for desktop apps

Дата: 2026-12-04. Статус: принято для пилота DeepSeek-Monitor.
Область: DeepSeek-Monitor 1.3.5 (пилот), затем Google-AI-Monitor 1.2.5.

## Контекст

Оба приложения собраны Pake CLI 3.21.0 (Tauri 2.12.7). Pake-шаблон не содержит
`tauri-plugin-updater`, а CLI не имеет updater-опции. Обновление сейчас ручное:
пользователь скачивает MSI с GitHub Releases и ставит его поверх.

Владелец принял решение: бесплатный free-mode auto-update без платных сервисов,
без покупного Authenticode и без Microsoft Store. Допустимое ограничение —
предупреждение Windows «Неизвестный издатель» / SmartScreen; оно должно быть
честно описано, а не замаскировано self-signed сертификатом.

## Рассмотренные варианты

1. **Pinned fork Pake + updater-плагин.** Pake — GPL-3.0-or-later с output
   exception; форк нужно сопровождать, а updater придётся встраивать в
   pake-cli/шаблон. Это связывает обновления с чужим app lifecycle и повышает
   стоимость каждого обновления Pake.
2. **Companion updater/launcher.** Отдельный процесс проверяет и ставит MSI.
   Даёт лишний UAC/процесс, не является атомарным для приложения и усложняет
   single-instance/профиль. Оставлен только как fallback.
3. **Собственный минимальный Tauri 2 shell (выбран).** Официальные
   `tauri-plugin-updater` + `tauri-plugin-single-instance` +
   `tauri-plugin-window-state`; Pake используется как референс поведения
   (downloads, popups, WebView2 profile, browser args, single instance).
   Инжектируемый бандл расширения не переписывается.

Fallback выбирается только если spike покажет измеримую критичную разницу в
downloads/popups/WebView2. На момент решения такой разницы не найдено:
download-обработчик WebView2 перенесён из Pake, popups создаются через
`on_new_window`, профиль указывает на тот же `%APPDATA%\DeepSeek-Monitor`.

## Parity checklist (пилот)

| Поведение | Pake 3.21 | Новый shell | Статус |
|---|---|---|---|
| WebView2 profile / login | `%APPDATA%\DeepSeek-Monitor` | тот же путь через `data_directory` | проверено кодом + запуском |
| Downloads | WebView2 UI, Downloads, без overwrite | тот же `DownloadStarting`-обработчик | проверено кодом |
| Popups / OAuth | `on_new_window` → окно | `on_new_window` → окно, `window.opener` сохраняется | проверено кодом |
| Hotkeys `Ctrl+Alt+,` / `Ctrl+Alt+H` | JS в бандле | тот же бандл, добавлен `Ctrl+Alt+U` | проверено сборкой |
| Single instance | `tauri-plugin-single-instance` | тот же плагин, фокус главного окна | проверено кодом |
| Window state | `tauri-plugin-window-state` | тот же плагин, label `pake` | проверено кодом |
| Browser args / UA | Pake defaults | те же аргументы и Chrome UA | проверено кодом |
| Injection timing | `DOMContentLoaded` (Pake `--inject`) | `document_start` (`initialization_script`) | улучшение; проверено live |
| Updater | нет | updater + minisign + passive MSI | проверено QA |

## Решение

- DeepSeek-Monitor переходит на собственный Tauri 2 shell в этом репозитории.
- `ai-context-monitor/pake-bundle.deepseek.js` остаётся генерируемым
  артефактом `build-pake-bundle.js`; shell только инжектит его на
  `document_start`.
- Продуктовое поведение вне обновлений не меняется: тот же профиль, те же
  hotkeys, downloads, popups, настройки.
- Google-AI-Monitor повторяет ту же архитектуру после пилота.

## Последствия

- Появляется Rust-код и CI-сборка MSI; Pake CLI больше не обязателен для
  сборки приложения (остаётся референсом и источником идей).
- Один раз при переходе с Pake-сборки на новую MSI может потребоваться
  подтверждение UAC; профиль WebView2 и логины сохраняются.
- Windows покажет «Неизвестный издатель»/SmartScreen. Это принятое ограничение
  free-mode; minisign-подпись проверяется до установки и не заменяет
  Authenticode.
- Ключ minisign и GitHub secrets — обязательные внешние артефакты владельца.
  Без них production-релиз блокируется; QA идёт с тестовым ключом.
