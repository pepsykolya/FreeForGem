# FreeForGem 1.8.7 + FFGD 0.4.0 — release notes

[English](#english) · [Русский](#русский)

Two products, released together: the miner **FFG 1.8.7** (replaces 1.8.4) and the dashboard **FFGD 0.4.0** (replaces 0.2.0). Older FFG (1.8.4) keeps working with FFGD 0.4.0 (stats, terminal, updates); the new pages say "needs FFG 1.8.7" instead of failing.

Manual / Руководство: https://github.com/pepsykolya/FreeForGem/releases/download/v1.8.7/MANUAL-FFGD-0.4.0-en.md , https://github.com/pepsykolya/FreeForGem/releases/download/v1.8.7/MANUAL-FFGD-0.4.0-ru.md

## English

### Upgrading
1. **FFGD 0.2.0 -> 0.4.0**: open FFGD > Updates (or wait for the 6-hourly check: a dot on the Updates button) > Install FFGD 0.4.0. The package is signed (release key 601cfdbd7423da76), size and SHA-256 are checked, the new version takes the same folder (shortcuts keep working) and must show its window within 60 s, otherwise FFGD puts 0.2.0 back by itself. Rigs, wallets, settings, team and the link identity live in `%LocalAppData%\FFGD` and are not touched.
2. **Rigs 1.8.4 -> 1.8.7**: FFGD > Updates > tick the rigs > Install. Done one by one (the first is the canary); each rig restarts its miner, must hash within 90 s, otherwise it puts 1.8.4 back. The rig's own settings (start*.bat, config.txt, wallet, pool) are never replaced. HiveOS: see "HiveOS" below.

### FFG 1.8.7 (since 1.8.4)
- **Configure from FFGD**: pool, wallet, worker, coin, clocks, auto-uv, temperature and more are set over the secure link; the rig applies them transactionally (hashrate confirms, otherwise it rolls back by itself).
- **NEB, Ting and `--split`** work with the FFGD link (per-group APIs summed); `--pl` power limit for Pearl.
- **Third-party miners** from FFGD: paste a link or use "Find by coin"; runner on the rig, shares tile, terminal, one click back to FFG.
- **Helpers**: roles per route (Viewer, Operator, Manager, Shell), an on-rig action log (`ffgd-audit.jsonl`), an opt-in remote shell (OFF by default; only the owner turns it on, on the rig).
- **System** (new): autostart (Windows scheduled task, Linux systemd unit; HiveOS manages itself), reboot (typed confirmation, 10 s..1 h delay, cancel before it fires, rate limit), Wake-on-LAN.
- **Watchdog** `--watchdog MIN` (5..1440): no accepted share for MIN minutes or no hashrate for ~3 minutes restarts the miner; reboot only with `--watchdog-reboot N` and at most `--watchdog-max-reboots` per day. Works for Pearl, NOID, CMFD, PROX, **NEB, Ting and `--split`**.
- **Fans** (NVIDIA, Linux/HiveOS, root, driver 520+): `--fan-speed P` (fixed %) or `--fan-target C` (curve holding a temperature), per GPU; never below the driver minimum; from 85 C at least 80 %, from 90 C 100 %; the driver gets the fans back when the miner stops, fails or is killed (guard process). Windows: not supported, fans stay automatic.
- Wallets are shown in full in the product (settings, terminal, logs); farm key, link keys, tokens and passwords stay hidden.

### FFGD 0.4.0 (since 0.2.0)
- **Configure** panel (simple / advanced / argument line), apply with automatic rollback, "Return to FFG settings".
- Signed **catalog** of pools and measured clock profiles per GPU model (updates itself when a newer signed copy is published); **Find by coin**.
- **Flight sheets**: save from a rig, apply to several rigs one by one, **rig groups**, **versions with a diff** and restore.
- **Third-party miners**, **shell**, **helpers** (invite, roles, revoke), **System** page, **History** charts (24 h / 7 d / 30 d) and an **event timeline** (applies, rollbacks, watchdog restarts, power actions, helper actions, offline / online). History and events stay on your PC.
- Overview shows shares for third-party miners; side panel for Configure; many beginner texts rewritten (EN/RU/ZH/KO).

### HiveOS
The update changes `/hive/miners/custom/freeforgem/` in place. Re-extracting the HiveOS package or a HiveOS "update miners" puts the packaged version back: after an FFGD update, set the flight sheet's package URL to the 1.8.7 `hiveos` package as well (or use the rig agent install). HiveOS shows the version of `h-manifest.conf`, which a full package updates.

### Known limits
- Fan control: Windows and AMD not supported. Auto-update of FFGD is the existing signed updater (no background installs). Reboot on Linux/HiveOS and Wake-on-LAN of an off rig were not tested on real hardware by us.
- Rolling back FFGD to 0.2.0 after creating a Shell-role member is not supported (the 0.2.0 team file does not know that role).

## Русский

### Обновление
1. **FFGD 0.2.0 -> 0.4.0**: FFGD > Обновления (или проверка раз в 6 часов: точка на кнопке) > «Установить FFGD 0.4.0». Пакет подписан (ключ релизов 601cfdbd7423da76), размер и SHA-256 проверяются, новая версия встаёт в ту же папку (ярлыки работают) и должна показать окно за 60 с, иначе FFGD сам вернёт 0.2.0. Риги, кошельки, настройки, команда и ключ линка лежат в `%LocalAppData%\FFGD` и не затрагиваются.
2. **Риги 1.8.4 -> 1.8.7**: FFGD > Обновления > отметить риги > «Установить». По одному (первый — пробный); каждый риг перезапускает майнер, должен дать хешрейт за 90 с, иначе вернёт 1.8.4. Свои настройки рига (start*.bat, config.txt, кошелёк, пул) не заменяются. HiveOS: см. ниже.

### FFG 1.8.7 (относительно 1.8.4)
- **Настройка из FFGD**: пул, кошелёк, воркер, монета, частоты, auto-uv, температура и др. по защищённому линку; риг применяет транзакционно (хешрейт подтверждает, иначе откат).
- **NEB, Ting и `--split`** работают с линком FFGD; `--pl` для Pearl.
- **Сторонние майнеры** из FFGD: ссылка или «Найти по монете»; запуск на риге, плитка шар, терминал, возврат в FFG одной кнопкой.
- **Помощники**: роли по маршрутам (Просмотр, Оператор, Менеджер, Shell), журнал действий на риге (`ffgd-audit.jsonl`), удалённая оболочка по явному включению (по умолчанию ВЫКЛ, включает только владелец на риге).
- **Система** (новое): автозапуск (Windows — задача планировщика, Linux — юнит systemd; HiveOS управляется сам), перезагрузка (подтверждение словом, задержка 10 с..1 ч, отмена до срабатывания, ограничение частоты), Wake-on-LAN.
- **Watchdog** `--watchdog МИН` (5..1440): нет принятых шар МИН минут или нет хешрейта ~3 минуты = перезапуск майнера; перезагрузка только с `--watchdog-reboot N` и не чаще `--watchdog-max-reboots` в сутки. Pearl, NOID, CMFD, PROX, **NEB, Ting и `--split`**.
- **Вентиляторы** (NVIDIA, Linux/HiveOS, root, драйвер 520+): `--fan-speed P` (фикс %) или `--fan-target C` (кривая держит температуру), по картам; не ниже минимума драйвера; с 85 C не меньше 80 %, с 90 C 100 %; драйверу вентиляторы возвращаются при остановке, ошибке или kill (процесс-страж). Windows — не поддерживается, вентиляторы автоматические.
- Кошельки видны полностью (настройки, терминал, логи); ключ фермы, ключи линка, токены и пароли скрыты.

### FFGD 0.4.0 (относительно 0.2.0)
- Панель **«Настроить»** (просто / для опытных / строка аргументов), применение с автооткатом, «Вернуть настройки FFG».
- Подписанный **каталог** пулов и измеренных профилей частот по моделям карт (обновляется сам, когда выходит новая подписанная копия); **«Найти по монете»**.
- **Полётные листы**: сохранить с рига, применить к нескольким ригам по одному, **группы ригов**, **версии с различиями** и возврат.
- **Сторонние майнеры**, **shell**, **помощники** (приглашение, роли, отзыв), раздел **«Система»**, **«История»** (графики 24 ч / 7 д / 30 д) и **лента событий** (применения, откаты, рестарты watchdog, питание, действия помощников, офлайн/онлайн). История и события хранятся только на вашем ПК.
- Обзор показывает шары сторонних майнеров; боковая панель настройки; много текстов для новичков переписано (RU/EN/ZH/KO).

### HiveOS
Обновление меняет `/hive/miners/custom/freeforgem/` на месте. Повторная распаковка пакета HiveOS или «обновление майнеров» вернёт упакованную версию: после обновления через FFGD укажите в полётном листе URL пакета 1.8.7 `hiveos` (или установите через агент рига). HiveOS показывает версию из `h-manifest.conf`, её обновляет полный пакет.

### Известные ограничения
- Вентиляторы: Windows и AMD не поддерживаются. Автообновление FFGD — существующий подписанный механизм (без фоновой установки). Перезагрузка на Linux/HiveOS и пробуждение выключенного рига по WoL на реальном железе нами не проверялись.
- Возврат FFGD на 0.2.0 после создания участника с ролью Shell не поддерживается (файл команды 0.2.0 не знает эту роль).

## Files / Файлы

`freeforgem-1.8.7_hiveos.tar.gz` (HiveOS Installation URL
`https://github.com/pepsykolya/FreeForGem/releases/download/v1.8.7/freeforgem-1.8.7_hiveos.tar.gz`),
`freeforgem-1.8.7-linux-x86_64.tar.gz`, `freeforgem-1.8.7-windows-x64.zip`, `FFGD-0.4.0-windows-x64.zip`, signed manifests and
`SHA256SUMS` in the [release](https://github.com/pepsykolya/FreeForGem/releases/tag/v1.8.7).

Infographics / инфографика: `cards-en.zip`, `cards-ru.zip`, `00-overview-en.png`, `00-overview-ru.png` in the same release.
