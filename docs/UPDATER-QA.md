# Updater QA matrix — DeepSeek-Monitor

Дата: 2026-12-04. Пилот: shell Tauri 2.12.7, тестовый minisign-ключ,
локальный HTTP endpoint (QA-only), QA MSI 1.3.6, приложение 1.3.5.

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

## Evidence

- Локальный лог updater: `%APPDATA%\DeepSeek-Monitor\updater\updater.log`
  (QA: `C:\Temp\opencode\ai-cm-profile-qa\updater\updater.log`).
- QA MSI SHA-256: `5933cffce50b08a6df122a31cb11049d1dd5125f496d8c59184a09369be20c43`.
- Production MSI properties: см. `PROJECT_HANDOFF.md` §5.
- Remote ACL: CDP вывод `Command updater_state not allowed by ACL`.
- Полный лог сессии: `acceptance/04.12.26/desktop-updater/REPORT.md`
  в `ai-context-monitor-clean`.

## Что осталось до production

1. Владелец создаёт production minisign key, pubkey в `tauri.conf.json`,
   secrets `TAURI_SIGNING_PRIVATE_KEY` / `..._PASSWORD`.
2. `npm run check:updater:release` должен пройти.
3. Прогнать пункты 12–14, 25 на Windows 10/11 с реальным UAC.
4. Выпустить 1.3.6 (или следующий patch) через release-flow; canary 5 %.
