# FreeForGem 1.8.16 — release notes

English first, Русский below. Released together with the dashboard FFGD 0.4.7 ([ffgd-releases](https://github.com/pepsykolya/ffgd-releases/releases/tag/v0.4.7)).

SHA-256 of the packages: the file `SHA256SUMS` of the [release](https://github.com/pepsykolya/FreeForGem/releases/tag/v1.8.16).


**FreeForGem 1.8.16** - a new Pearl kernel: faster and lower power on NVIDIA 30-series cards and the RTX 4070 Ti at the same clocks; after an update the rig comes back to what it was running; the miner's table shows the offset that is really on the card.

- **New Pearl kernel:** Pearl on NVIDIA 30-series cards and on the RTX 4070 Ti is faster and draws less power at the same clocks. Nothing to configure: the miner picks the new kernel by itself.
  - Measured on a pool, same miner, same clocks, before -> after:
    - RTX 3070, core 1560 MHz, memory 810 MHz: 70.5 -> 72.1 TH/s, 108 -> 99 W;
    - RTX 3080, 1560 / 810 MHz: 104.2 -> 106.4 TH/s, 187 -> 169 W;
    - RTX 4070 Ti, 2520 / 810 MHz: 149.1 -> 151.3 TH/s, 172 -> 152 W.
  - Runs of 10-12 minutes per card; power as reported by the driver.
  - Undervolt auto-tuning (`--auto-uv`) and a manual offset (`--uv-offset`) with the new kernel were checked on a rig of four RTX 3070 cards after an update through FFGD (driver 595): after tuning 72.2 TH/s per card at 78-87 W.
  - Check: the miner's log says at start which Pearl kernel each card runs.
  - Switch: the environment variable `FFG_PEARL_V4=0` brings back the previous Pearl kernel (for example, if a card shows verification errors or a lower hashrate after the update). Linux: `export FFG_PEARL_V4=0` before the start. Windows: this version still runs the previous kernel there, so there is nothing to switch. HiveOS: this version has no switch in the flight sheet.

- **Limits of the new kernel:**
  - 20-series and CMP cards (Turing) keep the previous kernel; nothing changes for them.
  - 40-series cards other than the RTX 4070 Ti keep the previous kernel.
  - Windows: this version runs the previous kernel.
  - Tested on NVIDIA drivers 580, 595 and 610. On drivers 525-579 the gain is not confirmed; if a driver does not accept the new kernel, the miner says so in its log and mines with the previous one.
  - Measured: RTX 3070, RTX 3080, RTX 4070 Ti; on the RTX 3080 Ti the new kernel is 2 % faster, its power at an equal offset was not measured. The other 30-series cards get the new kernel but were not measured.

- **After an update the rig comes back to what ran before it:** a third-party miner started from FFGD continues after an FFG update with the same job, end time and overclock; a miner you stopped from FFGD stays stopped, also after a reboot.
  - An update is confirmed as soon as the rig mines again, and is no longer rolled back because a third-party miner did not start; it is rolled back only when FFG itself does not start. If the third-party miner did not come back, its status says why (FFGD 0.4.7 shows it).

- **The miner's table:**
  - **OFFSET shows what is on the card.** When a card's core offset was set from outside (the HiveOS overclock, another tool) while auto-tuning stood down on it, the column shows the real value, in yellow, marked «set outside»; warnings about an offset that is no longer in force are not shown.
  - **The farm key in the «args» line** shows its start and end only, so a screenshot of the table does not carry the whole key. The wallet is shown in full, as before.

- **For AI agents:** `update_note` in the third-party miner status of ffgd-link says why a miner did not come back after an update; everything else is available through ffgd-link as before - the owner's roles and approval, each action in the rig's action log, updates and settings that roll back by themselves if the rig does not start hashing; the link works through any NAT, without a public IP or a VPN.

**Not checked live in this release:** the «set outside» mark of the OFFSET column is checked by tests only. The Windows package was run on one RTX 3070 after an update through FFGD (the previous Pearl kernel, a saved undervolt profile, shares accepted); a fresh undervolt tuning was not run on Windows with this build.

Works with FFGD 0.4.7 (the new parts) and with older FFGD (as before).

**Telegram:** English chat (manuals, how-tos, questions) https://t.me/freeforgem_en , Russian chat https://t.me/freeforgem_ru , news channel https://t.me/freeforgem

---

**RU.** FreeForGem 1.8.16 — новое ядро Pearl: быстрее и экономичнее на картах NVIDIA 30-й серии и RTX 4070 Ti при тех же частотах; после обновления риг возвращается к тому, что на нём работало; таблица майнера показывает оффсет, который реально стоит на карте.

- **Новое ядро Pearl:** Pearl на картах NVIDIA 30-й серии и на RTX 4070 Ti стал быстрее и экономичнее при тех же частотах. Ничего настраивать не нужно: майнер выбирает новое ядро сам.
  - Измерено на пуле, тот же майнер, те же частоты, до -> после:
    - RTX 3070, ядро 1560 МГц, память 810 МГц: 70,5 -> 72,1 TH/s, 108 -> 99 Вт;
    - RTX 3080, 1560 / 810 МГц: 104,2 -> 106,4 TH/s, 187 -> 169 Вт;
    - RTX 4070 Ti, 2520 / 810 МГц: 149,1 -> 151,3 TH/s, 172 -> 152 Вт.
  - Прогоны по 10–12 минут на карту; мощность — по показаниям драйвера.
  - Автоподбор андервольта (`--auto-uv`) и ручной оффсет (`--uv-offset`) с новым ядром проверены на риге из четырёх RTX 3070 после обновления через FFGD (драйвер 595): после подбора 72,2 TH/s на карту при 78–87 Вт.
  - Проверка: журнал майнера при старте пишет, на каком ядре Pearl работает каждая карта.
  - Выключатель: переменная окружения `FFG_PEARL_V4=0` возвращает прежнее ядро Pearl (например, если после обновления на карте появились ошибки проверки или упал хешрейт). Linux: `export FFG_PEARL_V4=0` перед запуском. Windows: в этой версии там работает прежнее ядро, переключать нечего. HiveOS: выключателя из полётного листа в этой версии нет.

- **Ограничения нового ядра:**
  - Карты 20-й серии и CMP (Turing) работают на прежнем ядре, для них ничего не меняется.
  - Остальные карты 40-й серии, кроме RTX 4070 Ti, работают на прежнем ядре.
  - Windows: в этой версии работает прежнее ядро.
  - Проверено на драйверах NVIDIA 580, 595 и 610. На драйверах 525–579 выигрыш не подтверждён; если драйвер не принимает новое ядро, майнер сообщает об этом в журнале и работает на прежнем.
  - Измерены RTX 3070, RTX 3080, RTX 4070 Ti; на RTX 3080 Ti новое ядро быстрее на 2 %, мощность при равном оффсете не измерялась. Остальные карты 30-й серии получают новое ядро, но не измерялись.

- **После обновления риг возвращается к тому, что работало до него:** сторонний майнер, запущенный из FFGD, после обновления FFG продолжает то же задание с тем же сроком и разгоном; майнер, который вы остановили из FFGD, остаётся остановленным, в том числе после перезагрузки.
  - Обновление подтверждается, как только риг снова майнит, и больше не откатывается из-за того, что сторонний майнер не запустился; откат остаётся только на случай, когда не запускается сам FFG. Если сторонний майнер не вернулся, его статус говорит почему (FFGD 0.4.7 это показывает).

- **Таблица майнера:**
  - **OFFSET показывает то, что стоит на карте.** Если оффсет ядра задан извне (разгон HiveOS, другая программа), а автоподбор на этой карте отступил, столбец показывает реальное значение, жёлтым, с пометкой «set outside»; предупреждения об оффсете, который уже не действует, не показываются.
  - **Ключ фермы в строке «args»** показывается началом и концом, чтобы снимок таблицы не содержал ключ целиком. Кошелёк показывается полностью, как раньше.

- **Для ИИ-агентов:** `update_note` в статусе стороннего майнера ffgd-link говорит, почему майнер не вернулся после обновления; остальное доступно через ffgd-link как раньше — роли и одобрение владельца, каждое действие в журнале рига, обновления и настройки, которые сами откатываются, если риг не начал хешировать; связь работает через любой NAT, без белого IP и VPN.

**Вживую в этом выпуске не проверено:** пометка «set outside» в столбце OFFSET проверена только тестами. Windows-пакет запускался на одной RTX 3070 после обновления через FFGD (прежнее ядро Pearl, сохранённый профиль андервольта, шары приняты); новый подбор андервольта на Windows с этой сборкой не запускался.

Работает с FFGD 0.4.7 (новые возможности) и со старыми FFGD (как раньше).

**Telegram:** английский чат (инструкции, вопросы) https://t.me/freeforgem_en , русский чат (мануалы, инструкции, вопросы) https://t.me/freeforgem_ru , канал новостей https://t.me/freeforgem
