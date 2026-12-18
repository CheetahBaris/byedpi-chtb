# AGENTS.md — бриф сессии для репозитория byedpi-chtb (движок ciadpi)

Форк `hufrea/byedpi` (движок «ciadpi»; на `main` VERSION 17.3, на ветке
`engine-upgrade` — 17.4 с M1+M2) — userspace SOCKS5/HTTP-прокси для обхода DPI.
Это рабочий репозиторий модификаций движка (план M1–M11).
Движок собирается в Android-приложении ByeByeDPI-x-tg как `libbyedpi.so`.

**Первое действие в новой сессии:** прочитать план доработок — он лежит рядом,
в этом же репозитории (локальные копии, самодостаточны):
- `docs/ENGINE_UPGRADE_PLAN.md` — рабочий план: фазы, шаги, гейты верификации,
  журнал сессий (§7 — читать последний). **Читать первым.**
- `docs/CIADPI_ENGINE_UPGRADE.md` — анализ «ciadpi vs b4», предложения M1–M6,
  §8 — ресёрч-раунд сессии 4 (PR апстрима, Android-аудит, дизайн M10).
- `docs/B4_DISCOVERY_RESEARCH.md` — ресёрч b4 (DanielLavrushin/b4), 25 семейств.
- `docs/STRATEGY_GUIDE_COMPACT.md` — компактный гайд для локальной 4B-модели
  (на английском — экономия токенов; справочник аргументов, диагностика,
  подбор стратегий; словарь = app-парсер StrategyArgs.kt).

> Канонические оригиналы — в app-репозитории
> `C:\Users\CheetahBaris\AndroidStudioProjects\ByeByeDPI-x-tg-ai\docs\` (там же
> ведётся общий журнал). Копии здесь — рабочий снапшот на время доработок движка;
> если план изменится в app-репо, синхронизировать его сюда.

## Цели работы

Более эффективные обходы DPI на Android (LTE, без root, локальный SOCKS-прокси).
Ресёрчи выполнены (b4 и zapret/tpws), список модификаций M1–M9 зафиксирован в плане.
Кратко:

- **M1 fake-mirror** (высокий): слать клон настоящего ClientHello соединения
  (randomize + смена SNI + dupsid/padencap) вместо статичного шаблона
  `packets.c::tls_data` (CH с SNI www.wikipedia.org — глобальный отпечаток).
- **M2 fake per segment** (высокий): ghost-пакет перед каждой split-частью,
  лимит повторов (аналог b4 multidisorder-combo и nfqws repeats).
- **M2.5 fix-seg**: ожидание освобождения SNDBUF между частями (Linux склеивает
  мелкие split-части, если буфер не пуст — «segmentation failed» при >2 сплитах).
- **M3 seg-delay**: паузы 20–70 мс между частями (только round 1).
- **M4 auto-триггер `ret`**: опрос TCP_INFO (`tcpi_retransmits`) — самолечение
  соединения без перезапуска.
- **M7 tamper-window**: ограничить дурение диапазоном байт/пакетов (zapret
  tamper-start/cutoff), затем passthrough.
- **M5 --mss** (TCP_MAXSEG до connect) — только Lab-эксперимент, порт 443
  (zapret предупреждает: существенно снижает скорость, осмысленно против TLS1.2).
- **M6 --udp-bg**: QUIC Initial-подобный фон с SNI соединения (шаблон из zapret
  files/fake, лицензия MIT — атрибуция).
- **M8 mod_http**: расширить с 3 режимов до ~10 (hostdot/hosttab/hostpad/domcase/
  methodspace/…) как в tpws.
- **M9**: маркерные (`marker+N`) и множественные split-позиции.
- **M10 самодиагностика/советчик**: машиночитаемые сигнатуры провалов в логах
  (`ADVICE:`) + сводка detect-триггеров; советчик — на стороне приложения
  (дизайн: `CIADPI_ENGINE_UPGRADE.md` §8.3; опора — b4 analyzeFailure).
- **M11 HRR re-desync**: повторять desync на втором ClientHello после
  HelloRetryRequest (TLS1.3); сейчас он уходит чистым → RST (апстрим PR #428).

## Жёсткие ограничения (не нарушать)

1. **Не сломать работающее**: все новые флаги opt-in; при значениях по умолчанию
   поведение байт-в-байт идентично baseline (никаких новых веток в горячем пути).
2. **Только userspace**: без root, без NFQUEUE/raw-сокетов. b4-техники уровня ядра
   (incoming-инъекции, дублирование, syn-fake, ipfrag) непереносимы — не предлагать.
3. **Совместимость CLI**: старые флаги и семантика ciadpi работают без изменений.
4. Сборка без новых предупреждений: `-std=c99 -Wall -Wextra -pedantic`.
5. **Ничего не пушить на GitHub без явной команды пользователя.**
6. Сабмодуль `hev-socks5-tunnel` в app-репозитории не трогать.

## Базовый коммит — РЕШЕНО (Фаза 0 завершена 2026-12-18)

- **Решение пользователя:** ветка `engine-upgrade` от `main` форка
  (`d541b3b`, исходники идентичны `97bdf6b` — подхватить 13 фиксов апстрима
  hufrea: `--rst`, `ssl_err`, `Fix Windows build`, `Take CONNECT target from the
  request line`, `bind addr for each group`, `Separate TCP and TLS timeout` и др.).
- Тег `baseline-engine-17.3` поставлен до первых правок.
- Сабмодуль в приложении (`app/src/main/cpp/byedpi`) пока на `ba53229` (17.3):
  после верификации Фазы 1 на устройстве — обновить gitlink и перепроверить
  baseline-стратегию.

## Репозитории и сборка

- Этот репозиторий: `https://github.com/CheetahBaris/byedpi-chtb.git` (origin),
  локально `C:\Users\CheetahBaris\source\repos\byedpi-chtb`.
- Приложение: `C:\Users\CheetahBaris\AndroidStudioProjects\ByeByeDPI-x-tg-ai`,
  ветка `autopilot-b4-style`, v2.0.17 (37), сабмодуль движка на `ba53229`.
- Продакшн-сборка движка — через app-репозиторий (NDK, не этот Makefile):
  `app/src/main/cpp/CMakeLists.txt`; JDK 21
  (`$env:JAVA_HOME="$env:USERPROFILE\.jdks\corretto-21.0.13"`),
  `.\gradlew :app:assembleRelease`;
  APK: `app/build/outputs/apk/release/app-arm64-v8a-release.apk`;
  установка: `adb install -r` (устройство b02d55cd, Redmi/MIUI V816,
  «Установка через USB» включена).
- Нативная сборка (отладка логики на Windows): `Makefile`, цель `windows`
  (GCC/MinGW, линковка `ws2_32`/`mswsock`); установлен Visual Studio 2026 (18.13.2) —
  годится для правок и сборки через MSVC/CMake (в коде есть ветки `_WIN32`,
  `win_service.c`), но каноническая проверка — только NDK-сборка.
- Интеграция новых флагов в Kotlin (Фаза 1, в app-репозитории):
  `app/src/main/java/io/github/romanvht/byedpi/lab/StrategyArgs.kt`,
  `StrategyFamilies.kt`, `PromptBuilder.kt`, `app/src/main/assets/lab_strategies.txt`.

## Цикл изменения «движок → приложение»

1. В этом репозитории: ветка `engine-upgrade` (от `main` или `ba53229` — см. выше),
   тег `baseline-engine-17.3` до первых правок.
2. Правки: `params.h` (поля параметров), `desync.c`/`extend.c`/`packets.c`/`main.c`
   (логика, флаги getopt, help-текст, VERSION 17.3 → 17.4 после Фазы 1).
3. Коммит здесь → (только по команде пользователя) `git push origin engine-upgrade`.
4. В app-репозитории: URL сабмодуля в `.gitmodules` → на форк,
   `git submodule sync app/src/main/cpp/byedpi`, `git add app/src/main/cpp/byedpi`
   (gitlink), коммит.
5. Гейт каждой фазы: NDK-сборка → установка на устройство → smoke
   (приложение запускается, baseline-стратегия работает) → A/B в AI Lab
   (success rate + KB/s, confirm 3/3) → тег `phaseN-ok`.
6. Обновить журнал сессий (§7) в `ENGINE_UPGRADE_PLAN.md` (app-репозиторий).

## Состояние (на 2026-12-18, сессия 5)

- Ветка `engine-upgrade`, VERSION **17.5** (M1+M2 + фиксы B1/W1), теги
  `baseline-engine-17.3` и `v17.5`. Ветка и теги **запушены в origin (форк)**
  по команде пользователя (сессия 5). CI: `.github/workflows/build.yml`
  (Android aarch64 CLI+so, Linux x86_64; на `v*` — GitHub Release).
- Код движка: сессия 3 — M1/M2 (`params.h`, `conev.h`, `packets.c/h`, `desync.c`,
  `extend.c`, `main.c`, README); сессия 5 — **B1** (resume-bug в `desync()`:
  `part_sent` перенесён после валидации `s`) и **W1** (wake-pipe backport PR
  hufrea/byedpi#431 + `on_cancel` будит воркер; `wake_fd` для JNI — в app-репо).
  NDK-верификация пройдена для обеих сессий (бинарь + shared lib, новых
  предупреждений нет).
- Ресёрч-раунд (сессия 4): PR-аудит апстрима, TTL/detect/кэш по коду, находки;
  `docs/STRATEGY_GUIDE_COMPACT.md` (гайд для 4B, на английском).
- **План интеграции 17.5 в app-репо:** `docs/ENGINE_INTEGRATION_PLAN.md`
  (копия в docs app-репо + AGENTS.md app-репо для новой сессии). Integration
  выполняется ОТДЕЛЬНОЙ сессией в ByeByeDPI-x-tg-ai — не в этой.
- **Не сделано:** интеграция в app-репо (gitlink на форк, Kotlin-флаги:
  `StrategyArgs` не знает `-G`, regex `-Q` только r/o/msize; JNI-запись в
  `wake_fd`; гайд 4B; гейты → тег `phase1-ok`); кандидаты движка М11/M4/M3/
  M2.5/M7/M10 — Фаза 2.
- Полевые winners (Мегафон/LTE): `-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -a1`;
  `-d 1` на мобильных сетях запрещён (всегда фейлится).
- Лицензии: ciadpi — MIT (hufrea), zapret — MIT (атрибуция при заимствовании),
  приложение — GPLv3. Конфликтов нет.

## Первые шаги в новой сессии

1. Прочитать `docs/ENGINE_INTEGRATION_PLAN.md` (план интеграции 17.5 в app-репо)
   и `docs/ENGINE_UPGRADE_PLAN.md` (§0, §7 сессия 5).
2. Здесь: `git status`, `git log --oneline -6` — ветка `engine-upgrade`,
  VERSION 17.5 в `main.c`, дерево чистое, origin содержит ветку и теги.
3. Работа с движком в этой сессии НЕ планируется (интеграция — в app-репо).
   Если пользователь просит правки движка — кандидат №1: M11 (HRR re-desync,
   дизайн + PR #428), далее M4/M3/M2.5/M7/M10 (план §4, дизайны в
   `CIADPI_ENGINE_UPGRADE.md` §8).
4. На GitHub не пушить без явной команды пользователя (ветка/теги уже запушены —
   это была команда сессии 5).