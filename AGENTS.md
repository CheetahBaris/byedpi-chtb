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

## Состояние (на 2026-12-18, сессия 4)

- Ветка `engine-upgrade`, HEAD `15838cf` (M1+M2, VERSION 17.4), тег
  `baseline-engine-17.3`. Рабочее дерево чистое. **На GitHub ничего не пушено.**
- Код движка изменён: `params.h`, `conev.h` (ghost_sent), `packets.c/h`
  (padencap_tls), `desync.c` (mirror-ветка + ghost per part), `extend.c`
  (сбросы), `main.c` (`-G/--fake-per`, `-Q mirror,dupsid,padencap`, help),
  `README.md`. NDK-верификация пройдена (clang 18, aarch64-linux-android24,
  `-Wall -Wextra -pedantic`, новых предупреждений нет).
- Ресёрч-раунд завершён: аудит PR/issues апстрима (#431 wake-pipe, #428 HRR,
  #385 validate, #408 CVE→-Y, #424 не-HTTP; #417/#427 уже в базе), механики
  TTL/detect/кэш проверены по коду. Находки: resume-bug в `desync()` (part_sent
  присваивается до проверки результата отправки — НЕ исправлен, ждёт отдельного
  решения), `-Y` без root может не работать (CVE-2026-53236).
  Детали: `ENGINE_UPGRADE_PLAN.md` §4.1 и §7 сессия 4;
  `CIADPI_ENGINE_UPGRADE.md` §8.
- Создан `docs/STRATEGY_GUIDE_COMPACT.md` — компактный гайд для локальной 4B-модели
  (на английском — экономия токенов; аргументы, диагностика, подбор, фильтрация
  по эффективности; словарь = `StrategyArgs.kt`).
- **Не сделано:** Kotlin-интеграция новых флагов в app-репо (остаток Фазы 1:
  `StrategyArgs` не знает `-G`, regex `-Q` пропускает только r/o/msize);
  верификация на устройстве (assembleRelease → установка → A/B → `phase1-ok`);
  решения по W1 (backport wake-pipe) и B1 (resume-bug).
- Полевые winners (Мегафон/LTE): `-X -I 0.0.0.0 -s1+s -d3+s -o2 -r-5+se -a1`;
  `-d 1` на мобильных сетях запрещён (всегда фейлится).
- Лицензии: ciadpi — MIT (hufrea), zapret — MIT (атрибуция при заимствовании),
  приложение — GPLv3. Конфликтов нет.

## Первые шаги в новой сессии

1. Прочитать `docs/ENGINE_UPGRADE_PLAN.md` (§0 состояние, §7 сессия 4) и
   `docs/CIADPI_ENGINE_UPGRADE.md` §8.
2. Здесь: `git status`, `git log --oneline -4` — HEAD `15838cf` (или более
   свежий docs-коммит), ветка `engine-upgrade`, дерево чистое.
3. **Завершить Фазу 1** (код движка готов): Kotlin-интеграция в app-репо
   (`StrategyArgs.kt`: `-G` + новые `-Q`; `StrategyFamilies.kt`: семейства
   FAKE_MIRROR/FAKE_PER + keyOf; `PromptBuilder.kt`; `lab_strategies.txt`) →
   NDK-сборка → `assembleRelease` → установка → smoke → A/B (baseline vs +M1
   vs +M1+M2, confirm 3/3) → тег `phase1-ok`.
4. Затем **Фаза 2** (M7+M3+M4+M2.5, плюс M11 HRR и M10 советчик) и малые фиксы:
   W1 (wake-pipe backport), B1 (resume-bug) — каждый отдельно, с тестом на
   устройстве.
5. Код не трогать без команды пользователя; на GitHub не пушить.