# Updater QA matrix — DeepSeek-Monitor

Дата: 2026-12-04. Пилот: shell Tauri 2.12.7, тестовый minisign-ключ,
локальный HTTP endpoint (QA-only), QA MSI 1.3.6, приложение 1.3.5.
Production-проверка опубликованной 1.3.6 — 2026-12-06 (см. ниже).

| # | Сценарий | Как проверено | Результат |
|---|---|---|---|
| 1 | Clean install MSI | `msiexec /a` (admin image), свойства MSI | PASS: `ALLUSERS=1`, `ProductVersion=1.3.6`, publisher `deepseek`, `UpgradeCode={9F0C…}` (QA) |
| 2 | Production MSI properties | `WindowsInstaller.Installer` query | PASS: `ProductName=DeepSeek-Monitor`, `ProductVersion=1.3.5`, `UpgradeCode={BE916D6F-…}`, `ALLUSERS=1` |
| 3 | N-1 update check | 1.3.5 → latest 1.3.6 | PASS: `available`, notes/SHA-256/rollout отображены |
| 4 | Download + minisign verify | `updater_download` | PASS: `ready`, 2 830 336 B, signature verified |
| 5 | SHA-256 mismatch | good signature, wrong `sha256` | PASS: `SHA-256 mismatch`, install refused |
| 6 | Tampered signature | changed minisign trusted comment | PASS: `Invalid encoding in minisign data`, install refused |
| 7 | Downgrade | latest 1.3.4 при 1.3.5 | PASS: `uptodate`, установка не предлагается |
| 8 | Kill-switch `disabled:true` | manifest | PASS: phase `disabled` |
| 9 | Kill-switch `rollout:0` | manifest | PASS: phase `disabled` |
| 10 | Rollout gate | cohort 8: `rollout=1`, `rollout=100` | PASS: `paused` / `available` |
| 11 | No network | local server stopped | PASS: phase `error`, окно с manual fallback |
| 12 | Interrupted download | не симулировано (нужен медленный/рвущийся канал) | TODO |
| 13 | Disk full | не симулировано | TODO |
| 14 | UAC cancel | требует интерактивного UAC | MANUAL |
| 15 | App already running | update window over running app | PASS |
| 16 | Second instance | второй процесс | PASS: второй экземпляр завершился, первый жив |
| 17 | Manual fallback | `updater_open_manual` | PASS: команда возвращает Ok; клик по ссылке в браузере не снимался |
| 18 | Remote page cannot call updater | CDP на `chat.deepseek.com` | PASS: `Command updater_state not allowed by ACL` |
| 19 | Hotkeys | Ctrl+Alt+, / Ctrl+Alt+H / Ctrl+Alt+U | PASS (settings overlay, widget hide/show, updater window) |
| 20 | Downloads | blob download → Downloads | PASS: `ai-cm-download-test.txt` (11 B), удалён |
| 21 | Popups / opener | `window.open` example.com | PASS: отдельное окно, `window.opener=true`, расширение не инжектится |
| 22 | WebView2 profile | `%APPDATA%\DeepSeek-Monitor` (код), QA override | PASS по коду; QA не трогал боевой профиль |
| 23 | Settings persistence | профиль Pake + `localStorage` | PASS (существующий профиль, showWidget/hotkeys) |
| 24 | Windows 11 x64 | текущая машина | PASS |
| 25 | Windows 10 x64 | нет машины | TODO |
| 26 | AV / SmartScreen | Known limitation | MANUAL / documented |
| 27 | Published MSI properties (1.3.6) | `WindowsInstaller.Installer` query по GitHub-ассету | PASS: `ProductName=DeepSeek-Monitor`, `ProductVersion=1.3.6`, `UpgradeCode={BE916D6F-…}`, `ALLUSERS=1`, publisher `deepseek` |
| 28 | Published MSI integrity | download + SHA-256 + `SHA256SUMS.txt` | PASS: 2 830 336 B, `54d6689b…22e71`, строка sums совпала |
| 29 | Published minisign signature | production pubkey из `tauri.conf.json` | PASS: key id `346ae2c8…`, signed `version:1.3.6`, file + trusted comment OK |
| 30 | `latest.json` chain | `releases/latest/download/latest.json` vs assets | PASS: 1.3.6, stable, rollout 5; `signature` = `.sig`, `sha256`/`size` совпали |
| 31 | Owner install 1.3.6 | поверх Pake 1.3.5 | PASS: вход/история/настройки, бейдж 8.1 %, `Ctrl+Alt+U` → «последняя версия» |

## Production release verification (2026-12-06)

- Published: `v1.3.6`; assets MSI + `.sig` + `latest.json` + `SHA256SUMS.txt`;
  `releases/latest/download/latest.json` отдаёт 1.3.6.
- MSI SHA-256 `54d6689be26ff4447b4e52e82f94fbc36544928a16961c7cec5fd8bf20922e71`
  (2 830 336 B); minisign проверен production-ключом из `tauri.conf.json`
  (`ED`, BLAKE2b-512; trusted comment `version:1.3.6`); MSI properties:
  `ProductVersion=1.3.6`, `UpgradeCode={BE916D6F-…}`, `ALLUSERS=1`.
- На машине владельца установлена 1.3.6; `%APPDATA%\DeepSeek-Monitor\updater`
  содержит только `updater.log` — `install-id` ещё не создан, потому что
  обновление ни разу не было доступно. Первая проверка после выхода 1.3.7
  создаст install-id и вычислит cohort; при rollout 5 вероятность попадания
  в когорту — 5 %, для гарантированного теста нужен rollout 100.
- UAC при ручной установке 1.3.6 на машине владельца не появился (вероятно,
  elevated shell или политика UAC). Это не доказывает отсутствие UAC у
  пользователей; UAC-cancel остаётся ручной проверкой.
- UAC-cancel: updater на Windows запускает `msiexec` и завершает процесс до
  появления UAC (prompt принадлежит msiexec). Если UAC отменён, остаётся
  1.3.6, автозапуск не происходит — приложение нужно открыть вручную.
  Это и есть ожидаемое поведение для пункта 14.

## Следующий шаг (production E2E)

1. Выпустить 1.3.7 через release-flow; для гарантированного теста — rollout 100.
2. На 1.3.6: `Ctrl+Alt+U` → «Доступно обновление 1.3.7» → «Скачать и установить»
   → «Перезапустить и установить» → UAC → passive MSI → приложение 1.3.7.
3. Проверить вход/историю/настройки/бейдж; затем вернуть rollout 5.
4. Закрыть ручную матрицу: UAC-cancel на non-elevated машине, Windows 10 x64,
   диск полон, обрыв загрузки, AV/SmartScreen.

## Evidence

- Локальный лог updater: `%APPDATA%\DeepSeek-Monitor\updater\updater.log`
  (QA: `C:\Temp\opencode\ai-cm-profile-qa\updater\updater.log`).
- QA MSI SHA-256: `5933cffce50b08a6df122a31cb11049d1dd5125f496d8c59184a09369be20c43`.
- Production MSI properties и minisign: см. §Production release verification.
- Remote ACL: CDP вывод `Command updater_state not allowed by ACL`.
- Полный лог сессии: `acceptance/04.12.26/desktop-updater/REPORT.md`
  в `ai-context-monitor-clean`.

## Статус

Production keys, secrets и обе публикации 1.3.6 / 1.2.6 выполнены.
Осталось: production E2E 1.3.6 → 1.3.7, canary 5 % → 25 → 100 и ручная
матрица (UAC-cancel, Windows 10 x64, диск полон, обрыв загрузки,
AV/SmartScreen).
