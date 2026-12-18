# План интеграции движка 17.5 в ByeByeDPI-x-tg-ai

> Рабочий план для следующей сессии (app-репозиторий
> `C:\Users\CheetahBaris\AndroidStudioProjects\ByeByeDPI-x-tg-ai`).
> Составлен 2026-12-18 по итогам сессии 5 в репозитории движка
> (`byedpi-chtb`, ветка `engine-upgrade`). Здесь — что сделать в приложении;
> изменения самого движка в этой сессии больше не планируются (кроме находок
> из §7 «кандидаты»), всё остальное — в app-репо.

## 0. Что готово в движке (движок НЕ требует доработок для интеграции)

Движок: форк `https://github.com/CheetahBaris/byedpi-chtb.git`, ветка `engine-upgrade`,
VERSION **17.5** (тег `v17.5`), базовый тег `baseline-engine-17.3`.

| Что | Флаги | Статус |
|---|---|---|
| M1 fake-mirror: клон настоящего ClientHello (randomize + смена SNI + dupsid/padencap) вместо шаблона wikipedia | `-Q mirror,dupsid,padencap` | готов, NDK-верифицирован |
| M2 fake-per-segment: ghost-пакет перед каждой частью (round 1, бюджет N) | `-G/--fake-per <num>` | готов, NDK-верифицирован |
| B1 resume-bug: `part_sent` присваивался до проверки результата отправки → потеря байтов части при EAGAIN/частичной отправке | — (фикс в `desync.c`) | исправлено |
| W1 wake-pipe: `epoll_wait` воркера не просыпался при остановке → «proxy already running» при перезапусках встроенного прокси | глобальный `wake_fd` (backport PR hufrea/byedpi#431) | исправлено; **требует стороны записи в JNI (§3)** |

Верификация: NDK r27 clang 18, `--target=aarch64-linux-android24`,
`-std=c99 -O2 -Wall -Wno-unused -Wextra -Wno-unused-parameter -pedantic` —
компиляция+линковка всех 7 `.c` и shared lib без новых предупреждений.
CI: `.github/workflows/build.yml` (артефакты Android aarch64 + Linux x86_64;
на тегах `v*` — GitHub Release). Дефолты 17.5 байт-в-байт совпадают с 17.3
(все новые флаги opt-in), кроме двух фиксов — они меняют поведение только
на пути ретрая отправки (там и был баг).

## 1. Подключить форк как источник движка (шаги B.2–B.5 плана движка §3)

Сейчас сабмодуль `app/src/main/cpp/byedpi` смотрит на апстрим `hufrea/byedpi`
и закреплён на `ba53229` (17.3).

1. В app-репозитории: `git config -f .gitmodules submodule.byedpi.url
   https://github.com/CheetahBaris/byedpi-chtb.git` → коммит `.gitmodules`.
2. `git submodule sync app/src/main/cpp/byedpi`.
3. Внутри сабмодуля: `git remote rename origin upstream; git remote add origin
   https://github.com/CheetahBaris/byedpi-chtb.git`; `git fetch origin`;
   `git checkout <sha ветки engine-upgrade / тег v17.5>`.
4. В app-репозитории: `git add app/src/main/cpp/byedpi` (gitlink) → коммит.
5. Проверка: `app/src/main/cpp/CMakeLists.txt` не меняется (те же 7 `.c` +
   `byedpi-jni.c` + `hev-jni.c`); собрать `:app:assembleRelease` (JDK 21:
   `$env:JAVA_HOME="$env:USERPROFILE\.jdks\corretto-21.0.13"`).

Риск: минимальный — исходники те же + 13 фиксов апстрима (они уже в базе 17.5)
+ M1/M2/фиксы. Если сабмодули на Windows доставят неудобства — запасной вариант
A (вендоринг: deinit + vendor sources) описан в плане движка §3.

## 2. Kotlin-интеграция новых флагов (остаток Фазы 1)

Gap-анализ (проверено по коду app-репо):

- `lab/StrategyArgs.kt`:
  - `'G'` нет в `WITH_ARG` → `-G 3` отклоняется как «неизвестная опция»;
  - `LONG` не содержит `"fake-per"` → `--fake-per` отклоняется;
  - regex `-Q` = `([ro]+)?(,?msize=-?\d+)?` пропускает только `r/o/msize`;
    движок 17.5 также принимает `mirror`, `dupsid`, `padencap`, `rand`, `orig`.
    Расширить regex (аддитивно; старые стратегии парсятся идентично),
    нормализовать порядок модификаторов для дедупликации кэша.
- `lab/StrategyFamilies.kt`:
  - добавить семейства `FAKE_MIRROR` (`-f-1 -Q mirror[,dupsid][,padencap]`) и
    `FAKE_PER` (`-G 2..4` поверх рабочей формулы) в каталог;
  - `familyOf`: `-Q` с mirror-битом → FAKE_MIRROR (раньше проверяется раньше
    FAKE_TTL); `-G` → FAKE_PER;
  - `keyOf`: учитывать `-G` и набор `-Q`-модификаторов (иначе кэш задвоит
    или склеит разные техники).
- `lab/PromptBuilder.kt` (CORE): секция SYNTAX — добавить `-G <num>` и новые
  `-Q`-модификаторы с rationale (mirror убирает глобальный отпечаток fake;
  dupsid/padencap меняют размер/SID фейка).
- `assets/lab_strategies.txt`: добавить пресеты, например:
  - `-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -a1 -G2` (M2 поверх winners);
  - `-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -a1 -f-1 -Q mirror,dupsid -t5` (M1);
  - `-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -f-1 -G3 -Q mirror -t4` (M1+M2).
- Регрессия: существующие стратегии из `lab_strategies.txt` и winners-кэша
  парсятся байт-в-байт как раньше (тесты `WinnersCacheTest`, `LabVerdictsTest`,
  парсинг StrategyArgs — добавить кейсы `-G`/новых `-Q`).

## 3. JNI: сторона записи wake_fd (активирует W1)

W1 в движке даёт read-end wake-pipe и глобальный `int wake_fd` (не static).
Сторона записи — в app-репо:

- В `app/src/main/cpp/byedpi-jni.c` (или там, где located nativeStop/nativeForceClose):
  после остановки движка писать один байт в wake-pipe:
  `extern int wake_fd; if (wake_fd >= 0) { char w = 'w'; write(wake_fd, &w, 1); }`
  (write из JNI-потока; асинхронность не критична — event только будит epoll).
- Прогон-тест: 30+ циклов start/stop/force-close из Lab (или adb-скрипта) —
  движок должен корректно перезапускаться, без «proxy already running».
  Апстрим-автор проверил этот патч на планшете (38+ циклов); у нас свой JNI —
  проверить обязательно.
- Сигналы: движок сам будит воркер в `on_cancel` (SIGINT/SIGTERM) — для JNI
  это не используется, но и не мешает.

## 4. Гайд для локальной 4B-модели

- `docs/STRATEGY_GUIDE_COMPACT.md` (в движке; копия в app-репо после синка) —
  встроить как базу знаний по умолчанию (поле Lab «база знаний» /
  `PromptBuilder.DEFAULT_KB`) или как asset.
- Гайд сейчас **запрещает** `-G` и новые `-Q`-модификаторы («приложение их не
  принимает») — после шага 2 этот запрет снять и добавить флаги в справочник.
  Пока интеграция не сделана — гайд остаётся в текущем виде (иначе модель
  будет жечь лимит раунда на отбраковку кандидатов).

## 5. Гейты верификации (порядок не менять)

1. `assembleRelease` (JDK 21) — без ошибок/новых предупреждений NDK.
2. `adb install -r` на устройство b02d55cd → smoke: приложение запускается,
   baseline-стратегия (`-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -a1`) работает.
3. A/B в AI Lab (Мегафон/LTE): baseline vs +M1 vs +M1+M2 — success rate по
   сайтам, KB/s, confirm 3/3; отдельно прогон с `-G` и `-Q mirror`.
4. Длинная сессия (видео): throughput после round 1 не проседает (M2 только
   round 1 — должно быть так и есть).
5. Прогон wake-pipe (30+ циклов перезапуска) — §3.
6. Тег `phase1-ok` в app-репо; обновить журнал §7 `ENGINE_UPGRADE_PLAN.md`
   (каноническая копия в app-репо).

## 6. Кандидаты движка на будущее (после Фазы 1; не в этой сессии)

По убыванию пользы (дизайны — в `ENGINE_UPGRADE_PLAN.md` §4 и
`CIADPI_ENGINE_UPGRADE.md` §8):

- **M11 HRR re-desync** — desync только round 1; после HelloRetryRequest
  (TLS1.3) второй ClientHello уходит чистым → RST на SNI-DPI (примеры:
  Discord, Cloudflare с X25519MLKEM768). Апстрим PR #428 (open): повторять
  desync группы на HRR-раундах, пропуская CCS (`tls_ccs_len`). Сейчас частично
  выражается через `-R 1-2`, но без учёта CCS и с риском для round 2+.
- **M4 auto-триггер `ret`** — опрос TCP_INFO (`tcpi_retransmits`) → самолечение
  соединения при «жуёт» (потери без RST).
- **M3 seg-delay** (20–70 мс между частями, round 1) и **M2.5 fix-seg**
  (ожидание освобождения SNDBUF) — надёжность сплитов при >2 частях.
- **M7 tamper-window** — ограничить дурение диапазоном байт/пакетов.
- **M10 самодиагностика** — `ADVICE:`-строки в логах + сводка detect-триггеров
  (дизайн: `CIADPI_ENGINE_UPGRADE.md` §8.3); советчик на стороне Lab.
- **M5 --mss / M6 --udp-bg / M8 mod_http / M9 markers** — эксперименты через
  Lab-sweep.

## 7. Ограничения (напоминание)

1. Не сломать работающее: новые флаги opt-in; дефолты = поведение 17.3.
2. Только userspace (без root); ядерные техники b4 не переносимы.
3. CLI-совместимость: старые флаги и семантика работают без изменений.
4. Сборка без новых предупреждений (`-Wall -Wextra -pedantic`).
5. **Ничего не пушить на GitHub без явной команды пользователя.**
6. Сабмодуль `hev-socks5-tunnel` не трогать.
7. `-d 1` на мобильных сетях не предлагать/не использовать (0/36 в поле).
