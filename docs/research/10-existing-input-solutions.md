[← 9. Академическое письмо и предложение Имрана](09-orthography-and-speaker-layout.md) · [Содержание](README.md) · [11. Словари и лексические базы данных →](11-dictionaries.md)

# 10. Существующие решения для ввода арчинского текста

Все проверки выполнены 2026-11-24 без авторизации: `git ls-remote` и blobless-клоны без checkout, публичные API (GitHub, Keyman, GitLab, iTunes Search, Wayback CDX), загрузка страниц, один просмотр страницы игры во встроенном браузере. Метки достоверности в этом разделе: **подтверждено** (проверено по первоисточнику), **вывод (не проверено)**, **не найдено** (с указанием, где искали), **не проверено / открыть не удалось**.

Короткий итог. Ни на одной проверенной платформе нет готовой клавиатуры или раскладки для набора арчинского текста практической кириллицей. Прямо для арчинского сделаны только два академических артефакта. Первый — раскладка Keyman 6.2 «Archi 2.2» (LangueDOC, МГУ, 2007, Windows), но она вводит латинскую транскрипцию, а из кириллицы только палочку. Второй — экранная клавиатура игры Archidle (Surrey Morphology Group, 2022, веб): урезанный ЙЦУКЕН и одна клавиша палочки. В обоих репозиториях Agisight арчинского нет совсем.

## 10.1. Сводная таблица проверенных решений и кандидатов

Условные обозначения в столбце «Итог»: **есть** — решение существует и относится к арчинскому; **частично** — покрывает часть арчинских знаков или сделано для другого языка либо для другой системы записи; **не найдено** — с указанием, где искали; **не проверено**.

| Категория | Решение / кандидат | Платформа | Автор / издатель | URL | Ревизия / дата | Орфография | Полнота | Ввод особых сочетаний | Палочка | Итог |
|---|---|---|---|---|---|---|---|---|---|---|
| iOS: системные клавиатуры Apple | Список языков iOS/iPadOS | iOS, iPadOS | Apple | [apple.com/ios/feature-availability](https://www.apple.com/ios/feature-availability/) | загружено 2026-11-24 | — | — | — | — | **не найдено**: нет слов «Archi», «Avar», «Chechen»; из языков региона только «Ingush» (и «Sakha») |
| iOS: открытые данные раскладок | `Agisight/ios-system-keyboard` | данные для iOS / macOS / CLDR | Agisight, проект «Apple Keyboards for All» | [github.com/Agisight/ios-system-keyboard](https://github.com/Agisight/ios-system-keyboard) | HEAD `86e000a966d5d5aa5282617d5f6d90c69890e8db` (2026-11-11); локальная копия `83e037e100a00d077ebfd54a806c8616b008091a` | аварская и др. кириллица | для арчинского — ничего; аварская раскладка даёт частичное совпадение знаков | 3 ряда — по буквам; 4 ряда — клавиши-диграфы и долгие нажатия | U+04CF / U+04C0 по регистру (в аварских файлах) | **не найдено** (арчинского нет; подробно в 10.2) |
| iOS: сторонние приложения App Store | Поиск по App Store | iOS | — | [iTunes Search API, «арчинский», ru](https://itunes.apple.com/search?term=%D0%B0%D1%80%D1%87%D0%B8%D0%BD%D1%81%D0%BA%D0%B8%D0%B9&entity=software&country=ru) | 2026-11-24 | — | — | — | — | **не найдено**: «арчинский», «арчинская клавиатура» — 0 в us и ru; «archi keyboard» — 23/0, «archi language» — 24/2, среди них нет ни одного приложения про арчинский |
| iOS: сторонние аварские клавиатуры (чужой язык) | «Avar Keyboard / Авар Клавиатура» (id6807528121), «Avar.me» (id6782280983) | iOS | сторонние разработчики | [apps.apple.com … id6807528121](https://apps.apple.com/us/app/avar-keyboard/id6807528121) | id6807528121: обновление 2026-10-20 | аварская кириллица | не изучалось | не изучалось | не изучалось | **не проверено**; найдены только для сравнения |
| Android / iOS: Gboard | Официальный список языков Gboard | Android, iOS | Google | [support.google.com/gboard/answer/6380730](https://support.google.com/gboard/answer/6380730) | список считан целиком 2026-11-24 (~908 строк) | — | — | — | — | **не найдено** (строки «Archi» нет). Из языков региона есть Abkhaz, Adyghe, **Avar**, Chechen, Dargwa, Ingush, Kabardian, Karachay-Balkar, Kumyk, Lak, Lezgian (Azerbaijan), Lezgian (Russia), Ossetian, Tabasaran; нет Aghul, Rutul, Tsakhur, Nogai, Abaza |
| Android / iOS: Gboard «Avar» (чужой язык) | Аварская клавиатура Gboard | Android, iOS | Google | там же | — | аварская кириллица | не проверялось | не проверялось | не проверялось | **не проверено** (раскладка на устройстве не смотрелась) |
| Android / iOS: Microsoft SwiftKey | Официальный список языков | Android (700+ языков), iOS (600+) | Microsoft | [support.microsoft.com … swiftkey-keyboard](https://support.microsoft.com/en-us/swiftkey-keyboard/what-languages-are-currently-supported-for-microsoft-swiftkey-keyboard) | 2026-11-24 | — | — | — | — | **не найдено**: «Archi» — 0; «Avar» только внутри «Bavarian». Есть Adyghe, Aghul, Chechen, Ingush, Kabardian, Kumyk, Lak, Lezgian, Ossetic, Rutul, Tabasaran, Tsakhur |
| Android / iOS: Яндекс Клавиатура | Список языков в App Store и Google Play | Android, iOS | Яндекс | [App Store id1053139327](https://apps.apple.com/ru/app/id1053139327), [Google Play](https://play.google.com/store/apps/details?id=ru.yandex.androidkeyboard&hl=ru) | 2026-11-24 | — | — | — | — | **не найдено**: 72 пункта в App Store, «70 языков» в Google Play; ни арчинского, ни аварского, ни других дагестанских |
| Android: Google Play | Поиск по магазину | Android | — | [play.google.com/store/search?q=арчинский](https://play.google.com/store/search?q=%D0%B0%D1%80%D1%87%D0%B8%D0%BD%D1%81%D0%BA%D0%B8%D0%B9&c=apps) | 2026-11-24 | — | — | — | — | **не найдено (с оговоркой)**: в первых 30 результатах по «арчинский», «арчинская клавиатура», «archi keyboard» нет пакетов, относящихся к арчинскому; проверялись идентификаторы пакетов, не описания |
| macOS | Официальный список источников ввода; пользовательские `.keylayout` | macOS | — | — | — | — | — | — | — | **не проверено**: официальная страница-список не открывалась; `.keylayout` специально не искались (общие поиски по GitHub и вебу их не дали). В `ios-system-keyboard` у аварского есть `ava-macos.yaml`, по существу не разбирался |
| Windows: системные раскладки | «Windows keyboard layouts» | Windows | Microsoft | [learn.microsoft.com … windows-keyboard-layouts](https://learn.microsoft.com/en-us/globalization/windows-keyboard-layouts) | 2026-11-24 | — | — | — | — | **не найдено**: нет «Archi» и «Avar»; из кириллических языков РФ есть Bashkir, Sakha, Tatar. Раскладки MSKLC специально не искались |
| Windows: академическая раскладка | Keyman «Archi 2.2» (LangueDOC) | Windows, Tavultesoft Keyman 5.0+ (собрано в 6.2.178.0) | LangueDOC, МГУ; в пакете Author «A. Arkhipov» | [ARCHI-KEY.zip](https://www.philol.msu.ru/~languedoc/tools/ARCHI-KEY.zip) | исходник 2007-02-20; файл на сервере 2007-05-06 | латинская транскрипция «МГУ-лат» | для транскрипции — рабочий набор; для практической кириллицы — только палочка | сочетания Shift / Alt / Ctrl+Alt, контекстные правила, комбинируемые диакритики | U+04C0 на клавише `\` | **есть, но не для кириллицы** (подробно в 10.4) |
| Linux / XKB | xkeyboard-config | Linux | freedesktop.org | [rules/base.xml](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config/-/blob/f4d3ed8bb830e4b695408fe1df5b3cb038b97926/rules/base.xml), [symbols/ru](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config/-/blob/f4d3ed8bb830e4b695408fe1df5b3cb038b97926/symbols/ru) | master `f4d3ed8bb830e4b695408fe1df5b3cb038b97926` (2026-11-06) | — | — | — | — | **не найдено**: в `base.xml`, `base.extras.xml`, `symbols/ru` нет `aqc`, `Archi`, `Avar`/`ava`; из северокавказских есть только «Abkhazian (Russia)» и осетинские варианты |
| Linux / XKB (общекириллическая) | `ru(prxn)`, «Russian (Polyglot and Reactionary)» | Linux | xkeyboard-config | [symbols/ru](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config/-/blob/f4d3ed8bb830e4b695408fe1df5b3cb038b97926/symbols/ru) | тот же коммит | общекириллическая | только палочка, на 5–6 уровнях клавиши `й` | уровни клавиатуры | U+04CF / U+04C0 | **частично** (раскладка не арчинская и не аварская, `popularity="exotic"`) |
| Unicode CLDR: раскладки | `keyboards/3.0` и старый формат | все | Unicode Consortium | [cldr/keyboards/3.0](https://github.com/unicode-org/cldr/tree/278ae1327d7796d5e799c5be2579cf0581eb6973/keyboards/3.0), [release-43/keyboards](https://github.com/unicode-org/cldr/tree/release-43/keyboards) | `main` = `278ae1327d7796d5e799c5be2579cf0581eb6973` (2026-11-24); тег `release-43` | — | — | — | — | **не найдено**: в `keyboards/3.0` 13 файлов, нет ни `aqc`, ни `av`; в старом формате (android 175, chromeos 55, osx 137, windows 209, und 30 файлов) нет префиксов `aqc`, `av-`/`ava`, `ce-` |
| Unicode CLDR: локаль | `common/main/aqc.xml`, `seed/main/aqc.xml` | — | Unicode Consortium | [cldr/common/main](https://github.com/unicode-org/cldr/tree/278ae1327d7796d5e799c5be2579cf0581eb6973/common/main) | тот же коммит | — | — | — | — | **не найдено**: оба адреса — HTTP 404 (и `common/main/av.xml` — 404) |
| Keyman: каталог SIL | Поиск в каталоге keyman.com | все платформы Keyman | SIL | [api.keyman.com/search/2.0?q=l:id:aqc](https://api.keyman.com/search/2.0?q=l:id:aqc), [q=archi](https://api.keyman.com/search/2.0?q=archi) | 2026-11-24 | — | — | — | — | **не найдено**: `l:id:aqc`, `archi`, `l:archi` — по 0; также 0 для `l:id:av`, `avar`, `l:id:ava`, `palochka`, `dagestan`, `l:id:lez`, `l:id:lbe`, `l:id:dar`; `caucasian` → только `caucasian_albanian` (другое письмо) |
| Keyman: общекириллическая | «Kreative SuperCyrillic» (`kreative_supercyrillic`) | Windows, macOS, Linux, iOS, Android, веб | Kreative Software | [api.keyman.com/keyboard/kreative_supercyrillic](https://api.keyman.com/keyboard/kreative_supercyrillic) | v1.1, 2024-03-21, MIT | общекириллическая | заявленные языки `az-ru, be, bs-cyrl, bg, ce, ru, sah, sr, uk, uz-cyrl` — `aqc` нет | не изучалось | не изучалось | **не относится к арчинскому** |
| Академические инструменты | Экранная клавиатура Archidle | веб | Surrey Morphology Group | [smg-wordle.co.uk/?length=4&language=Archi](https://smg-wordle.co.uk/?length=4&language=Archi); [github.com/XachaB/smg-wordle](https://github.com/XachaB/smg-wordle) | HEAD `ba190a43388fad86d7e5b0b1a177a4e5ab6b3601`, последний push 2022-03-08 | кириллица словаря Суррея без ударений | **частично**: 28 буквенных клавиш, нет `ф ы э я ю ё`, нет регистра, цифр, пунктуации | диграфы по буквам, одна ячейка = один символ | надпись U+04C0, вводится U+04CF | **есть, игровая** (подробно в 10.5) |
| Академические инструменты | Буквенный указатель онлайн-словаря Суррея | веб | Surrey Morphology Group | [smg.surrey.ac.uk/archi-dictionary](https://www.smg.surrey.ac.uk/archi-dictionary/) | загружено 2026-11-24 | кириллица словаря и «IPA» | не средство ввода: 83 плитки начальных единиц | графема целиком = одна плитка | латинская `I` U+0049 | **навигационный указатель, не клавиатура** (подробно в 10.5) |
| Клавиатуры, сделанные сообществом | — | любая | — | — | — | — | — | — | — | **не найдено** в магазинах приложений, на GitHub и в веб-поиске (см. строки выше и ниже). Альтернативная арчинская раскладка, присланная в виде скриншотов, рассматривается в другом разделе отчёта |
| Методы ввода и транслитерация | Онлайн-клавиатуры Lexilogos | веб | Lexilogos | [lexilogos.com/keyboard](https://www.lexilogos.com/keyboard/index.htm) | 2026-11-24 | — | — | — | — | **не найдено**: нет «Archi» и «Avar»; из языков региона есть Abkhaz, Chechen, Ingush, Ossetian. Конвертеры-транслитераторы для арчинского отдельно не искались — **не проверено** |
| Методы ввода | ScriptSource и прочие ресурсы SIL, кроме каталога Keyman | — | SIL | — | — | — | — | — | — | **не проверено** |
| Приложения для изучения языка и словари | Freelang Archi-English dictionary | Windows; общее Android-приложение Freelang (`com.inssio.freelang`); онлайн | Freelang | [freelang.net/dictionary/archi.php](https://www.freelang.net/dictionary/archi.php) | первая загрузка 2009-06-08, обновление 2014-03-21 | не проверено (онлайн-версия не просматривалась) | 659 слов archi→English, 565 English→archi | клавиатуры и средств ввода нет | не установлено | **словник, не средство ввода** |
| Приложения для изучения языка; боты | Учебные, словарные приложения, Telegram-боты | iOS, Android, Telegram | — | [пример выдачи](https://www.smg.surrey.ac.uk/archi-dictionary/) | 2026-11-24 | — | — | — | — | **не найдено** в App Store, Google Play (см. выше) и общем веб-поиске; внутри самого Telegram и в соцсетях не искали |
| Публичные репозитории GitHub | Поиск `search/repositories` | — | — | [github.com/search?q=арчинская+клавиатура](https://github.com/search?q=%D0%B0%D1%80%D1%87%D0%B8%D0%BD%D1%81%D0%BA%D0%B0%D1%8F+%D0%BA%D0%BB%D0%B0%D0%B2%D0%B8%D0%B0%D1%82%D1%83%D1%80%D0%B0&type=repositories) | 2026-11-24 | — | — | — | — | **не найдено**: «арчинская клавиатура», «арчинская раскладка», «арчинский», «арчинский язык» — 0; «aqc keyboard» → 1 (аппаратная клавиатура AQChron); «archi aqc» → 1 (не относится); «archi keyboard» → 54, первые 15 ложные; «archi language» (1509) и «archi dictionary» (93) — в первых 15 ложные; «archidle» → 1 (посторонняя игра). Поиск по коду не выполнялся (требует авторизации) |
| Корпусные данные для раскладок | `Agisight/rf-keyboard-corpora` | данные | Agisight | [github.com/Agisight/rf-keyboard-corpora](https://github.com/Agisight/rf-keyboard-corpora) | HEAD `cd7a94ee8318b1abb7690b93755242fd73aaf1b5` (2026-11-11) | кириллица 53 других языков | для арчинского — ничего | у аварского: долгое нажатие на базовой русской букве | U+04C0 (в кавказских файлах) | **не найдено** (подробно в 10.3) |
| Архивные проекты | Wayback Machine | веб | Internet Archive | [снимок Archidle](http://web.archive.org/web/20260510054300/https://smg-wordle.co.uk/), [снимок LangueDOC Tools](http://web.archive.org/web/20251212163552/http://www.philol.msu.ru/~languedoc/eng/help/tools.php) | Archidle: 2022-03-03…2026-05-10, 23 помесячные записи; `ARCHI-KEY.zip`: 6 записей, 2012-03-24…2025-11-27 | — | — | — | — | **проверено только наличие снимков двух известных решений**; полнотекстового поиска «исчезнувших» проектов нет — **не проверено** |
| Раскладки в научных публикациях | Предложения по расположению клавиш | — | — | [LangueDOC, алфавит](https://www.philol.msu.ru/~languedoc/eng/archi/alphabet.php) | 2026-11-24 | — | — | — | — | **не найдено**: веб-поиск даёт только страницы LangueDOC и словарь Суррея. Единственное авторское обоснование клавиатуры — запись в блоге SMG об Archidle. Печатные работы (Кибрик и др. 1977; Chumakina et al. 2007) на предмет рекомендаций по набору не открывались |

Источники всех строк — разделы 1–6 заметок о клавиатурах; ссылки приведены в самих строках.

## 10.2. Репозиторий `Agisight/ios-system-keyboard`

**URL:** <https://github.com/Agisight/ios-system-keyboard>. Лицензия MIT, «Copyright (c) 2025 Agisight» ([LICENSE](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/LICENSE)). Автор проекта «Apple Keyboards for All» назван в README.

**Ревизии (подтверждено).**

| Копия | Ветка | SHA | Дата коммита | Сообщение | Файлов |
|---|---|---|---|---|---|
| Удалённый HEAD (`git ls-remote`, 2026-11-24) | `main` | `86e000a966d5d5aa5282617d5f6d90c69890e8db` | 2026-11-11T02:52:24-08:00 | «Merge pull request #50 from Agisight/add-circassian-ady-kbd» | 224 |
| Удалённая вторая ветка | `abq-support` | `5069b69ec87094ecea8341b4d5351781d9695d1f` | 2026-04-28 | «Add Abaza (abq) layout data» | — |
| Локальная копия, только чтение | `main` | `83e037e100a00d077ebfd54a806c8616b008091a` | 2026-03-11T12:13:41-07:00 | «Update README.md» | 93 (202 коммита) |

Локальная копия отстаёт от GitHub на восемь месяцев. Она только читалась: ничего не изменялось, не собиралось и не запускалось ([коммит 83e037e](https://github.com/Agisight/ios-system-keyboard/commit/83e037e100a00d077ebfd54a806c8616b008091a), [коммит 86e000a](https://github.com/Agisight/ios-system-keyboard/commit/86e000a966d5d5aa5282617d5f6d90c69890e8db)).

**Что в репозитории (подтверждено).** README описывает его так: «This repository contains layout data for any languages. For example, the Tuvan Cyrillic keyboard, designed for integration with Apple Keyboard, Unicode CLDR, and related input systems». Просмотрщик `dist/ios-keyboards.html` заявлен как «47 layout profiles across 23 Indigenous and minority languages of Russia» ([README.md](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/README.md)). Данные хранятся в YAML по языкам: `layout/{iso}/{iso}-3-rows.yaml` (основная трёхрядная раскладка для iPhone и двух вариантов iPad), `{iso}-4-rows.yaml`, `{iso}-longpress.yaml` (долгие нажатия: базовый символ → строка альтернатив), `{iso}-macos.yaml` (физическая клавиатура), `{iso}-keynames.yaml` (переводы служебных клавиш). Внутри: `displayNames`, `ABC/abc`, `iOS: primary | iPad-9in | iPad-12in → layers: default, shift, symbols-1, symbols-2`, `deadKeys`, `longpress`, `keyNames`. Скрипты сборки: `scripts/build.py`, `build_ldml.py`, `build_keylayout.py`, `gen_svg.py`. Словарей, корпусов и частот в репозитории нет ([LANGUAGE_GUIDE.md](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/LANGUAGE_GUIDE.md)).

**Языки (подтверждено).**
- Локальная копия (83e037e), папки `layout/<код>/`: `ava` (аварский), `bak`, `chv`, `kom`, `oss`, `rus`, `tat`, `tyv`, `xal`, `xdq` (кайтагский) и отдельные файлы `layout/sjd.yaml`, `layout/tyv-old.yaml` ([layout @83e037e](https://github.com/Agisight/ios-system-keyboard/tree/83e037e100a00d077ebfd54a806c8616b008091a/layout)).
- Удалённый HEAD (86e000a), 28 папок: `abk`, `abq` (только README и `abq-keynames.yaml`, раскладки в `main` нет), `ady`, `alt`, `ava`, `bak`, `bua`, `che`, `chv`, `dar`, `gag`, `gld`, `kaz`, `kbd`, `kjh`, `kom`, `lez`, `mhr`, `oss`, `rus`, `sah`, `tat`, `tle`, `tyv`, `udm`, `ulc`, `xal`, `xdq`. Кода `aqc` нет ([layout @86e000a](https://github.com/Agisight/ios-system-keyboard/tree/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout)).

**Что есть для арчинского: ничего (не найдено).**
- Локальная копия: `grep -rniI` по всем файлам вне `.git` — `aqc` 0, `archi` 0, `арчин`, `Арчиб`, `арчи` 0. Среди имён файлов одно ложное совпадение (`keyNames/return/search.png`). `git log --all -i --grep 'aqc|archi|арчин'` — 0 ([дерево 83e037e](https://github.com/Agisight/ios-system-keyboard/tree/83e037e100a00d077ebfd54a806c8616b008091a)).
- Удалённый HEAD: `git grep -i -I` по `*.md, *.yaml, *.yml, *.py, *.html, *.sh, *.svg` — `aqc` 0; `archi` только ложные срабатывания на `searchInput` в `scripts/build_ldml.py`; `арчи`/`Арчиб` 0. Имена 224 файлов и ветка `abq-support` арчинского не содержат. В сообщениях коммитов одно ложное совпадение: `b2d19ac` («…archive folder added») ([дерево 86e000a](https://github.com/Agisight/ios-system-keyboard/tree/86e000a966d5d5aa5282617d5f6d90c69890e8db)).

Итак, в репозитории нет ни полной арчинской раскладки, ни частичного арчинского набора знаков, ни частотных данных, ни упоминания языка.

**Аварская раскладка — чужой язык, частичное совпадение знаков (это не арчинская раскладка).** Ближе всего к арчинскому из включённых языков аварский (`layout/ava/`). Подтверждено по файлам HEAD 86e000a:
- `ava-3-rows.yaml`, iPhone: ряд 1 — `й ц у к е н г ш щ з х ъ` (12 клавиш); ряд 2 — `ф ӏ в а п р о л д ж э` (палочка на месте русской `ы`); ряд 3 — `я ч с м и т ь б ю`. Долгие нажатия: гласные `а е и о у э я ю` → та же буква с ударением U+0301; `ӏ → ы`. Клавиш-диграфов нет: `гъ, кӀ, лъ…` набираются по буквам; `ё` нет ни на клавише, ни в долгих нажатиях ([ava-3-rows.yaml](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/ava-3-rows.yaml), [ava-3-rows-longpress.yaml](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/ava-3-rows-longpress.yaml)).
- `ava-4-rows.yaml` (в README папки — «primary and preferred»): верхний ряд из 11 клавиш-диграфов `гъ хъ къ кӏ тӏ цӏ чӏ хӏ гӏ кь хь`, ниже `й ц у к е н г ш щ з х` / `ф лъ в а п р о л д ж э` / `я ч с м и т гь б ю`. Долгие нажатия: `лъ → лӏ, ы`; `гь → ь, ъ`; гласные → с ударением. Многосимвольная графема — одна клавиша, вводящая последовательность символов. Отдельной клавиши палочки и отдельных `ъ`/`ь` в буквенных слоях нет ([ava-4-rows.yaml](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/ava-4-rows.yaml), [ava-4-rows-longpress.yaml](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/ava-4-rows-longpress.yaml), [layout/ava/README.md](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/README.md)).
- `ava-4-rows-legacy.yaml` в HEAD совпадает с `ava-4-rows.yaml` локальной копии: прежняя частотная четырёхрядная раскладка без ЙЦУКЕН (`щ гъ ш хъ ц тӏ цӏ къ ж й ф` / `в г с б е л у и з м лъ` / `гӏ кӏ гь а р н д о я к т` / `чӏ ч п х хь хӏ кь э лӏ ю`). Новый вариант (ЙЦУКЕН и ряд диграфов) появился на GitHub позже ([ava-4-rows-legacy.yaml](https://github.com/Agisight/ios-system-keyboard/blob/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava/ava-4-rows-legacy.yaml), [локальная версия](https://github.com/Agisight/ios-system-keyboard/blob/83e037e100a00d077ebfd54a806c8616b008091a/layout/ava/ava-4-rows.yaml)).
- Палочка (подтверждено подсчётом кодовых позиций): в `ava-3-rows.yaml` слой default — U+04CF, слой shift — U+04C0; в новом `ava-4-rows.yaml` диграфы и в слое shift пишутся со строчной палочкой (`Кӏ`, U+04CF), U+04C0 встречается один раз, в подписи служебной клавиши; в `ava-4-rows-legacy.yaml` в слое shift — `ТӀ, ЦӀ…` с U+04C0. Латинская `I` (U+0049) в аварских iOS-файлах не встречается. Обе кириллические позиции используются также в `che`, `dar`, `lez`, `kbd`, `ady`; один случай латинской `I` вместо палочки — в подписи клавиши в `lez-3-rows.yaml` (`join: ЭкечIун`) ([layout/ava/](https://github.com/Agisight/ios-system-keyboard/tree/86e000a966d5d5aa5282617d5f6d90c69890e8db/layout/ava)).

Что из этого покрывает арчинские знаки (вывод, не проверено носителями; перечень арчинских единиц взят из указателя словаря Суррея):
- Трёхрядная аварская раскладка позволяет набрать арчинский текст **посимвольно**: на ней есть все русские буквы, кроме `ё`, отдельная палочка, `ъ`, `ь`, ударение долгим нажатием. Ни одной арчинской многосимвольной графемы отдельной клавишей она не даёт.
- Новая четырёхрядная раскладка даёт готовыми клавишами только графемы, графически совпадающие с аварскими: `гъ хъ къ кӏ тӏ цӏ чӏ хӏ гӏ кь лъ гь` и `лӏ` (долгое нажатие). Не покрыты `пӀ`, лабиализованные (`кв, гв, хв, жв, тв, кьв, кӀв, лӀв, лъв, къӀв…`), удвоенные (`сс, хх, ллъ, ккъӀ…`), фарингализованные с палочкой после ъ/ь (`къӀ, хъӀ, гъӀ, хьӀ, ххьӀ`), гласные с палочкой (`аӀ, еӀ, иӀ, оӀ, уӀ`), долгие гласные. Поскольку свободной клавиши палочки нет, сочетания `пӀ`, `аӀ`, `къӀ`, `хьӀ` на ней набрать нельзя вообще.

Репозиторий полезен для исследования как образец формата описания раскладки (3 ряда / 4 ряда / долгие нажатия / macOS / keyNames) и как пример двух подходов к диграфам — по буквам и клавишей-диграфом (вывод, не проверено). Арчинского содержания в нём нет.

**Не проверено:** тексты pull requests и issues (`git ls-remote` показывает `refs/pull/1…50`, содержимое не просматривалось из-за ограничений неавторизованного API); собранные страницы `dist/ios-keyboards.html` и `dist/ldml-keyboards.html` (в дереве HEAD их нет, их собирает workflow `.github/workflows/build-and-deploy.yml`); файл `ava-macos.yaml` по существу.

## 10.3. Репозиторий `Agisight/rf-keyboard-corpora`

**URL:** <https://github.com/Agisight/rf-keyboard-corpora>. Лицензия MIT, «Copyright (c) 2025 Agisight» с именем автора; README.ru.md рекомендует «MIT или совместимую открытую лицензию, чтобы Apple могла свободно использовать данные» ([LICENSE](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/LICENSE), [README.ru.md](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/README.ru.md)).

**Ветки и SHA (подтверждено, `git ls-remote`, 2026-11-24).**

| Ветка | SHA | Дата | Примечание |
|---|---|---|---|
| `main` (HEAD) | `cd7a94ee8318b1abb7690b93755242fd73aaf1b5` | 2026-11-11T02:41:40-08:00 | «Merge pull request #41 from Agisight/ios-27-2-final» |
| `dev` | `ea36c77d6752dfe1239f6551e9dc806755b1e3f2` | 2025-07-16 | — |
| `rf` | `8469ae70f2eddaf9a0a0e215796196c6775dd302` | 2025-12-22 | — |
| `calculation_global` | `f0575b8cb145d5f2cfd24e4fd17d0f7fd2325bfb` | 2025-11-19 | — |

Локальной копии этого репозитория в исследовании не было; использовался blobless-клон без checkout и REST API ([коммит cd7a94e](https://github.com/Agisight/rf-keyboard-corpora/commit/cd7a94ee8318b1abb7690b93755242fd73aaf1b5)).

**Описание в README (подтверждено, цитаты).** «Корпусная база проекта „Клавиатура РФ“ — системных раскладок для всех кириллических языков». Цели: «1. Расширить русскую системную раскладку, чтобы через long-press покрыть все кириллические языки Российской Федерации. 2. Подготовить индивидуальные системные клавиатуры для каждого языка РФ. 3. Для академических целей для любого исследователя. 4. Подготовка проекта для поддержки всех кириллических языков мира». Компоненты: монокорпус `raw/lang_mono_<N>.txt` («Сплошной текст на языке-цели; N — число символов…»), таблица частот символов («влияет на сортировку вариантов long-press»), long-press-маппинг («Указывает, под какой базовой русской буквой показывать дополнительные буквы/символы языка»), статистика носителей («Взвешиваем „частота × охват“…») ([README.ru.md](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/README.ru.md)). DATASET_OVERVIEW.md заявляет «Languages: 53», «Speaker coverage: 138,875,887», «Total corpus size: 6.1 billion words» ([DATASET_OVERVIEW.md](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/DATASET_OVERVIEW.md)). Объём 6,1 млрд слов — заявление авторов: самих корпусов в репозитории нет.

**Состав дерева (подтверждено; корпуса не скачивались).** По `git/trees/<sha>?recursive=1` (ответ не усечён): 468 файлов, всего 1 170 629 байт. Файлы `raw/<код>_mono_<N>.txt` — в основном заглушки или ссылки (аварский `raw/ava_mono_4.5M.txt` — одна строка: «Монокорпус с 4.5 миллион слов. Нет прямой ссылки.»); самые крупные — `data/oss/…/raw/oss_mono_100K.txt` (206 КБ) и сводные `frequencies_by_language.csv` (~95 КБ). Структура: `data/<код ISO 639-3>/<вендор>/{README.md, metadata.json, frequencies/…, keyboard/…, mapping/…, raw/…, stats/…}`; сводки `rf_summaries/`, `rf_results/`, `world_summaries/`, `world_results/`, `summaries/`; скрипты `rf_data_scripts/`, `world_scripts/`, `data_scripts/`, `uni_scripts/`; шаблон `data/lang/vendor/` ([дерево cd7a94e](https://github.com/Agisight/rf-keyboard-corpora/tree/cd7a94ee8318b1abb7690b93755242fd73aaf1b5), [data/](https://github.com/Agisight/rf-keyboard-corpora/tree/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/data)).

**Языки (подтверждено).** 53 папки и шаблон `lang`: `abk abq ady agx akv alt ani atv ava bak bel bua che chu chv crh dar dlg inh kaz kbd kir kjh koi kpt kpv krc kum lbe lez mdf mhr mrj myv nog oss rom ron rut sah sty tab tat tgk tin tsudaqar tyv udm ukr uzb xal xdq yrk`. Из дагестанских: `ava`, `agx`, `akv`, `ani`, `dar`, `kpt`, `kum`, `lbe`, `lez`, `nog`, `rut`, `tab`, `tin`, `tsudaqar`, `xdq`. Папки `aqc` нет.

**Что есть для арчинского: ничего (не найдено).**
- `git grep -i -I` по всему HEAD: `aqc` 0; `archi` — только ложные (`ARCHITECTURE.md`, URL `patriarchia.ru` в `data/chu/…/chu_population.csv`, имя набора Hugging Face в `data/inh/…`); `арчи` — только внутри кайтагского текста `data/xdq/…/raw/xdq_mono_33k.txt` («барчивца», «варчивда»). Файлов с `aqc` в имени нет ни в одной из четырёх веток. `git log --all -i --grep 'aqc|арчин'` — 0 ([репозиторий](https://github.com/Agisight/rf-keyboard-corpora)).
- Таблица «Готовность языков» в README.ru.md (50 строк, от абазинского до эрзянского) арчинского не содержит; `languages.csv` — 4 строки (`tyv, bak, chv, xdq`) ([languages.csv](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/languages.csv)).

Нет ни корпуса, ни частот, ни маппинга, ни раскладки, ни статистики носителей для aqc.

**Данные соседних языков, частично пересекающиеся с арчинскими знаками (это не арчинские данные; подтверждено).**
- Аварский long-press-маппинг (`data/ava/<вендор>/mapping/ava_key_mapping.json`): `Г → Гъ, Гь, ГӀ`; `К → Къ, Кь, КӀ`; `Л → Лъ, ЛӀ`; `Т → ТӀ`; `Х → Хъ, Хь, ХӀ`; `Ц → ЦӀ`; `Ч → ЧӀ`; `Ь → Ӏ`. `metadata.json`: `language_code: ava`, MIT, версия 1.0, 2025-07-24, «Based on a corpus of 4.5 million words collected from open sources» ([data/ava/](https://github.com/Agisight/rf-keyboard-corpora/tree/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/data/ava)).
- Аварская таблица частот считает диграфы отдельными единицами наравне с буквами (`лъ` — 2,5 %, `гь` — 1,9 % и т. д.) (там же).
- `rf_summaries/variant_mapping.csv` (столбцы `base_letter, variant, source_languages, has_sequence, notes`): например, `Г, ГЪ — ady, ava, crh, dar, kbd, lez`; `Г, ГЬ — ava, dar, lez`; `Г, ГӀ — ava, dar, inh`. Кода `aqc` среди источников нет ([variant_mapping.csv](https://github.com/Agisight/rf-keyboard-corpora/blob/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/rf_summaries/variant_mapping.csv)).
- Палочка (подсчёт кодовых позиций): в файлах `mapping/` и `frequencies/` кавказских языков (`ava, lbe, lez, agx, rut, tab, dar, che, inh, ani, akv, kpt, tin, kbd, ady, abq`) всегда U+04C0, в том числе после строчных букв (`гӀ`, `кӀ`); U+04CF не используется; единственное исключение — одна латинская `I` в `data/tab/…/tab_key_mapping_ext.json`. В репозитории 1 того же автора используются обе позиции ([data/](https://github.com/Agisight/rf-keyboard-corpora/tree/cd7a94ee8318b1abb7690b93755242fd73aaf1b5/data)).

Выводы (не проверено). Частоты арчинских букв и графем из этого репозитория получить нельзя; аварские или лакские частоты описывают другой язык. Аварский приём «диграф под базовой согласной» (`Г → Гъ Гь ГӀ`, `К → Къ Кь КӀ` и т. п.) по устройству совпадает со всплывающими вариантами на скриншотах альтернативной арчинской раскладки, рассматриваемой в другом разделе отчёта, но это совпадение приёма, а не доказательство заимствования.

**Не проверено:** тексты pull requests и issues.

## 10.4. Раскладка Keyman «Archi 2.2» (LangueDOC, МГУ)

**Где предлагается (подтверждено).** На странице «Письменность для арчинского языка», раздел «Раскладка для клавиатуры»: «Раскладка клавиатуры позволяет набирать специальные символы, используя стандартные клавиши или сочетания клавиш. Мы пользуемся программой Tavultesoft Keyman v6.2 (на сайте разработчика теперь доступна только платная версия v7.0)». Там же ссылки «[арчинская, 20 Kb]» и «archi2.exe [2 Mb]» («установит бесплатную версию Keyman v.6.2.178.0 и арчинскую раскладку»). Расположение клавиш на страницах не описано ([rus/archi/alphabet.php](https://www.philol.msu.ru/~languedoc/rus/archi/alphabet.php), [eng/help/tools.php](https://www.philol.msu.ru/~languedoc/eng/help/tools.php), [rus/help/tools.php](https://www.philol.msu.ru/~languedoc/rus/help/tools.php)). В каталоге keyman.com раскладки нет (см. 10.1).

**Файлы на сервере (подтверждено, HTTP HEAD, 2026-11-24).**

| Файл | Размер, байт | Last-Modified | Что сделано |
|---|---|---|---|
| `https://www.philol.msu.ru/~languedoc/tools/ARCHI-KEY.zip` | 20 544 | 2007-05-06 | скачан в отдельную пустую папку, SHA-256 `cbb7c78eb5063a48ed1f31c9720f975df1bf90930046e914bfe543593123611f` |
| `…/tools/archi2.exe` | 2 126 363 | 2007-05-06 | не скачивался |
| `…/tools/archi2.zip` | 2 100 999 | 2008-01-15 | не скачивался |
| `…/assets/dstb/ARCHI.TTF` | 42 116 | 2007-02-24 | не скачивался; старый не-Юникодный шрифт с предупреждением «please don't use it in newly created documents!» |
| `…/assets/dstb/ArchiSA.ttf` | 29 768 | 2007-02-24 | то же |

Для Юникода LangueDOC рекомендует Charis SIL и Doulos SIL ([eng/help/tools.php](https://www.philol.msu.ru/~languedoc/eng/help/tools.php)).

**Состав `ARCHI-KEY.zip` (подтверждено, `unzip -l`).** Шесть файлов: `archi2.kmn` (3240 байт, текст исходника, 2007-02-20), `archi2.kps` (794 байта, текст описания пакета, 2007-02-25), `archi2.kmx` (2592, скомпилированная раскладка), `archi2.kmp` (17 395, пакет Keyman), `archi2.kvk` (203, экранная клавиатура Keyman), `archi.bmp` (246, значок). Прочитаны только два текстовых файла (`.kmn`, `.kps`) — выводом в stdout, без распаковки на диск. **Не открывались** `.kmx`, `.kmp`, `.kvk`, `.bmp`; внутри `.kmp` по описи лежат авторское описание «Archi keyboard 2.2.doc» и картинка «archi_layout.png» — они не прочитаны. Ничего не запускалось и не устанавливалось ([ARCHI-KEY.zip](https://www.philol.msu.ru/~languedoc/tools/ARCHI-KEY.zip)).

**Версия и платформа (подтверждено, по `archi2.kps` и заголовку `archi2.kmn`).** Название раскладки «Archi 2.2»; в комментарии исходника — «Archi keyboard v2.1»; в пакете name «Archi», Version «2.1 (with Keyman)», Author «A. Arkhipov». Создано в Keyman Developer 6.2.178.0, формат `VERSION 6.0`, вывод Юникод. Платформа — Windows с Keyman 5.0+ (по тексту страницы). Лицензия не указана.

**Какую запись набирает (подтверждено).** Раскладка работает поверх латинской QWERTY и вводит латинскую транскрипцию «МГУ-лат». Кириллических букв она не вводит, кроме одной — палочки. LangueDOC различает две системы: кириллицу «МГУ-кир» (проект 2006 г. на основе аварской кириллицы, использованный в словаре Суррея; последнее обновление — октябрь 2007 г., «возвращено различение э/е») и практическую латиницу «МГУ-лат», которой записаны материалы самого LangueDOC ([rus/archi/alphabet.php](https://www.philol.msu.ru/~languedoc/rus/archi/alphabet.php)).

**Назначения клавиш (подтверждено по тексту `archi2.kmn`; пересказ, не копия кода).**

| Действие | Результат |
|---|---|
| Shift + гласная (`A E I O U`) | гласная с макроном `ā ē ī ō ū` вместо прописной |
| Alt + гласная | гласная + знак долготы `ː` (U+02D0) |
| Shift + `C S Z` | `c s z` + комбинируемый макрон U+0304 |
| Alt (или Ctrl+Alt) + `C S Z` | `č š ž` |
| Shift + `P T K Q` | `p t k q` + макрон U+0304 |
| `č/š/ž`, затем Shift + `-` | основа + макрон + гачек |
| Shift + `H` → `ħ`; `Y` → `ə`; Shift + `R` → `ʁ`; `X` → `χ`; Shift + `X` → `χ` + макрон | отдельные знаки транскрипции |
| Shift + `.` → `ʔ`; Shift + `,` → `ʕ`; `'` → `ʼ` (U+02BC); Alt + `,` → `ˤ` (U+02E4) | гортанные и фарингальные знаки |
| `V` → `˳` (U+02F3); Shift + `V` → `ʼ` + U+0325; Shift + `W` → `ʷ`; Shift + `J` → `ʲ`; Alt + `H` → `ʰ` | лабиализация и надстрочные знаки |
| Shift + `L` → `ɬ`; Shift+Ctrl + `L` → `ɬ` + макрон; Alt + `L` → `ʟ`; Alt + `K` → `ʟʼ`; Alt + `J` → `ɮ` | латеральные |
| `t̄` + `s` → `ʦ`; `t` + Shift+`S` → `ʧ`; `s` + Shift+`S` или `s̄` + `s` → `ʃ` | контекстные правила для аффрикат и шипящих |
| `` ` `` → ударение U+0301; Shift + `` ` `` → тильда U+0303; Shift + `-` → макрон U+0304 | комбинируемые диакритики |
| **`\` → Ӏ (U+04C0, CYRILLIC LETTER PALOCHKA)**; Shift + `\` → `\|` (U+007C) | палочка |
| Shift + `Y` → `∅` | служебный знак глоссирования |

Прописные латинские гласные и `C S Z P T K Q` при включённой раскладке недоступны, потому что Shift переназначен.

**Палочка:** U+04C0, одна позиция, без строчной U+04CF. Объяснение этого выбора хронологией (U+04CF появилась в Unicode 5.0 в 2006 г. и тогда плохо поддерживалась шрифтами) — предположение исследователя, в файлах оно не записано (вывод, не проверено).

**Оценка (вывод, не проверено).** Это инструмент лингвистов для набора транскрипции в Windows, а не клавиатура для носителей. Практической кириллице он даёт одну клавишу палочки, и то пока активна латинская раскладка с Keyman. Называть его «арчинской кириллической раскладкой» нельзя.

**Архивы (подтверждено).** `ARCHI-KEY.zip` в Wayback Machine — 6 записей CDX с 2012-03-24 по 2025-11-27; страница Tools — снимок 2025-12-12 ([снимок](http://web.archive.org/web/20251212163552/http://www.philol.msu.ru/~languedoc/eng/help/tools.php)).

**Не проверено:** совместимость раскладки 2007 г. с современным Keyman; авторская документация внутри `.kmp`. Три PDF LangueDOC с таблицами письменности разобраны в разделах 3 и 4.

## 10.5. Цифровые ресурсы Суррея: поиск словаря и Archidle

**Онлайн-словарь: интерфейс поиска (подтверждено, по разметке страницы).** На главной странице словаря есть вкладки `#english`, `#russian`, `#cyrillic` («Archi (Cyrillic)») и `#ipa` («Archi (IPA)»), под каждой — набор кнопок-ссылок. Единственное текстовое поле — общий поиск по сайту SMG (`/search`), не по словарю. Экранной клавиатуры и кнопок вставки спецсимволов нет ([smg.surrey.ac.uk/archi-dictionary](https://www.smg.surrey.ac.uk/archi-dictionary/)). Справка: поиск ведётся только выбором начальной буквы или фонемы («selecting the initial letter/phoneme of the keyword you wish to search for»); «While it is possible to search using the Cyrillic orthography for Archi, any item selected in this way links through to entry with the headword transcribed in IPA» ([help](https://www.smg.surrey.ac.uk/archi-dictionary/help/)).

Указатель «Archi (Cyrillic)» содержит 83 плитки в порядке латинской транскрипции (`а, аI, а́, а́а, а́I, б, ц, ч, чI, цI, д, е …`; полный список — в 11.2, карточка 1а). Это перечень начальных единиц слов, а не полный алфавит. Палочка в указателе — латинская `I` U+0049 (30 вхождений), ударение — комбинируемый U+0301 (14 вхождений); многосимвольные графемы вплоть до `ххьIв` занимают одну плитку. Параллельный указатель «Archi (IPA)» — тоже 83 плитки (`a, aˤ, á, áː, … χːʷˤ, ħ`). Средством ввода указатель не является: он заменяет поиск выбором из списка.

**Archidle (подтверждено).**
- URL: <https://smg-wordle.co.uk/?length=4&language=Archi> (заголовок страницы «SMG wordle», заголовок игры «Archidle»; там же «Nuerdle» для языка нуэр). Страница открыта и отрисована 2026-11-24; хостинг GitHub Pages; `Last-Modified` основного скрипта — 2022-03-08. Раздел «About» сообщает, что это ремейк Wordle на арчинском на основе открытой версии Hello Wordl, слова взяты из словаря и «Any form of any word in the dictionnary is a valid answer» ([smg-wordle.co.uk](https://smg-wordle.co.uk/?length=4&language=Archi)).
- Исходный репозиторий (ссылка «Report issues here»): <https://github.com/XachaB/smg-wordle>, HEAD `ba190a43388fad86d7e5b0b1a177a4e5ab6b3601` (`main`), `gh-pages` = `5775aa1300f248471833f923a7496f1965899d38`, последний push 2022-03-08, форк `lynn/hello`, лицензия по GitHub API — MIT. Код не копировался и не клонировался.
- Авторское обоснование (блог SMG «Word games», 2022-03-09): «…neither language has a unique, widely used, keyboard layout», поэтому для игры сделана своя клавиатура; из словаря извлечено 3626 арчинских слов; «In the game, we have ignored the stress diacritics, which might not be intuitive enough for speakers»; длина слова 4–7, по умолчанию 4. Подпись к иллюстрации: «Cyrillic keyboards: Russian keyboard from a mobile app (left), or Archi keyboard from our wordle game (right)» ([блог](https://morph.surrey.ac.uk/index.php/2022/03/09/word-games/), [иллюстрация](https://morph.surrey.ac.uk/wp-content/uploads/2022/03/blog-archi-keyboard.png)).

**Устройство экранной клавиатуры (подтверждено по отрисованной странице при длине слова 4; совпадает с иллюстрацией в блоге).**

| Ряд | Клавиши | Число |
|---|---|---|
| 1 | `й ц у к е н г ш щ з х ъ` | 12 |
| 2 | `Ӏ в а п р о л д ж` | 9 |
| 3 | `Enter` · `ч с м и т ь б` · `⌫` | 7 букв + 2 служебные |

Всего 28 буквенных клавиш. По сравнению с русским ЙЦУКЕН убраны `ф, ы, э, я, ю` (и нет `ё`); `ъ` стоит в конце первого ряда; палочка — на месте русской `ф`, на месте русской `ы` сразу идёт `в`. Shift, слоя цифр и знаков, долгих нажатий нет.

**Многосимвольные графемы (подтверждено нажатием клавиш).** Графемы не являются плитками: одна ячейка — один символ Юникода. Нажатия `г`, `ь`, `Ӏ` заполнили три отдельные ячейки (U+0433, U+044C, U+04CF). Слова-подсказки длины 4 — `гьим`, `дикъ`, `ссуд`, `ххон`, `щваӏ`, то есть `гь`, `къ`, `сс`, `хх`, `аӀ` считаются за две «буквы».

**Орфография и палочка (подтверждено).** На клавише нарисована U+04C0 (прописная при строчных остальных клавишах), а в ячейку и в слова вводится U+04CF (`щваӏ` = U+0449 U+0432 U+0430 U+04CF). Латинская `I` и цифра `1` не используются. Орфография — кириллическая из словаря Суррея, без знаков ударения. Анализ загруженного скрипта игры как данных (подсчёт кириллических строк, без копирования кода): в словнике нет букв `ф` и `ё`; палочка в словах только U+04CF (1439 различных строк); `ы` есть в 143 различных строках, из них 42 длиной 4–7 символов (например, `арчыла`, `ахбызан`, `ахъыдан`, `бырзин`), хотя клавиши `ы` на экранной клавиатуре при длине 4 нет ([скрипт сайта](https://smg-wordle.co.uk/static/js/main.fa773e18.js)). В скрипте встречаются и посторонние русские строки (например, `быстро`); какие строки реально загадываются, не проверялось.

**Архив:** снимки в Wayback Machine с 2022-03-03 по 2026-05-10, 23 помесячные записи CDX ([снимок](http://web.archive.org/web/20260510054300/https://smg-wordle.co.uk/)).

**Не проверено:** клавиатура при длине слова 5–7 (повторное открытие `?length=7` и `?length=6` не удалось: тайм-аут чтения, затем отказ навигации). Меняется ли набор клавиш с длиной слова, не установлено.

**Оценка (вывод, не проверено).** Archidle — единственное найденное опубликованное кириллическое расположение клавиш, сделанное именно для арчинского. Это игровая клавиатура: сокращённый ЙЦУКЕН и одна клавиша палочки, без регистра, пунктуации, `ы` и диграфов. Полноценной раскладкой она не является.

## 10.6. Что показывает сравнение и что осталось непроверенным

**Наблюдения (все — вывод из подтверждённых фактов, носителями не проверены).**
1. Ни одно существующее решение не задаёт стандарта для арчинской кириллицы. Арчинский текст сегодня можно набирать только чужими средствами: русской раскладкой с заменой палочки (латинская `I`, цифра `1`), аварской клавиатурой Gboard, сторонними аварскими или лезгинскими клавиатурами. Во всех этих случаях ввод посимвольный. Какой заменой палочки пользуются сами арчинцы, по этим источникам установить нельзя.
2. Повторяющиеся черты найденных кириллических решений: основа ЙЦУКЕН (Archidle, аварские раскладки, скриншоты альтернативной раскладки) и отдельная, легко доступная клавиша палочки (есть во всех трёх).
3. Трактовка многосимвольной графемы расходится трижды: графема — одна единица (указатель словаря, до пяти символов в плитке); графема — последовательность отдельных букв (Archidle); знак транскрипции — сочетание клавиш (Keyman). Аварские данные Agisight показывают ещё два варианта: клавиша-диграф (`ava-4-rows.yaml`) и диграф как вариант долгого нажатия на базовой согласной (`ava_key_mapping.json`).
4. Кодирование палочки расходится во всех источниках: латинская `I` U+0049 (указатель словаря Суррея); U+04C0 (Keyman 2007; надпись на клавише Archidle; все кавказские файлы `rf-keyboard-corpora`); U+04CF (вводимый символ и словник Archidle); U+04CF и U+04C0 по регистру (аварские файлы `ios-system-keyboard`, XKB `ru(prxn)`). Даже у одного автора (два репозитория Agisight) решение не единое.
5. Набор «лишних» русских букв решается по-разному: Archidle убрал `ф, ы, э, я, ю, ё`, хотя `ы` есть в его же словнике; аварские раскладки эти буквы сохраняют.
6. Арчинских частот букв и графем нет ни в одном проверенном источнике ввода; частоты в `rf-keyboard-corpora` относятся к другим языкам.

**Не найдено (где искали):** арчинская клавиатура или раскладка в Gboard, SwiftKey, Яндекс Клавиатуре, списке Apple, раскладках Windows, xkeyboard-config, Unicode CLDR (раскладки и локаль), каталоге Keyman, Lexilogos, App Store, первых 30 результатах Google Play, поиске репозиториев GitHub, общем веб-поиске; приложения для изучения арчинского и Telegram-боты (магазины приложений и веб-поиск); предложения раскладок в научных публикациях (веб-поиск).

**Не проверено или открыть не удалось:**
- официальный список источников ввода macOS; пользовательские `.keylayout` и раскладки MSKLC (специально не искались);
- фактические раскладки и кодовая позиция палочки у аварской клавиатуры Gboard и у сторонних аварских приложений App Store (нужны устройство или скриншоты);
- поиск по коду GitHub (требует авторизации); тексты pull requests и issues обоих репозиториев Agisight; собранные `dist/`-страницы `ios-system-keyboard`; `ava-macos.yaml`;
- ScriptSource и другие ресурсы SIL, кроме каталога Keyman; транслитерационные конвертеры для арчинского;
- поиск внутри Telegram и в соцсетях;
- полнотекстовый поиск исчезнувших проектов в Wayback Machine (проверено только наличие снимков двух известных решений);
- авторская документация раскладки Keyman (`Archi keyboard 2.2.doc`, `archi_layout.png` внутри `.kmp`), файлы `.kmx`, `.kvk`, `archi2.exe`, `archi2.zip`; её совместимость с современным Keyman; её лицензия (нигде не указана, условия повторного использования неизвестны);
- клавиатура Archidle при длине слова 5–7;
- печатные работы (Кибрик и др. 1977; Chumakina et al. 2007) на предмет рекомендаций по набору;
- орфография словника Freelang.

---

[← 9. Академическое письмо и предложение Имрана](09-orthography-and-speaker-layout.md) · [Содержание](README.md) · [11. Словари и лексические базы данных →](11-dictionaries.md)
