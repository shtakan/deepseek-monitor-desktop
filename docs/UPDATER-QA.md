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
| 32 | Production E2E 1.3.6 → 1.3.7 | startup check / `Ctrl+Alt+U`, rollout 100 | PASS: `available` → `update downloaded and signature verified` → passive MSI → UAC → автозапуск 1.3.7 |
| 33 | Profile preservation after E2E | вход/история/настройки/бейдж | PASS: профиль `%APPDATA%\DeepSeek-Monitor` не пересоздавался |
| 34 | Zombie main window | закрыть главное окно, затем запустить exe | FAIL в 1.3.7: скрытое updater-окно держит процесс, single-instance не находит `pake`; фикс `5bda6bb` на main, ждёт 1.3.8 |

## Production release verification (2026-12-06)

- Published: `v1.3.6` и `v1.3.7`; assets MSI + `.sig` + `latest.json` +
  `SHA256SUMS.txt`.
- 1.3.7: MSI SHA-256
  `89e78accb2644bfb12a7e553a9314ca8eb1a78656a84dd58207704f82660690a`
  (2 830 336 B); minisign проверен production-ключом из `tauri.conf.json`
  (`ED`, BLAKE2b-512; trusted comment `version:1.3.7`); MSI properties:
  `ProductVersion=1.3.7`, `UpgradeCode={BE916D6F-…}`, `ALLUSERS=1`.
- `latest.json` 1.3.7, stable, rollout 100 (на время E2E; repository
  variable `UPDATER_ROLLOUT` остаётся 5).
- E2E: стартовая проверка → «Доступно обновление» → download
  (`update downloaded and signature verified`) → «Перезапустить и
  установить» → passive MSI → UAC → автозапуск 1.3.7. Вход, история,
  настройки и бейдж сохранились. `install-id` cohort 51: при rollout 5
  обновление было бы paused.
- UAC на машине владельца не появился (вероятно, elevated shell или
  политика UAC); UAC-cancel остаётся ручной проверкой.
- Zombie-баг: закрытие главного окна оставляет скрытое updater-окно,
  процесс жив, single-instance не находит `pake`. Восстановление —
  kill + запуск. Фикс: `CloseRequested` → `app.exit(0)`, `focus_main`
  пересоздаёт окно; коммит `5bda6bb` на main, в 1.3.7 не входит.

## Следующий шаг (1.3.8)

1. Выпустить 1.3.8 с zombie-фиксом и исправленным release workflow;
   E2E 1.3.7 → 1.3.8.
2. Canary 1.3.8: 5 % → 25 → 100.
3. Закрыть ручную матрицу: UAC-cancel на non-elevated машине, Windows 10 x64,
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

1.3.6 → 1.3.7 E2E PASS; 1.3.8 с zombie-фиксом ждёт разрешения владельца.
Осталось: canary 5 % → 25 → 100 и ручная матрица (UAC-cancel, Windows 10 x64,
диск полон, обрыв загрузки, AV/SmartScreen).
