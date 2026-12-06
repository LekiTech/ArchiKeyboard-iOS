[← 3. Документированные кириллические орфографии](03-cyrillic-orthographies.md) · [Содержание](README.md) · [5. Unicode и цифровая запись →](05-unicode.md)

# 4. Фонологический и графический инвентарь

**Соглашения этого раздела.**

- Когда графема названа обобщённо, а не цитатой из источника, палочка в ней записана кириллической **Ӏ (U+04C0)**: кӀ, хьӀв, аӀ. Это соглашение отчёта. Ни один первичный источник так не пишет (см. 5.2).
- Арчинские слова и формы, процитированные из источников, приведены посимвольно. В примерах из LD-прим, LD-особ, Словаря-2007 и онлайн-словаря Surrey палочка набрана **латинской заглавной I (U+0049)**: так в источниках, это проверено по байтам и по текстовому слою PDF (см. 5.2). Ударение, где оно есть, передано комбинируемым акутом U+0301 после гласной, как в источнике.
- Метки достоверности: **подтверждено** — источник открыт и прочитан, байты проверены; **вывод** — умозаключение исследователя, по источнику не проверено; **источники расходятся**.
- Сокращения источников. **Словарь-2007** — печатное издание словаря М. Чумакиной, Д. Брауна, Г. Корбетта, Х. Квиллиама (Махачкала, 2007), PDF ([ссылка](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)). **Tutorial-2008** — Archi Language Tutorial, LAGB 2008 ([ссылка](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)). **LD-прим** — «Примеры к арчинскому алфавиту», LangueDOC ([ссылка](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)). **LD-сравн** — «Орфографии для арчинского языка / Archi orthographies» ([ссылка](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)). **LD-особ** — «Буквы для передачи особых звуков арчинского языка» ([ссылка](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf)). **Surrey** — онлайн-словарь Dictionary of Archi ([ссылка](https://www.smg.surrey.ac.uk/archi-dictionary/)). **МГУ-кир** — практическая кириллица LangueDOC (2006, последняя правка — октябрь 2007 г.). **МГУ-лат** — латинская транскрипция LangueDOC. **SMG** — транскрипция Surrey Morphology Group.
- Все частоты по Surrey подсчитаны исследователем: 4644 заглавных слова в кириллице, из них 4615 сопоставлены с транскрипцией. Связные тексты не считались.
- Не открыты: Кибрик, Кодзасов, Оловянникова, Самедов 1977 (т. 1–4); Kibrik 1994; Кибрик, Кодзасов 1990; Bond, Corbett, Chumakina, Brown (ред.) 2016, гл. 2; первичные описания аварской орфографии. Всё, что сказано о них ниже, взято из вторых рук.

## 4.1. Фонемный инвентарь по источникам

**Сколько фонем.** Числа расходятся. Главная причина: одни источники считают фарингализацию и ударение признаками отдельных фонем, другие нет.

| Источник | Согласные | Гласные | Что включено в счёт | Статус |
|---|---|---|---|---|
| [Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), по описанию Кодзасова в Кибрик и др. 1977а | 70 | 11 | фарингализация считается супрасегментной и в счёт не входит; гласные: 6 кратких и 5 долгих | подтверждено |
| [Tutorial-2008, табл. 1–2](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf) | 70 клеток (считал исследователь) | 6 качеств, у 5 есть долгая пара | та же система, есть звонкий ɮ | подтверждено, счёт исследователя |
| [PHOIBLE 228](https://phoible.org/inventories/view/228) (UPSID 228, источник «Kodzasov 1977») | 81, из них 16 помечены как маргинальные | 10 | фарингализованные увулярные и гласные — отдельные сегменты; долгих гласных и шва нет | подтверждено |
| [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/), фактические записи | 76 разных согласных единиц транскрипции в 4615 заглавных словах | 18, без учёта ударения | вместе с фарингализованными увулярными и гласными | подтверждено, счёт исследователя |
| [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), список МГУ-кир | 76 графем | 21 графема, у них 18 разных значений | вместе с фарингализованными | подтверждено, счёт исследователя |
| [Английская Википедия](https://en.wikipedia.org/wiki/Archi_language) | «between 74 and 82» | 26 | ударение трактуется как тон и входит в счёт | подтверждено |
| [Русская Википедия](https://ru.wikipedia.org/wiki/Арчинский_язык) | «81 фонема» всего | — | источник цифры не назван | подтверждено |

Как объяснить эти цифры (всё ниже — **вывод**, по UPSID и первоисточникам не проверено):

- 70 → 81 согласный у PHOIBLE. По списку похоже, что PHOIBLE добавляет к системе Кодзасова одиннадцать фарингализованных увулярных как отдельные сегменты: qχˤ, qχˤʼ, qχˤː, qχʷˤ, qχʷˤʼ, ʁˤ, ʁʷˤ, χˤ, χˤː, χʷˤ, χʷˤː. Арифметика сходится: 70 + 11 = 81.
- «81 фонема» русской Википедии — это, судя по всему, 70 + 11 из Словаря-2007. С «81 согласным» PHOIBLE она совпадает только числом.
- «74–82» английской Википедии. Нижняя граница близка к числу согласных, которые реально есть в онлайн-словаре (76, включая единичные bʷ и ɮ). Верхняя, видимо, учитывает согласные, известные только по Tutorial.
- 26 гласных английской Википедии получаются, только если считать акут словаря знаком тона. Словарь-2007 называет ударение динамическим, поэтому счёт 11 (или 18–21 вместе с фарингализованными) лучше опирается на источник.

Состав по Словарю-2007 (**подтверждено**, [с. 3–4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)). Цитата: «Арчинская фонологическая система, насчитывающая 70 согласных и 11 гласных фонем, описана С. В. Кодзасовым (Кибрик и др., 1977а)».

- Гласные (табл. 1): и, ии, е, ее, ы, а, аа, у, уу, о, оо. У ы долгой пары нет.
- Согласные (табл. 2), ряды от губных до ларингалов:
  - смычные: п б, т д, к г, хъ, гI, ъ;
  - абруптивы: пI, тI, кI, къ;
  - сильные: пп, тт, кк; сильный абруптив ккъ;
  - огубленные: тв, дв, кв, гв, хъв; огубленные абруптивы кIв, къв; огубленный сильный ккв;
  - носовые м, н; дрожащий р;
  - щелевые: с з, ш ж, х, гъ, хI, гь; сильные сс, щ, хх;
  - огубленные щелевые: св, зв, шв, жв, хв, гъв; огубленные сильные ссв, щв, ххв;
  - аффрикаты: ц, ч; абруптивы цI, чI; сильные абруптивы ццI, ччI; огубленные цв, чв; огубленные абруптивы цIв, чIв;
  - щелевые латеральные: лъ, ллъ, лъв, ллъв;
  - латеральные аффрикаты: лI; абруптив кь; огубленные лIв, кьв;
  - аппроксиманты в, й; латеральный аппроксимант л.
- В таблице исследователь насчитал **69 клеток при заявленных в тексте 70**. В аналогичной таблице Tutorial-2008 есть ещё звонкий латеральный ɮ, и там получается 70 ([Tutorial-2008, с. 2](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)). Почему клеток 69, не установлено: пропуск ɮ — только догадка.

**Абруптивы** (**подтверждено**, [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)):

- простые: пӀ [p’], тӀ [t’], кӀ [k’], къ [q’], цӀ [c’], чӀ [č’] и латеральный кь [kɬ’];
- сильные: ккъ, ццӀ, ччӀ;
- лабиализованные: кӀв, къв, цӀв, чӀв, кьв.

В транскрипции Tutorial-2008 абруптивы записаны так: p' t' k' q' qː' c' cː' č' čː' kɬ', а лабиализованные — k'ʷ q'ʷ c'ʷ č'ʷ kɬ'ʷ ([Tutorial-2008, с. 2](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)).

**Латеральные согласные, в том числе велярные латералы** (**подтверждено**, [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)). Таблица МГУ даёт пять латеральных шумных:

| Кириллица | МГУ-лат | Запись 1977 | SMG | Описание в источнике |
|---|---|---|---|---|
| лӀ | ʟ | ǩ | kɬ | смычный (аффриката) |
| кь | ʟ’ | ǩ’ | kɬ’ | абруптив |
| лъ | ɬ | x̌ | ɬ | глухой фрикативный |
| ль | ɮ | y̌ | ɮ | звонкий фрикативный, «фонетический вариант абруптивного латерала перед звонкими» |
| ллъ | ɬ̄ | x̌̄ | ɬː | сильный фрикативный |

Где эти латералы образуются, источники описывают по-разному:

- Сноска LD-сравн: более точное обозначение смычного латерала в МФА — велярная латеральная аффриката.
- Словарь-2007 и Tutorial-2008 ставят все латеральные шумные в столбец «палато-велярные / palato-velar» ([Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- PHOIBLE записывает их как tɬ и ɬ, не как велярные ([PHOIBLE 228](https://phoible.org/inventories/view/228)).
- Значения в МФА по другим источникам сведены в 4.7.

Минимальные пары из Tutorial-2008 ([с. 2](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)):

- ɬon «five (when counting sheep)» / ɬːonnol «wife, woman»;
- ɬʷert «scar, trace» / ɬːʷaːna «resemble»;
- kɬan «hole» / kɬ'an «love».

**Лабиализованные согласные** (**подтверждено**). Лабиализация на письме обозначается буквой «в» после согласного.

- В LD-прим 28 лабиализованных графем ([LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)): гв, гъв, гъIв, жв, зв, кв, ккв, кIв, къв, къIв, ккъIв, кьв, лъв, ллъв, лIв, св, тв, хв, ххв, хьIв, ххьIв, хъв, хъIв, цв, чв, чIв, шв, щв.
- Таблица Словаря-2007 добавляет дв, ссв, цIв ([с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- Многие из них очень редки: в онлайн-словаре по одному заглавному слову на tʷ, zʷ, žʷ, c'ʷ.
- Ни в одном заглавном слове Surrey нет ʁʷ, kːʷ, sʷ, cʷ, dʷ, sːʷ, qː'ʷˤ ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)).
- PHOIBLE помечает как маргинальные 16 согласных. Все они, кроме ɮ, лабиализованные: dʷ, ɬʷ, ɮ, sʷ, sʷː, ʃʷ, ʃʷː, tɬʷʰ, tɬʷʼ, tsʷʰ, tsʷʼ, t̠ʃʷʰ, t̠ʃʷʼ, tʷʰ, zʷ, ʒʷ ([PHOIBLE 228](https://phoible.org/inventories/view/228)).
- По английской Википедии, в Tutorial есть, а в словаре не представлены dʷ, kʷː, t͡sʷ, t͡ʃʼː, sʷ, sʷː, ʁʷ ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language)).

**Палатализованные согласные** (**подтверждено**, результат отрицательный). Их нет ни в Словаре-2007, ни в Tutorial-2008, ни в таблицах МГУ, ни в инвентаре PHOIBLE. Мягкий знак в арчинской кириллице палатализацию не обозначает ([Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [PHOIBLE 228](https://phoible.org/inventories/view/228)).

**Фарингализация: признак сегмента или слова** (**источники расходятся**).

- Словарь-2007 считает её признаком слога: «Фарингализация является супрасегментной характеристикой, распространяющейся на слог или последовательность слогов (Кодзасов в: Кибрик, 1994:303)» ([Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- Tutorial-2008 не включает фарингализованные согласные в таблицу и показывает фарингализацию отдельными примерами: baqa «it got cold» / baqˤa «it came»; aˤraˤč' «reasonably big» ([Tutorial-2008, с. 2–3](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)).
- PHOIBLE, а за ним и счёт фактических записей Surrey, считают фарингализованные увулярные и гласные отдельными сегментами ([PHOIBLE 228](https://phoible.org/inventories/view/228)).
- Русская Википедия говорит о «просодической фарингализации» ([ru.wikipedia](https://ru.wikipedia.org/wiki/Арчинский_язык)).
- В орфографии фарингализация отмечается палочкой на одном выбранном месте в слове (правила — в 4.3).

**Сильные (долгие) согласные, геминаты и сочетания** (**подтверждено**).

- В таблице МГУ «долгота, сила / length, fortis» — один признак. В кириллице он передаётся удвоением буквы, в SMG — знаком «ː» ([LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)).
- Противопоставления из Tutorial-2008 ([с. 3](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)): q'ˤel kes «collapse» / qː'ˤel «crack, split (noun)»; χat «scratch» / χːat «tie-beam».
- Словарь различает сильный согласный и сочетание двух одинаковых сонорных и на письме, и в транскрипции. Пример: аба́дловттут = abádlowtːut (сильный tː, LE=62), но аба́ллаш = abállaš (сочетание ll, LE=1848) ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1)).
- Английская Википедия пересказывает Кодзасова (1977) по переводу Ladefoged & Maddieson (1996, с. 97–98). Сильные фонемы отличаются напряжённостью артикуляции, а длительность — её следствие; два слабых звука подряд не дают сильного ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language)). Это **подтверждено только из вторых рук**: первоисточник не открыт.

**Краткие и долгие гласные** (**подтверждено**). Tutorial-2008 даёт систему i/iː, e/eː, ǝ, a/aː, u/uː, o/oː и прямо пишет: «long vs. short: the contrast is phonological» (ʁiniš / ʁiniːš) ([Tutorial-2008, с. 1](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf)). Долгота гласного пишется удвоением буквы. Фарингализованные долгие тоже существуют, но в словаре очень редки: aːˤ — 9 слов, oːˤ — 8. Долгих фарингализованных iːˤ, eːˤ, uːˤ нет ни в одном заглавном слове Surrey ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)).

**Ударение и тон** (**источники расходятся**).

- Словарь-2007: «Ударение динамическое и свободное, в словаре проставлены ударения для всех словоформ» ([с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- Английская Википедия трактует акут словаря как «high tone» и поэтому насчитывает 26 гласных ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language)).
- В Tutorial-2008 и в материалах LangueDOC о тоне ничего нет.
- По первичному фонетическому описанию вопрос о тоне **не проверен**.

## 4.2. Полная таблица письменных знаков практической кириллицы

**Что это за перечень.** Ни один источник не называет числа букв арчинского алфавита. Основа таблицы — список LD-прим: 97 позиций в редакции МГУ-кир октября 2007 г. Позиции пересчитаны исследователем и проверены по текстовому слою PDF ([LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)). К ним добавлены 12 знаков и сочетаний, которые засвидетельствованы в других документах, но в LD-прим не входят: ъ, ччӀ, цӀв, дв, ссв, цц, ль, ииӀ, ееӀ, ууӀ, бв, аь. Отдельной таблицей даны ударные гласные: в индексе Surrey они вынесены в отдельные кнопки. Всего в таблицах 109 графем и 14 ударных сочетаний. В LangueDOC авторами орфографии названы А. Е. Кибрик, М. А. Даниэль и С. В. Кодзасов ([Словарь-2007, с. 1](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)). Порядок букв в источниках разный (см. 4.7).

**Как читать столбцы.**

- **Графема.** Строчная и прописная форма в обобщённой записи с Ӏ (U+04C0). Скобки вокруг прописной сохранены, как в LD-прим. Судя по всему, они означают, что графема не бывает в начале слова, но в источнике это не объяснено (**вывод**). В скобках после графемы — номер позиции в LD-прим, «доп.» — дополнительная строка.
- **Кодовые точки.** Строчная форма. Палочка указана как U+04C0 по соглашению отчёта; в источниках на её месте стоит U+0049 (см. 5.2). Прописная форма получается заменой первой буквы на прописную: U+0410–U+042F; палочка при этом не меняется.
- **МФА / SMG; МГУ-лат.** Значения взяты из LD-сравн (столбцы «SMG» и «МФА/IPA»); через точку с запятой — транскрипция МГУ-лат из LD-прим. Знак † означает, что значение не выписано в LD-сравн явно, а составлено исследователем по правилу той же таблицы: лабиализация = ʷ, сила = ː, фарингализация = ˤ. Это **вывод**.
- **Пример** и **Значение.** Слово и перевод из LD-прим, посимвольно; палочка в них — U+0049. Где в LD-прим примера нет, назван другой источник или написано «пример в источнике не дан».
- **Система записи**:
  - LD — список LD-прим (МГУ-кир, ред. 10.2007);
  - Ос — LD-особ;
  - Ср — таблица LD-сравн;
  - Т — таблица фонем Словаря-2007 (табл. 1–2);
  - С — словарная орфография 2007 г. Графема подтверждена кириллицей: кнопкой индекса Surrey, перечнем начальных графем печатного PDF или кириллической формой словаря;
  - С† — в словарных данных есть соответствующий звук (по транскрипции), но кириллическое написание отдельно не проверено (**вывод**);
  - O — картинка Omniglot.
- **Частотность.** Счёт исследователя по Surrey. «Нач.» — число заглавных слов под кнопкой этой начальной графемы (ударная и безударная кнопки гласных сложены; «—» — отдельной кнопки нет). «Всего» — число заглавных слов из 4615, в транскрипции которых есть соответствующая единица SMG, без учёта ударения. Пометы: «нет в заглавных» — 0 слов; «редкая» — 1–7 слов (по формулировке заметок «около десятка графем встречаются в 1–7 заглавных словах»); «частая» — графема входит в десятку самых частых многобуквенных (тт 416, тӀ 408, гь 328, къ 284, чӀ 254, кӀ 246, хъ 219, хӀ 172, аӀ 166, цӀ 159). Ноль означает только отсутствие в заглавных формах: например, иркква «ищи» из LD-прим — форма повелительного наклонения, а она в заглавные слова не попадает ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)).
- **Письмо / транскрипция.** Все 97 графем LD-прим относятся к практической орфографии, а не только к научной транскрипции. Статус дополнительных строк указан в каждой из них.

Источники по умолчанию: графема, МГУ-лат и пример — [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf); МФА/SMG — [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf); частоты — [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/). Всё в столбцах таблиц, кроме знаков †, С† и помет «вывод», — **подтверждено**.

### 4.2.1. Гласные: простые и долгие

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| А, а (1) | U+0430 | a; a | простой гласный | авараг; Арша; адам | «пророк»; «Арчи»; «человек» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 226; всего 2826; символ «а» — в 2966 из 4644 кириллических заглавных слов | орфография |
| Аа, аа (2) | U+0430 U+0430 | aː; ā | долгий гласный, записан удвоением | Аалшунна; аацIен; харааши | «Алчуниб»; «досыта»; «на потом» | LD, Ос, Т, С (кнопка «а́а»), O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 9; всего 77 | орфография |
| (Ы), ы (5) | U+044B | ə; ə | гласный шва; LD-особ: буква «ы» используется «особым образом» | багъыжа; ахбызан; гьаIтыра | «кольцо»; «абрикос»; «река» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 163; символ «ы» — в 162 кириллических заглавных словах | орфография |
| (Е), е (17) | U+0435 | e; e | гласный /e/; по LangueDOC — не в начале слова (в начале пишется «э»); в словарях — во всех позициях | чIеле; йелла | «камень»; «так» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 62; всего 787 | орфография |
| (Ее), ее (18) | U+0435 U+0435 | eː; ē | долгий /e/ | беехутту | «высокий» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 1; всего 16 | орфография |
| И, и (24) | U+0438 | i; i | простой гласный | ихъ; пикру | «день»; «мысль» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 178; всего 1706 | орфография |
| Ии, ии (25) | U+0438 U+0438 | iː; ī | долгий гласный | иизут | «вкусный» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 6; всего 30 | орфография |
| О, о (52) | U+043E | o; o | простой гласный | олъ; цIор | «шерсть овечья»; «имя» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 82; всего 779 | орфография |
| Оо, оо (53) | U+043E U+043E | oː; ō | долгий гласный | оокIур; зоону | «медленно»; «и я» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 4; всего 36 | орфография |
| У, у (67) | U+0443 | u; u | простой гласный | ух; куммул | «поле»; «еда» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 45; всего 1729 | орфография |
| Уу, уу (68) | U+0443 U+0443 | uː; ū | долгий гласный | мууши | «хорошо» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 3; всего 16 | орфография |
| Э, э (95) | U+044D | e; e | гласный /e/ в начале слова; есть только в редакции LangueDOC 10.2007 | эбкъ | «четыре» | LD, O; в словарях буквы «э» нет, там «четыре» = ебкъ | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf) | в Surrey и в печатном словаре «э» нет; звук учтён в строке «е» | орфография (только вариант LangueDOC) |
| Ээ, ээ (96) | U+044D U+044D | eː; ē | долгий /e/ в начале слова | ээбкъан | «четыре (овцы)» | LD, Ос, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf) | в словарях нет; звук учтён в строке «ее» | орфография (только вариант LangueDOC) |
| аь (доп.) | U+0430 U+044C | [æ] | обозначение [æ] | пример в источнике не дан | — | только картинка Omniglot | [Omniglot](https://www.omniglot.com/writing/archi.htm), [картинка](https://www.omniglot.com/images/writing/archis.gif) | данных нет; в Surrey нет | **источники расходятся**: ни один первичный источник не подтверждает |

### 4.2.2. Ударные гласные в словарной записи (кнопки индекса Surrey)

В индексе Surrey ударные гласные — отдельные кнопки ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)). Ударение — комбинируемый акут U+0301 после гласной буквы. Это словарная запись: в примерах LD-прим ударение не обозначено ни разу. Байты подтверждены для «а́» (U+0430 U+0301) и «а́I» (U+0430 U+0301 U+0049): в фарингализованном сочетании акут стоит **между** гласной и палочкой ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)). Для остальных кнопок кодовые точки выведены по их написанию (**вывод**). Частоты по отдельным ударным кнопкам в заметках не приведены: они сложены с безударными в 4.2.1 и 4.2.7.

| Сочетание | Кодовые точки | Значение | Пример (как в источнике) | Значение примера | Источник | Письмо / транскрипция |
|---|---|---|---|---|---|---|
| а́ | U+0430 U+0301 (подтверждено) | ударный a | хьIва́лур (LE=4038); а́рхъIут | —; «орех» | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/), [Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf) | словарная запись |
| а́а | U+0430 U+0301 U+0430 (вывод) | ударный долгий a | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| а́Ӏ | U+0430 U+0301 U+04C0; в источнике U+0430 U+0301 U+0049 (подтверждено) | ударный фарингализованный a | а́Iъбос (LE=768) | «звать, звонить; call, tell, ask, invite» | [Surrey, LE=768](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=768) | словарная запись |
| е́ | U+0435 U+0301 (вывод) | ударный e | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| е́е | U+0435 U+0301 U+0435 (вывод) | ударный долгий e | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| е́Ӏ | U+0435 U+0301 U+04C0 (вывод) | ударный фарингализованный e | е́Iммус | «плакать» | [Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf) | словарная запись |
| и́ | U+0438 U+0301 (вывод) | ударный i | даъи́м; наъи́б; апи́цер (LE=4385) | значения не выписаны | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1) | словарная запись |
| и́и | U+0438 U+0301 U+0438 (вывод) | ударный долгий i | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| о́ | U+043E U+0301 (вывод) | ударный o | моццо́р (LE=2101) | «летнее горное пастбище; alpine pasture used in summer» | [Surrey, LE=2101](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=2101) | словарная запись |
| о́о | U+043E U+0301 U+043E (вывод) | ударный долгий o | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| о́Ӏ | U+043E U+0301 U+04C0 (вывод) | ударный фарингализованный o | оIнто́IчIмус | «лететь кувырком» | [Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf) | словарная запись |
| у́ | U+0443 U+0301 (вывод) | ударный u | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| у́у | U+0443 U+0301 U+0443 (вывод) | ударный долгий u | пример в источнике не дан | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |
| у́Ӏ | U+0443 U+0301 U+04C0 (вывод) | ударный фарингализованный u | пу́IрщыхъIат | значение не выписано | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | словарная запись |

Кнопок «и́Ӏ», «ы́» и «ы» в индексе Surrey нет. Английская Википедия тоже считает ударные гласные отдельными единицами алфавита ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language)).

### 4.2.3. Простые согласные, записываемые одной буквой

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| Б, б (6) | U+0431 | b; b | звонкий губной смычный | бува; чIабу; цIоб | «мама»; «овцы»; «милосердие» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 291; всего 942 | орфография |
| В, в (7) | U+0432 | w; w | глайд /w/; после согласного тот же знак обозначает лабиализацию | вилI | «семь» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 73; всего 193; символ «в» — в 512 кириллических заглавных словах | орфография |
| Г, г (8) | U+0433 | g; g | звонкий велярный смычный | гату; доги | «кошка»; «осел» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 109; всего 217 | орфография |
| Д, д (16) | U+0434 | d; d | звонкий зубной смычный | доги; дада | «ишак»; «дедушка» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 227; всего 518 | орфография |
| Ж, ж (20) | U+0436 | ž / ʒ; ž | звонкий шипящий фрикативный | жигьил; багъыжа | «парень»; «кольцо» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 48; всего 143 | орфография |
| З, з (22) | U+0437 | z; z | звонкий свистящий фрикативный | занг; дозба | «колокол»; «бабушка» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 76; всего 200 | орфография |
| Й, й (27) | U+0439 | j; j | глайд /j/; сочетания йа, йу, йе пишутся вместо я, ю и начального е; LD-особ: «Й (в особом употреблении)» | йеб; йаIтIи; йокъ; йургъан; дийа; абай | «один»; «змея»; «ель»; «одеяло»; «папа»; «родители» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 147; всего 364 | орфография |
| К, к (28) | U+043A | k / kʰ; k | придыхательный велярный смычный | карбат; барки; бурк | «медь»; «благополучие»; «молот» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 123; всего 684 | орфография |
| Л, л (43) | U+043B | l; l | сонорный (латеральный аппроксимант) | лагум; Къашалла; ххвалли | «песня»; «Качилиб»; «хлеб» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 117; всего 1082 | орфография |
| М, м (50) | U+043C | m; m | сонорный | мас; амкI | «постель»; «пот» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 270; всего 823 | орфография |
| Н, н (51) | U+043D | n; n | сонорный | нокь; инх; ллъоннол | «дом»; «масло»; «женщина» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 100; всего 1089 | орфография |
| П, п (56) | U+043F | p / pʰ; p | придыхательный губной смычный | пакъут; думп | «кора»; «мяч» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 122; всего 228 | орфография |
| Р, р (59) | U+0440 | r; r | сонорный (дрожащий) | ранг; арчыла | «цвет»; «ленточка» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 44; всего 1311 | орфография |
| С, с (60) | U+0441 | s; s | глухой свистящий фрикативный | сот; анс | «зуб (или осень)»; «бык» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 90; всего 1420 | орфография |
| Т, т (63) | U+0442 | t / tʰ; t | придыхательный зубной смычный | тихил; гьаIтыра | «урожай»; «река» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 101; всего 755 | орфография |
| Ц, ц (83) | U+0446 | c / ts; c | свистящая аффриката | цац | «колючее растение» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 25; всего 88 | орфография |
| Ч, ч (87) | U+0447 | č / tʃ; č | шипящая аффриката | чахъ | «горох» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 85; всего 265 | орфография |
| Ш, ш (91) | U+0448 | š / ʃ; š | глухой шипящий фрикативный | шутта; Арша | «завтра»; «Арчи» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 60; всего 415 | орфография |

### 4.2.4. Абруптивы (без латерального кь и без сильных и лабиализованных)

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| ПӀ, пӀ (58) | U+043F U+04C0 | p’; p’ | губной абруптив | гьиIмпIи | «плакса» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 6; всего 22 | орфография |
| ТӀ, тӀ (65) | U+0442 U+04C0 | t’; t’ | зубной абруптив | тIантI; чIорбутI | «пчела»; «стрела (?)» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 75; всего 408; частая | орфография |
| КӀ, кӀ (32) | U+043A U+04C0 | k’; k’ | велярный абруптив | КIала; кIаз; диликI | «Калиб»; «платок»; «печень» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 101; всего 246; частая | орфография |
| Къ, къ (34) | U+043A U+044A | q’; q’ | увулярный абруптив; пишется **без** палочки | Къессер; къелъ; дикъ | «Кесер»; «овчина»; «суп» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 174; всего 284; частая | орфография |
| ЦӀ, цӀ (85) | U+0446 U+04C0 | c’ / ts’; c’ | свистящий абруптив | цIор; ицI | «имя»; «козья шерсть» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 73; всего 159; частая | орфография |
| ЧӀ, чӀ (89) | U+0447 U+04C0 | č’ / tʃ’; č’ | шипящий абруптив | чIат; бичI | «слово»; «сила» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 134; всего 254; частая | орфография |

### 4.2.5. Увулярные, фарингальные и ларингальные (простые)

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| Гь, гь (10) | U+0433 U+044C | h; h | простой ларингал («фрикативный») | гьил; магьра | «пар»; «брак» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 196; всего 328; частая | орфография |
| Гъ, гъ (11) | U+0433 U+044A | ʁ; ʁ | звонкий увулярный фрикативный | гъилиттут; багъ; догъ | «теплый»; «сад»; «флаг» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 58; всего 147 | орфография |
| ГӀ, гӀ (15) | U+0433 U+04C0 | ʕ; ʕ | в LD-прим — звонкий эмфатический ларингал; в Словаре-2007 стоит в ряду смычных, фарингальный | гIаадат; рагI | «обычай»; «посуда» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 67; всего 129 | орфография |
| Х, х (70) | U+0445 | χ; χ | глухой увулярный фрикативный | Хилихъ; хом; йахат; нох | «Хилих»; «женщины»; «ладонь»; «пещера» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 116; всего 385 | орфография |
| ХӀ, хӀ (74) | U+0445 U+04C0 | ħ / ʜ; ħ | глухой эмфатический ларингал | хIакъ; хIаван; махIла | «плата»; «скотина»; «дом» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 73; всего 172; частая | орфография |
| Хъ, хъ (79) | U+0445 U+044A | q / qʰ; q | придыхательный увулярный смычный | бархъ; хъум | «солнце»; «пух» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 137; всего 219; частая | орфография |
| ъ, одиночный (доп.) | U+044A | ʔ | гортанная смычка (в Словаре-2007 — среди ларингалов) | а́Iъбос (LE=768); также даъи́м, наъи́б, суъа́л, мела́ъик | «звать, звонить; call, tell, ask, invite»; значения остальных слов не выписаны | Т, Ср, С, O; в списке LD-прим нет | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey, LE=768](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=768), [Omniglot](https://www.omniglot.com/writing/archi.htm) | всего 13 по транскрипции; в кириллице — 14 заглавных слов; символ «ъ» вообще (в том числе в диграфах) — в 1180 из 4644 | орфография (**источники расходятся** о статусе отдельной буквы, см. 4.7) |

### 4.2.6. Латеральные шумные (без лабиализованных и сильных)

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| Кь, кь (41) | U+043A U+044C | kɬ’ / k͡ɬ’; ʟ’ | латеральный абруптив (аффриката); в словаре кь пишется и там, где в транскрипции ɮ | кьили; дикьин; Къубакь; акь | «седло»; «двор»; «Кубатль»; «мясо» | LD, Т, С, O (в части «Other letter combinations») | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 65; всего 127 | орфография |
| Лъ, лъ (44) | U+043B U+044A | ɬ; ɬ | глухой латеральный фрикативный | Лъатта; лъибтIу; долъум | «Хиттаб»; «три»; «хлев» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 34; всего 68 | орфография |
| ЛӀ, лӀ (48) | U+043B U+04C0 | kɬ / k͡ɬ; ʟ | латеральная аффриката, **не абруптив** | лIон; болI | «отара»; «люди» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 12; всего 72 | орфография |
| ль (доп.) | U+043B U+044C | ɮ; ɮ (запись 1977 y̌) | звонкий латеральный фрикативный, «фонетический вариант абруптивного латерала перед звонкими» | пример с «ль» в источниках не дан; в Surrey тот же звук пишется через кь: на́Iкьдут = náˤɮdut (LE=2213); кьекьдут = kɬ'éɮdut (LE=1838) | на́Iкьдут — «голубой; blue / неспелый, незрелый; unripe»; значение кьекьдут не выписано | Ср, O; в LD-прим, таблице Словаря-2007, индексе Surrey и обеих Википедиях нет | [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey, LE=2213](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=2213), [Omniglot](https://www.omniglot.com/writing/archi.htm) | ɮ — 2 заглавных слова, оба пишутся через кь; редкая | **источники расходятся**: в таблице орфографий есть, в словарной практике не используется |

### 4.2.7. Лабиализованные (без сильных и фарингализованных лабиализованных — они в 4.2.8 и 4.2.9)

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| Гв, гв (9) | U+0433 U+0432 | gʷ†; g˳ | лабиализованный г | гвачи | «собака» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 22; всего 31 | орфография |
| Гъв, гъв (12) | U+0433 U+044A U+0432 | ʁʷ†; ʁ˳ | лабиализованный гъ | бигъвда | «на месте» | LD, Ос, Т | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 0; нет в заглавных | орфография |
| Жв, жв (21) | U+0436 U+0432 | žʷ†; ž˳ | лабиализованный ж | жвен | «вы» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 1; всего 1; редкая | орфография |
| Зв, зв (23) | U+0437 U+0432 | zʷ†; z˳ | лабиализованный з | звархбос | «звенеть» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 1; редкая | орфография |
| Кв, кв (30) | U+043A U+0432 | kʷ†; k˳ | лабиализованный к | кви; бакв | «кто»; «бок» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 28; всего 38 | орфография |
| КӀв, кӀв (33) | U+043A U+04C0 U+0432 | k’ʷ†; k’˳ | лабиализованный велярный абруптив | кIвантI; икIв | «пятно»; «сердце» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 9; всего 40 | орфография |
| Къв, къв (35) | U+043A U+044A U+0432 | q’ʷ†; q’˳ | лабиализованный увулярный абруптив | къварбакь; бикъв | «град»; «место» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 40 | орфография |
| Кьв, кьв (42) | U+043A U+044C U+0432 | kɬ’ʷ†; ʟ’˳ | лабиализованный латеральный абруптив | кьвассан; бабкьв | «скот на убой»; «кишка» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 6; всего 8 | орфография |
| Лъв, лъв (46) | U+043B U+044A U+0432 | ɬʷ†; ɬ˳ | лабиализованный лъ | лъвалли; дилъв | «ущелье, лощина»; «облако» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 1; всего 5; редкая | орфография |
| ЛӀв, лӀв (49) | U+043B U+04C0 U+0432 | kɬʷ†; ʟ˳ | лабиализованный лӀ | лIвийтIу | «семьдесят» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 3; всего 3; редкая | орфография |
| Св, св (62) | U+0441 U+0432 | sʷ†; s˳ | лабиализованный с | свас | «поймать» | LD, Ос, Т; «св» есть среди начальных графем печатного словаря | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 0 (sʷ нет ни в одной транскрипции); нет в заглавных | орфография |
| Тв, тв (66) | U+0442 U+0432 | tʷ†; t˳ | лабиализованный т | твас | «вянуть» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 1; всего 1; редкая | орфография |
| Хв, хв (72) | U+0445 U+0432 | χʷ†; χ˳ | лабиализованный х | хветти; хватIи | «клятва, обещание»; «толокно (хвати)» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 11; всего 20 | орфография |
| Хъв, хъв (80) | U+0445 U+044A U+0432 | qʷ†; q˳ | лабиализованный хъ | хъвал; хъватIи | «вымя»; «дерево» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 13 | орфография |
| Цв, цв (84) | U+0446 U+0432 | cʷ†; c˳ | лабиализованный ц | цвас | «хвалить» | LD, Ос, Т | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 0; нет в заглавных | орфография |
| Чв, чв (88) | U+0447 U+0432 | čʷ†; č˳ | лабиализованный ч | чватIи | «кизяк» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 5; редкая | орфография |
| ЧӀв, чӀв (90) | U+0447 U+04C0 U+0432 | č’ʷ†; č’˳ | лабиализованный шипящий абруптив | чIвийтIу | «девяносто» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 7; редкая | орфография |
| Шв, шв (93) | U+0448 U+0432 | šʷ†; š˳ | лабиализованный ш | шваIш | «в прошлом году» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 3; редкая | орфография |
| цӀв (доп.) | U+0446 U+04C0 U+0432 | c’ʷ (Tutorial: c'ʷ) | лабиализованный свистящий абруптив | цIвал = c'ʷal (LE=4260) | «нарыв; abscess, boil» | Т, С; в списках LangueDOC и на Omniglot нет | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Tutorial-2008](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf), [Surrey, LE=4260](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=4260) | всего 1; редкая | орфография |
| дв (доп.) | U+0434 U+0432 | dʷ (Tutorial: dʷ) | лабиализованный д | пример в источнике не дан | — | только Т и Tutorial | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Tutorial-2008](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf) | всего 0; нет в заглавных | только таблица фонем |
| бв (доп.) | U+0431 U+0432 | bʷ (в таблицах фонем нет) | лабиализованный б в междометии | ва́бво-ва́дйоо = wábʷo-wádjoː (LE=4790; пример междометия в Словаре-2007, с. 20) | значение не выписано | только С | [Словарь-2007, с. 20](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | всего 1; редкая | словарная запись одного слова |

Буква «в» после согласного многозначна. По написанию нельзя отличить лабиализованный согласный (кви «кто») от сочетания согласного с глайдом /w/; источники этого не оговаривают (**вывод**, см. 4.3).

### 4.2.8. Сильные (долгие) согласные, в том числе лабиализованные

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| (Кк), кк (29) | U+043A U+043A | kː; k̄ | сильный велярный смычный | аккон; муккул | «свет»; «веник» | LD, Ос, Т, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 86 | орфография |
| (Ккв), ккв (31) | U+043A U+043A U+0432 | kːʷ†; k̄˳ | сильный лабиализованный к | иркква | «ищи» | LD, Ос, Т | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 0 (иркква — форма повелительного наклонения); нет в заглавных | орфография |
| (Ккъ), ккъ (36) | U+043A U+043A U+044A | q:’ (так в заметках, см. 4.7); q̄’ | сильный увулярный абруптив; удваивается только первая буква | гваккъас | «собираться» | LD, Ос, Т, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 23 | орфография |
| Ллъ, ллъ (45) | U+043B U+043B U+044A | ɬː; ɬ̄ | сильный латеральный фрикативный | ллъоннол; маллъа | «женщина»; «прутик» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 42; всего 104 | орфография |
| Ллъв, ллъв (47) | U+043B U+043B U+044A U+0432 | ɬːʷ†; ɬ̄˳ | сильный лабиализованный лъ | ллъвак | «рядом» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 25; всего 25 | орфография |
| Пп, пп (57) | U+043F U+043F | pː; p̄ | сильный губной смычный | чIаIппус | «взрываться» | LD, Ос, Т, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 13 | орфография |
| Сс, сс (61) | U+0441 U+0441 | sː†; s̄ | сильный с | ссам; барссон | «желчь»; «ребро» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 73; всего 115 | орфография |
| Тт, тт (64) | U+0442 U+0442 | tː; t̄ | сильный зубной смычный | дибиртту; ахъатту; диттав | «дибир»; «длинный»; «скоро» | LD, Ос, Т, С (аба́дловттут, LE=62), O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1) | нач. —; всего 416; частая (самая частая многобуквенная) | орфография |
| Хх, хх (71) | U+0445 U+0445 | χː; χ̄ | сильный увулярный фрикативный | ххамс; духхур | «медведь»; «село» | LD, Ос, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 55; всего 121 | орфография |
| Ххв, ххв (73) | U+0445 U+0445 U+0432 | χːʷ†; χ̄˳ | сильный лабиализованный х | ххвак | «лес» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 18; всего 32 | орфография |
| ЦцӀ, ццӀ (86) | U+0446 U+0446 U+04C0 | c:’ / ts:’ (так в заметках, см. 4.7); c̄’ | сильный свистящий абруптив; палочка одна, удваивается только ц | аццIи | «болезнь» | LD, Ос, Т, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 21 | орфография |
| Щ, щ (92) | U+0449 | š: / ʃ: (так в заметках, см. 4.7); š̄ | сильный ш: одна буква вместо удвоения; не русское [щ] | щикI; чIищи | «пятка»; «звук» | LD, Т, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 43; всего 78 | орфография |
| Щв, щв (94) | U+0449 U+0432 | š:ʷ† (так в заметках); š̄˳ | сильный лабиализованный ш | щви | «ночью» | LD, Ос, Т, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 10 | орфография |
| ччӀ (доп.) | U+0447 U+0447 U+04C0 | čː’ (Tutorial: čː') | сильный шипящий абруптив | пример в источнике не дан | — | Т, Ср, O, английская Википедия; в LD-прим и русской Википедии нет | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Tutorial-2008](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf), [Omniglot](https://www.omniglot.com/writing/archi.htm) | всего 0; нет в заглавных | орфография в таблицах; в словарных данных не встречается |
| ссв (доп.) | U+0441 U+0441 U+0432 | sːʷ (Tutorial: sːʷ) | сильный лабиализованный с | пример в источнике не дан | — | только Т и Tutorial | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Tutorial-2008](https://www.smg.surrey.ac.uk/media/1267/archi-tutorialhandout.pdf) | всего 0; нет в заглавных | только таблица фонем |
| цц (доп.) | U+0446 U+0446 | cː | сильная свистящая аффриката | моццо́р = mocːór (LE=2101) | «летнее горное пастбище; alpine pasture used in summer» | только С (одно слово); в таблицах фонем нет | [Surrey, LE=2101](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=2101) | всего 1; редкая | словарная запись одного слова |

Удвоение в словаре не всегда означает сильный согласный. Удвоенный сонорный — это сочетание двух звуков: аба́ллаш = abállaš (LE=1848) ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1)). Поэтому «лл», «мм», «нн», «рр» не включены в таблицу как графемы: в списках графем их нет.

### 4.2.9. Фарингализованные (гласные и увулярные, в том числе сильные и лабиализованные)

| Графема | Кодовые точки | МФА / SMG; МГУ-лат | Функция | Пример | Значение | Система записи | Источник | Частотность | Письмо / транскрипция |
|---|---|---|---|---|---|---|---|---|---|
| АӀ, аӀ (3) | U+0430 U+04C0 | aˤ; aI | фарингализованный гласный | аIнш; баIшытIу; баIкI; йаIтIи; наIкь | «яблоко»; «сто»; «баран»; «змея»; «молоко» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 20; всего 166; частая | орфография |
| АаӀ, ааӀ (4) | U+0430 U+0430 U+04C0 | aːˤ; āI | фарингализованный долгий гласный | бааIбус | «говорить» | LD, Ос, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 9 | орфография |
| (ЕӀ), еӀ (19) | U+0435 U+04C0 | eˤ; eI | фарингализованный /e/ | меI; чеIп | «сыворотка»; «люлька» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 14; всего 50 | орфография |
| ИӀ, иӀ (26) | U+0438 U+04C0 | iˤ; iI | фарингализованный гласный | иIйа; ниIшит | «развалины»; «верхом» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 4; всего 25 | орфография |
| ОӀ, оӀ (54) | U+043E U+04C0 | oˤ; oI | фарингализованный гласный | оIч; боIкь; гоIроI | «хвост»; «свинья»; «горо» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 30; всего 65 | орфография |
| (ОоӀ), ооӀ (55) | U+043E U+043E U+04C0 | oːˤ; ōI | фарингализованный долгий гласный | дооIзуб | «большой» | LD, Ос, С†, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 8 | орфография |
| УӀ, уӀ (69) | U+0443 U+04C0 | uˤ; uI | фарингализованный гласный | уIрбытIи; чIуIгьтту | «лягушка»; «гордый» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 8; всего 47 | орфография |
| ЭӀ, эӀ (97) | U+044D U+04C0 | eˤ; eI | фарингализованный /e/ в начале слова (только редакция LangueDOC 10.2007) | эIч | «тавро» | LD, Ос (строка «ЭI, эI / ЕI, еI», пример еIч), O; в словарях «тавро» = еIч | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf) | в словарях нет; звук учтён в строке «еӀ» | орфография (только вариант LangueDOC) |
| ииӀ (доп.) | U+0438 U+0438 U+04C0 | iːˤ | фарингализованный долгий i | пример в источнике не дан | — | Ср, O | [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Omniglot](https://www.omniglot.com/writing/archi.htm) | всего 0; нет в заглавных | только таблицы |
| ееӀ (доп.) | U+0435 U+0435 U+04C0 | eːˤ | фарингализованный долгий e | пример в источнике не дан | — | Ср, O | [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Omniglot](https://www.omniglot.com/writing/archi.htm) | всего 0; нет в заглавных | только таблицы |
| ууӀ (доп.) | U+0443 U+0443 U+04C0 | uːˤ | фарингализованный долгий u | пример в источнике не дан | — | Ср, O | [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Omniglot](https://www.omniglot.com/writing/archi.htm) | всего 0; нет в заглавных | только таблицы |
| ГъӀ, гъӀ (13) | U+0433 U+044A U+04C0 | ʁˤ; ʁI | фарингализованный гъ | гъIара; дамгъIи | «куча камней»; «траур» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 10; всего 21 | орфография |
| ГъӀв, гъӀв (14) | U+0433 U+044A U+04C0 U+0432 | ʁʷˤ†; ʁI˳ | фарингализованный лабиализованный гъ | игъIвдут | «тяжелый» | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 2; всего 3; редкая | орфография |
| КъӀ, къӀ (37) | U+043A U+044A U+04C0 | q’ˤ; qI’ | фарингализованный увулярный абруптив; палочка здесь означает фарингализацию, а не абруптивность | акъIул; декъI; дикъI | «совет»; «дорога»; «зола» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 64; всего 115 | орфография |
| (КкъӀ), ккъӀ (38) | U+043A U+043A U+044A U+04C0 | q:’ˤ† (так в заметках); q̄I’ | сильный фарингализованный увулярный абруптив | иккъIакул | «голод» | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 1; всего 15 | орфография |
| КъӀв, къӀв (39) | U+043A U+044A U+04C0 U+0432 | q’ʷˤ; qI’˳ | фарингализованный лабиализованный увулярный абруптив | къIветIу | «два» | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 18; всего 27 | орфография |
| КкъӀв, ккъӀв (40) | U+043A U+043A U+044A U+04C0 U+0432 | q:’ʷˤ† (так в заметках); q̄I’˳ | сильный фарингализованный лабиализованный увулярный абруптив; пентаграф | пример в источнике не дан | — | только LD | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. —; всего 0; нет в заглавных | орфография (только в списке) |
| ХьӀ, хьӀ (75) | U+0445 U+044C U+04C0 | χˤ; χI | фарингализованный увулярный фрикативный; ь отличает его от хӀ | ХьIере; хьIон; хьIит; бохьI; ехьI | «Хере»; «корова»; «ковш»; «тур»; «щека» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 32; всего 98 | орфография |
| ХхьӀ, ххьӀ (76) | U+0445 U+0445 U+044C U+04C0 | χːˤ; χ̄I | сильный фарингализованный увулярный фрикативный | буххьIатту; духхьIат | «добрый»; «мельница» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 30; всего 60 | орфография |
| ХьӀв, хьӀв (77) | U+0445 U+044C U+04C0 U+0432 | χʷˤ†; χI˳ | фарингализованный лабиализованный увулярный фрикативный | дехьIв | «лепешка» | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 2; всего 6; редкая | орфография |
| ХхьӀв, ххьӀв (78) | U+0445 U+0445 U+044C U+04C0 U+0432 | χːʷˤ; χ̄I˳ | сильный фарингализованный лабиализованный увулярный фрикативный; по LD-сравн — «самое длинное буквосочетание» | ххьIветIи | «пеленка» (в LD-сравн: «детская простынка с дырочкой для отвода мочи») | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 2; всего 2; редкая | орфография |
| ХъӀ, хъӀ (81) | U+0445 U+044A U+04C0 | qˤ / qʰˤ; qI | фарингализованный хъ | хъIин; архъIут; дахъI | «мост»; «орехи»; «гребень» | LD, Ос, С, O | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 31; всего 110 | орфография |
| ХъӀв, хъӀв (82) | U+0445 U+044A U+04C0 U+0432 | qʷˤ†; qI˳ | фарингализованный лабиализованный хъ | хъIвен | «скала» | LD, Ос, С | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/) | нач. 4; всего 7; редкая | орфография |

### 4.2.10. Буквы русского алфавита вне арчинского набора и служебные буквы

| Буква | Кодовая точка | Статус в арчинской записи | Пример | Источник | Частотность |
|---|---|---|---|---|---|
| Ё, ё | U+0401 / U+0451 | в арчинских заглавных словах обоих словарей нет | — | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1), [Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf) | 0 |
| Ф, ф | U+0424 / U+0444 | в арчинских заглавных словах нет; статус буквы и запись заимствований со звуком [ф] ни в одном источнике не описаны | заимствования пишутся арчинскими средствами: апи́цер = apícer (LE=4385), апи́рацийа = apíracija (LE=4386); значения не выписаны | [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1) | 0 |
| Ю, ю | U+042E / U+044E | не используется; вместо неё пишется «йу» | йургъан «одеяло» | [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf) | 0 |
| Я, я | U+042F / U+044F | не используется; вместо неё пишется «йа» | йаIтIи «змея» | [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf) | 0 |
| Е, е в начале слова | U+0435 | по LD-особ, начальное «е» заменяется на «йе»; в словарях «е» стоит и в начале слова (ебкъ, еIч) | йеб «один» | [LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf), [Surrey, кнопка «е»](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=12) | см. 4.2.1 |
| Ь, ь | U+042C / U+044C | отдельно не употребляется никогда; входит в гь, кь, хьӀ, ххьӀ, хьӀв, ххьӀв и, в таблице МГУ, в ль | — | [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf) | символ «ь» — в 625 из 4644 заглавных слов |
| Ъ, ъ | U+042A / U+044A | входит в гъ, къ, хъ, лъ и их производные; отдельно — гортанная смычка (см. 4.2.5) | а́Iъбос | [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf) | символ «ъ» — в 1180 из 4644 |
| Щ, щ | U+0429 / U+0449 | значение отличается от русского: сильный ш (см. 4.2.8) | щикI «пятка» | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf) | символ «щ» — в 87 из 4644 |
| Э, э | U+042D / U+044D | только вариант LangueDOC 10.2007 (см. 4.2.1 и 4.3) | эбкъ «четыре» | [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf) | в словарях 0 |

Число заглавных слов Surrey (из 4644), где встречается каждый символ (**подтверждено**, счёт исследователя, [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)):

| Символ | Слов | Символ | Слов | Символ | Слов |
|---|---|---|---|---|---|
| а | 2966 | х | 1209 | д | 525 |
| палочка (в источнике I) | 1975 | ъ | 1180 | в | 512 |
| у | 1804 | н | 1096 | ш | 420 |
| и | 1732 | б | 947 | й | 366 |
| к | 1612 | о | 868 | ц | 269 |
| с | 1505 | г | 858 | п | 263 |
| т | 1365 | е | 855 | з | 204 |
| р | 1317 | м | 826 | ы | 162 |
| л | 1300 | ь | 625 | ж | 144 |
| | | ч | 530 | щ | 87 |

## 4.3. Как орфография обозначает признаки

Сводное правило LD-сравн, таблица «Дополнительные признаки» (**подтверждено**, [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)):

| Признак | МГУ-кир | МГУ-лат и запись 1977 | SMG | Примечание источника |
|---|---|---|---|---|
| Лабиализация | «в» после согласного | ˳ | ʷ | — |
| Долгота гласного, сила согласного | удвоение буквы («double letter») | макрон | ː | «В буквосочетаниях удваивается только первая буква: къв > ккъв» |
| Фарингализация | палочка («I») | I | ˤ | «„I“ также используется для абруптивов, смычного латерала и ларингалов» |
| Абруптивность | палочка («I*») | апостроф | апостроф | «Увулярные абруптивы (къ) не имеют I, т. о. не возникает конфликта при обозначении фарингализованных абруптивов (только увулярные)» |

**Лабиализация.** Обозначается буквой «в» после согласного (кв, хъв, ххьӀв). Та же буква в остальных позициях означает глайд /w/ (вилI «семь»). Отличить по написанию лабиализованный согласный от сочетания «согласный + /w/» нельзя, и источники это не оговаривают. Пример /w/ после гласного: аба́длав = abádlaw (**вывод**).

**Порядок знаков внутри графемы** (**подтверждено**, [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)). Образцы источника: «х-хь-I-в», «къ-I-в», «ч-ч-I-в». По логике признаков порядок был бы такой: сила, абруптивность, лабиализация, фарингализация. Но знак фарингализации в кириллице ставится перед знаком лабиализации «из эстетических соображений».

**Фарингализация.** Отмечается палочкой. По LD-прим палочка стоит на увулярном (гъӀ, къӀ, хъӀ, хьӀ, ххьӀ, ккъӀ) или на гласной (аӀ, еӀ, иӀ, оӀ, уӀ, ааӀ, ооӀ, эӀ). Где именно её ставить в слове, Словарь-2007 определяет так (**подтверждено**, [Словарь-2007, с. 3](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)): «мы отмечаем фарингализацию по следующим правилам: — если в слове есть увулярный, фарингализация ставится на нем: бохьI “тур”, а́рхъIут “орех”; — если первый гласный в слове является ударным, фарингализация ставится на нем: е́Iммус “плакать”; — если в слове ударным является второй гласный, фарингализация ставится на обоих гласных: оIнто́IчIмус “лететь кувырком”». Сноска к правилу: «I на гласных и всех увулярных, кроме [х]. Фарингализованный [х] записывается так: хьI».

Проверка правила по данным Surrey (**подтверждено**, счёт исследователя по однословным заглавным словам, [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)):

- палочка фарингализации только при увулярном — 317 слов;
- только при гласных — 263 слова;
- и при увулярном, и при гласных — 3 слова: е́IкьыхъIан, икъIчIа́Iммус, пу́IрщыхъIат.

**Долгота гласного.** Обозначается удвоением буквы: аа, ее, ии, оо, уу, ээ. Если гласная ещё и фарингализована, палочка ставится после удвоенной: ааӀ, ооӀ, а в LD-сравн и на Omniglot также ииӀ, ееӀ, ууӀ.

**Сила (долгота) согласного.** Тоже удвоение, но в многобуквенных знаках удваивается только первая буква: ккъ, ллъ, ххьӀ, ццӀ, ккъӀв. Палочка при этом не удваивается. Исключение: сильный ш пишется одной буквой «щ», а не «шш». В словарных данных встречается и удвоенный сонорный (аба́ллаш = abállaš, LE=1848), но это сочетание двух звуков, а не сильный согласный ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1)).

**Абруптивность.** Обозначается палочкой после п, т, к, ц, ч: пӀ, тӀ, кӀ, цӀ, чӀ. Два абруптива пишутся без палочки: увулярный (къ) и латеральный (кь). Поэтому палочка после къ (къӀ) обозначает только фарингализацию ([LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)).

**Ударение** (**подтверждено**).

- В словарях ставится комбинируемый акут U+0301 после гласной буквы. Цитаты: «в словаре проставлены ударения для всех словоформ»; «В арчинских неодносложных словах проставлены ударения» ([Словарь-2007, с. 3 и с. 20](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- В онлайн-словаре акут есть в 3584 из 4644 заглавных слов. Без акута остаются односложные слова (амкI, анс, ахъ). Всего в заглавных словах 3817 акутов, в печатном PDF — 23 167 ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=81)).
- В PDF LangueDOC ударение не обозначено ни в одном примере.
- Акут — знак словарный: в практических подписях к примерам LangueDOC его нет (**вывод** по его отсутствию в LD-прим; источник этого не утверждает).

**Тон.** Орфография тон не обозначает. Трактовка акута как тона есть только в английской Википедии (**источники расходятся**, см. 4.1).

**Роли ъ и ь** (**подтверждено**, [LD-сравн, с. 2](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [Словарь-2007, с. 4](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)):

- **ъ** входит в гъ [ʁ], къ [q’], хъ [q], лъ [ɬ] и в их производные. Одиночный ъ — гортанная смычка [ʔ] (а́Iъбос).
- **ь** входит в гь [h], кь [латеральный абруптив], хьӀ и ххьӀ [фарингализованный χ], а в таблице МГУ — ещё и в ль [ɮ]. Отдельно ь не употребляется.
- Ни ъ, ни ь не обозначают палатализацию или раздельное чтение.
- Зачем ь в хьӀ, объясняет LD-сравн: «В сочетаниях хьI и ххьI мягкий знак (ь) добавляется для того, чтобы избежать смешения со звонким ларингалом (хI)». Здесь сам источник противоречит себе: в его же таблице хӀ стоит в строке «глухой».

**Различение е и э: два документированных варианта** (**источники расходятся**).

1. Вариант LangueDOC (правка октября 2007 г., «возвращено различение э/е»): «В начале слова пишется „э“, в прочих позициях „е“» — эбкъ «четыре», эIч «тавро», ээбкъан «четыре (овцы)» ([LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [LangueDOC, рус.](https://www.philol.msu.ru/~languedoc/rus/archi/alphabet.php)). В этом же варианте LD-особ предписывает «йе» вместо начального «е» (йеб «один») ([LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf)).
2. Вариант словарей 2007 г. (печатного и онлайн): буквы «э» в арчинских словах нет совсем. Её нет ни в одном из 4562 заглавных слов печатного PDF и ни в одном из 4644 слов онлайн-словаря. «Четыре» там — ебкъ, «тавро» — еIч. В индексе Surrey нет кнопки «э» ([Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey, кнопка «е»](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=12)). Даже в LD-особ в строке «ЭI, эI / ЕI, еI» пример записан как еIч.

Остальные источники распределяются так: английская Википедия, таблица «Practical orthography of Archi by SMG», — только Е; Omniglot и русская Википедия — и Е, и Э ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language), [Omniglot](https://www.omniglot.com/writing/archi.htm)). Какая редакция использовалась в публикациях после 2007 г., **не установлено**.

**я, ю, ё, й, ы, щ, ф** (**подтверждено**, если не сказано иное).

- **я, ю** не используются. Вместо «я», «ю» и начального «е» пишутся «йа», «йу», «йе»: йаIтIи, йургъан, йеб ([LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf)).
- **ё** в арчинских заглавных словах словарей нет.
- **й** — глайд /j/. LD-особ называет её среди знаков «в особом употреблении», то есть как часть сочетаний йа, йу, йе.
- **ы** обозначает шву [ə]. LD-особ относит её к буквам, которые «используются особым образом».
- **щ** — не русское [щ], а сильный ш: щикI «пятка», чIищи «звук», щви «ночью» ([LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)).
- **ф** в арчинских заглавных словах нет. Как писать заимствования со звуком [ф] и каков статус этой буквы, **не описано** ни в одном источнике.
- В арчинских заглавных словах обоих словарей используются только 28 кириллических букв (а б в г д е ж з и й к л м н о п р с т у х ц ч ш щ ъ ы ь), знак «I» и акут ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=1), [Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).

## 4.4. Функции палочки

Одна и та же палочка выполняет пять функций. Какая из них действует в данном случае, определяется предыдущей буквой (**подтверждено**; примеры из LD-прим, палочка в них — U+0049):

| № | Функция | Где стоит | Примеры (как в источнике) | Источник |
|---|---|---|---|---|
| 1 | Абруптивность | после п, т, к, ц, ч; также в сильных ццӀ, ччӀ и лабиализованных кӀв, чӀв, цӀв | гьиIмпIи «плакса»; тIантI «пчела»; кIаз «платок»; цIор «имя»; чIат «слово»; аццIи «болезнь»; икIв «сердце»; чIвийтIу «девяносто»; цIвал «нарыв» (LE=4260) | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Surrey, LE=4260](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=4260) |
| 2 | Фарингализация гласного | после гласной буквы, в том числе после удвоенной | аIнш «яблоко»; меI «сыворотка»; эIч «тавро»; иIйа «развалины»; оIч «хвост»; уIрбытIи «лягушка»; бааIбус «говорить»; дооIзуб «большой» | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf) |
| 3 | Фарингализация увулярного согласного | после гъ, къ, ккъ, хъ, хь, ххь | гъIара «куча камней»; декъI «дорога»; иккъIакул «голод»; хъIин «мост»; хьIон «корова»; духхьIат «мельница» | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf) |
| 4 | Часть диграфа «эмфатического ларингала» | гӀ [ʕ], хӀ [ħ] | гIаадат «обычай»; рагI «посуда»; хIакъ «плата»; махIла «дом» | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf) |
| 5 | Часть диграфа неабруптивной латеральной аффрикаты | лӀ | лIон «отара»; болI «люди»; лIвийтIу «семьдесят» | [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf) |

Важные следствия (**подтверждено**):

- В къӀ палочка означает фарингализацию, а не абруптивность: абруптивность уже выражена диграфом къ ([LD-сравн, с. 1](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf)).
- лӀ — **не** абруптив. Латеральный абруптив пишется кь.
- Сочетания кьӀ в этой орфографии нет. Ни одна графема не содержит двух палочек: сильные абруптивы пишутся ццӀ, ччӀ, ккъ, а не цӀцӀ, чӀчӀ.
- Двух «I» подряд нет ни в одном из 4644 заглавных слов онлайн-словаря и нигде во всём тексте печатного PDF (счёт исследователя, [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/), [Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- В одном слове может быть до пяти палочек в разных функциях. Пример: чIаIпIа́IтI = č'aˤp'áˤt' (LE=356; значение не выписано) — три абруптива и два фарингализованных гласных. В LD-прим: чIаIппус «взрываться», баIшытIу «сто», къIветIу «два» ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/?LC=9), [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)).
- В проверенных источниках палочка не встречается в начале арчинского слова: она всегда относится к предыдущей букве. Прописные формы с палочкой есть только в названиях букв («АӀ», «ГъI», «Гӏ»), и пишутся они в источниках по-разному (см. 5.2).
- Палочка есть в 1975 из 4644 заглавных слов онлайн-словаря (43 %): это второй по охвату символ после «а». Около 63 % её вхождений стоят после согласной буквы, 20 % — после ъ или ь, 17 % — после гласной (14.5) ([Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)).
- Сами авторы словаря называют этот знак некириллическим: «В орфографии используется один некириллический символ (I)» ([Словарь-2007, с. 20](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
- Распределение функций палочки по связным текстам (корпус LangueDOC) **не считалось**.

## 4.5. Одинаковые написания в арчинском и аварском

Важная оговорка. Аварские значения взяты **только из вторичных источников**: таблицы соответствий в [русской Википедии, «Аварская письменность»](https://ru.wikipedia.org/wiki/Аварская_письменность) (помета «ру»; там ссылка на М. Е. Алексеева, 2001) и таблицы в [английской Википедии, «Avar language»](https://en.wikipedia.org/wiki/Avar_language) (помета «en»; там ссылки на TITUS Didactica и Omniglot). Первичные описания аварской орфографии не открывались, так что аварский столбец **по первоисточнику не проверен**. Арчинские значения — по [LD-сравн](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-compar.pdf), [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf) и [Словарю-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf).

Что известно об аварской системе:

- Современный аварский алфавит по русской Википедии — 46 букв: А Б В Г Гъ Гь ГӀ Д Е Ё Ж З И Й К Къ Кь КӀ Л Лъ М Н О П Р С Т ТӀ У Ф Х Хъ Хь ХӀ Ц ЦӀ Ч ЧӀ Ш Щ Ъ Ы Ь Э Ю Я.
- Долгие звуки там обозначаются удвоением: «кк, кӀкӀ, лълъ, сс, хх, цц, цӀцӀ, чч, чӀчӀ, и только долгий [ʃ] обозначается отдельным знаком — щ».
- В 1952 г. предлагалось ввести ЛӀ лӀ, но «это решение не было претворено в жизнь» ([ru.wikipedia](https://ru.wikipedia.org/wiki/Аварская_письменность)).
- Английская Википедия включает в таблицу аварского также ЛӀ лӀ /t͡ɬː/, КӀкӀ и Хьхь /xː/ ([en.wikipedia](https://en.wikipedia.org/wiki/Avar_language)).
- LD-особ перечисляет 12 знаков, которые есть в арчинском алфавите, но которых нет в аварской кириллице: АI, (Ы), ИI, КъI, ЛI, ХьI, Й (в особом употреблении), ЭI/ЕI, ГъI, ОI, УI, ХъI ([LD-особ](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-append.pdf)).

В столбце «Сравнение» **жирным** выделены написания, у которых в двух языках разное значение или которые есть только в одном из них.

| Написание | Арчинский | Аварский (ру / en) | Сравнение |
|---|---|---|---|
| кӀ | k’, велярный абруптив | k’ (ру, en) | совпадает |
| къ | q’, увулярный абруптив | q’~qχːʼ (ру); /q͡χʼː/ (en) | тип совпадает (увулярный абруптив); в аварском описывается как сильная аффриката |
| кь | kɬ’, латеральный абруптив («палато-велярный»; по LangueDOC точнее — велярный) | tɬ’ (ру); /t͡ɬʼː/ (en) | тип совпадает (латеральный абруптив); место образования описано по-разному |
| кк | kː, сильный | k:~kx: (ру); /kː/ (en) | совпадает |
| ккъ | q:’ (так в заметках), сильный увулярный абруптив | в перечнях удвоений нет | **только в арчинском** |
| къӀ | q’ˤ, фарингализованный увулярный абруптив | нет; LD-особ относит его к знакам, которых нет в аварском | **только в арчинском** |
| тӀ | t’ | t’ (ру, en) | совпадает |
| хӀ | ħ (в столбце МФА таблицы МГУ — ʜ) | ћ = ħ (ру); /ħ/ (en) | совпадает |
| хъ | q (qʰ), придыхательный увулярный смычный | q~qχː (ру); /q͡χː/ (en) | место в системе совпадает; в аварском описывается как сильная аффриката |
| хь | отдельно не употребляется; есть только в хьӀ = χˤ и ххьӀ = χːˤ, где ь служит разделительным знаком | x, велярный фрикативный (ру, en); хьхь /xː/ (en) | **разные звуки и разная роль ь** |
| хх | χː | χ: (ру, en) | совпадает |
| гӀ | ʕ | ʕ (ру, en) | совпадает |
| гъ | ʁ | ʁ (ру, en) | совпадает |
| гь | h | h (ру, en) | совпадает |
| чӀ | č’ | ʧ’ (ру, en) | совпадает |
| цӀ | c’ | ʦ’ (ру, en) | совпадает |
| пӀ | p’ | в алфавите из 46 букв нет | **только в арчинском** (по этим спискам) |
| лъ | ɬ, только фрикативный | «латеральный глухой спирант и латеральную глухую аффрикату», tɬ и ɬ (ру); /ɬ/ (en) | **совпадает частично**: аварское лъ обозначает и аффрикату |
| лӀ | kɬ, неабруптивная латеральная аффриката; обычная буква (72 заглавных слова) | в официальном алфавите нет, предложение 1952 г. не реализовано (ру); /t͡ɬː/ (en) | **по аварскому источники расходятся**; в арчинском — штатная буква, причём не сильная и не абруптивная |
| лълъ | не используется; сильный лъ пишется ллъ | tɬ:, ɬ: (ру); /ɬː/ (en) | **только в аварском; способ удвоения разный** |
| ллъ | ɬː | в перечне аварских удвоений нет | **только в арчинском** |
| кьӀ | нет | нет ни в одном из двух списков | нет ни в одном языке |
| кӀкӀ, цӀцӀ, чӀчӀ (две палочки в одном знаке) | не бывает; сильные абруптивы — ццӀ, ччӀ (а кӀкӀ в арчинских источниках не засвидетельствован) | кӀкӀ, цӀцӀ, чӀчӀ (ру, en) | **только в аварском; способ удвоения разный** |
| ццӀ, ччӀ | c:’ (так в заметках), čː’ — сильные абруптивы | в перечнях аварских удвоений нет | **только в арчинском** |
| сс | sː, сильный | долгий (входит в перечень удвоений, ру) | совпадает по принципу удвоения |
| цц | cː, одно слово словаря (моццо́р) | долгий (входит в перечень удвоений, ру) | совпадает по принципу; в арчинском маргинально |
| чч | в арчинских источниках не засвидетельствован | долгий (входит в перечень удвоений, ру) | **только в аварском** |
| хьӀ, ххьӀ, гъӀ, хъӀ, ккъӀ | фарингализованные увулярные | нет (LD-особ) | **только в арчинском** |
| гласная + Ӏ (аӀ, еӀ, иӀ, оӀ, уӀ, эӀ) | фарингализованный гласный | нет (LD-особ) | **только в арчинском** |
| удвоенная гласная (аа, ее, ии, оо, уу, ээ) | долгий гласный | в описаниях алфавита не упоминается | **только в арчинском** (по этим источникам) |
| согласный + в (кв, хъв, кӀв…) | лабиализованный согласный | в заметках не установлено | **не установлено** |
| ль | ɮ (только LD-сравн и Omniglot) | в перечне 46 букв нет; аварское значение в заметках не приведено | **не установлено** |
| щ | сильный ш [ʃː] | ʃː (ру, en) | совпадает |
| ъ, одиночный | ʔ | ʔ (ру, en) | совпадает |
| ы | шва [ə], обычный гласный | /ɨ/ (en), буква русских заимствований | **значения разные** |
| е, ё, ю, я, ф, э | в арчинских словах словарей нет (кроме «э» в редакции LangueDOC); вместо я, ю, начального е — йа, йу, йе | есть в алфавите | **разный статус** |

Выводы исследователя (**вывод**):

- Для читателя, привыкшего к аварскому письму, опасных «ложных друзей» три:
  - хь — в арчинском это не [x];
  - лӀ — в арчинском это не абруптив и не сильный согласный;
  - запись сильных — ккъ вместо къкъ, ццӀ вместо цӀцӀ, ллъ вместо лълъ.
- Арчинское къӀ внешне похоже на «абруптив с палочкой», но палочка здесь обозначает не абруптивность. В аварском такого сочетания нет вовсе.
- Не установлено, как в аварской орфографии пишутся лабиализованные согласные. Колонка Микаилова (1967) в таблице русской Википедии, где латеральный абруптив записан как «к̅ьӀ», по первоисточнику не проверена и в сопоставление не включена.

## 4.6. Фонемы и письменные знаки: однознаковые графемы и многознаковые последовательности

**Сколько графем записывается одним символом** (**подтверждено**, счёт исследователя по [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf)):

| Длина в символах (строчная форма) | Сколько графем в LD-прим | Состав |
|---|---|---|
| 1 | 27 | а, ы, б, в, г, д, е, ж, з, и, й, к, л, м, н, о, п, р, с, т, у, х, ц, ч, ш, щ, э |
| 2 | 42 | аа, аӀ, ее, еӀ, ии, иӀ, оо, оӀ, уу, уӀ, ээ, эӀ, гв, гь, гъ, гӀ, жв, зв, кк, кв, кӀ, къ, кь, лъ, лӀ, пп, пӀ, сс, св, тт, тӀ, тв, хх, хв, хӀ, хъ, цв, цӀ, чв, чӀ, шв, щв |
| 3 | 19 | ааӀ, гъв, гъӀ, ккв, кӀв, къв, ккъ, къӀ, кьв, ллъ, лъв, лӀв, ооӀ, ххв, хьӀ, хъв, хъӀ, ццӀ, чӀв |
| 4 | 7 | гъӀв, ккъӀ, къӀв, ллъв, ххьӀ, хьӀв, хъӀв |
| 5 | 2 | ккъӀв, ххьӀв |
| **Итого** | **97** | 27 односимвольных и 70 многосимвольных |

Из 12 дополнительных графем (см. 4.2) одним символом пишется только одиночный ъ. Остальные — последовательности: ччӀ, ссв, цӀв, ииӀ, ееӀ, ууӀ из трёх символов; дв, цц, ль, бв, аь из двух. Любая ударная гласная словарной записи — тоже последовательность: гласная + U+0301, а с фарингализацией — гласная + U+0301 + палочка.

**Многосимвольный согласный — не одна буква Юникода.** Это нужно сказать явно. кӀ, лъ, хъ, гъӀв, ххьӀв и все прочие многобуквенные графемы — это последовательности из 2–5 отдельных кодовых точек, а не одиночные символы. Готовых составных символов для них в Юникоде нет (**подтверждено**, см. 5.5). Арчинская «буква» и символ Юникода совпадают только у 27 однобуквенных графем списка (28 с одиночным ъ).

**Полный набор одиночных символов, достаточный для практической орфографии** (**подтверждено**, [LD-прим](https://www.philol.msu.ru/~languedoc/assets/texts/archi-abc-examples.pdf), [Словарь-2007](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf), [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)):

| Группа | Символы | Кодовые точки |
|---|---|---|
| Строчные кириллические буквы, 28 | а б в г д е ж з и й к л м н о п р с т у х ц ч ш щ ъ ы ь | U+0430–U+0443, U+0445–U+044C |
| Строчная э (только вариант LangueDOC 10.2007) | э | U+044D |
| Прописные к ним | А–У, Х–Ь, Э | U+0410–U+0423, U+0425–U+042D |
| Палочка | Ӏ / ӏ | U+04C0 и/или U+04CF; какая из них и нужны ли обе — **открытый вопрос** (см. 5.7). В первичных источниках на этом месте стоит U+0049 |
| Знак ударения (только словарная запись) | ◌́ | U+0301 COMBINING ACUTE ACCENT |

Из 33 букв русского алфавита для арчинских слов не нужны **ё, ф, ю, я**. ъ и ь самостоятельно почти не употребляются: ь — никогда, ъ — как гортанная смычка в 14 заглавных словах. Но обе буквы входят в диграфы и по охвату слов стоят высоко: ъ — в 25 % заглавных слов, ь — в 13 % (**вывод** по счёту, [Surrey](https://www.smg.surrey.ac.uk/archi-dictionary/)). Буквы из 4.2.10, которых нет в арчинских словах, могут понадобиться для русских слов и имён в том же тексте. Источники этого не обсуждают (**вывод**).

**Что набрано на месте палочки в первичных файлах** (**подтверждено** по байтам и текстовому слою PDF; подробно — 5.2):

| Файл | U+0049 | U+04C0 / U+04CF |
|---|---|---|
| Печатный словарь (PDF) | 21 581 вхождение | 0 / 0 |
| Онлайн-словарь Surrey | 2527 вхождений в 1975 заглавных словах | 0 / 0 |
| LD-прим | 160 вхождений в арчинских словах и названиях букв (в рабочих заметках по Unicode — 159 рядом с кириллицей, см. 4.7) | U+04C0 — 19, только в столбце латинской транскрипции |
| LD-особ | 74 | 0 / 0 |

Ни в одном первичном арчинском документе нет символа U+04C0 или U+04CF внутри кириллического арчинского слова. Исключение — проза и таблица признаков LD-сравн (см. 5.2).

## 4.7. Расхождения между источниками и то, что остаётся неясным

**Источники расходятся.**

1. **е/э.** У LangueDOC (10.2007) в начале слова «э»; в обоих словарях 2007 г. «э» нет совсем; английская Википедия — только Е; Omniglot и русская Википедия — и Е, и Э (см. 4.3). Исследователь считает, что оба словаря отражают состояние до правки октября 2007 г., а PDF LangueDOC — после неё. Значит, единственный большой массив текста в этой орфографии написан без «э» (**вывод**).
2. **ль [ɮ].** Есть в LD-сравн и на Omniglot. Нет в LD-прим, в таблице Словаря-2007, в индексе Surrey и в обеих Википедиях. В словаре этот звук пишется через кь: на́Iкьдут = náˤɮdut ([LE=2213](https://www.smg.surrey.ac.uk/archi-dictionary/lexeme/?LE=2213)).
3. **ъ как отдельная буква [ʔ].** Есть в таблице Словаря-2007, в LD-сравн, на Omniglot и в английской Википедии. Нет в списке LD-прим и в русской Википедии.
4. **ччӀ.** Есть в таблице Словаря-2007, в LD-сравн, на Omniglot и в английской Википедии. Нет в LD-прим и в русской Википедии. В заглавных словах не встречается.
5. **дв, ссв, цӀв.** Есть в таблице Словаря-2007 и в английской Википедии. Нет в списках LangueDOC и на Omniglot. Omniglot вообще не показывает лабиализованных сочетаний.
6. **аь [æ].** Есть только на Omniglot. Ни один первичный источник его не подтверждает.
7. **Число единиц алфавита** ([en.wikipedia](https://en.wikipedia.org/wiki/Archi_language), [ru.wikipedia](https://ru.wikipedia.org/wiki/Арчинский_язык), [Omniglot](https://www.omniglot.com/writing/archi.htm)):
   - LD-прим — 97;
   - английская Википедия — 107 клеток: ударные гласные считаются отдельно; есть дв, ссв, цц, цӀв, ччӀ, ъ; нет э, ээ, эӀ, ль, ккъӀв и безударных долгих;
   - русская Википедия — 96 строк (список LD-прим без ГӀ);
   - Omniglot — 53 основные клетки и 23 «Other letter combinations». В «Other» повторяется хъI, которое уже есть в основной части;
   - индекс Surrey — 83 начальные кнопки.
8. **Значения в МФА.**
   - лӀ и кь: LangueDOC — kɬ, kɬ’ с уточнением «более точно — велярная латеральная аффриката»; Словарь-2007 и Tutorial — «палато-велярные»; английская Википедия — велярные латеральные аффрикаты; русская Википедия — /k͡ʟ̝̊ʰ/ для лӀ и /k͡ʟ̝̊ːʼ/ (с долготой) для кь; PHOIBLE — tɬʰ, tɬʼ.
   - гӀ: LangueDOC и Surrey — ʕ; Словарь-2007 помещает гI среди смычных; английская Википедия — ʡ.
   - хӀ: LangueDOC — ħ (в столбце МФА — ʜ); английская Википедия — ʜ; русская Википедия — /ʜ:/.
9. **Порядок букв.**
   - LangueDOC: кириллический порядок, Ы после А, знаки с палочкой после знаков без неё, Э в конце, Щ между Ш и Шв.
   - Печатный словарь: посимвольная сортировка, в которой «I» стоит перед всеми буквами. Цитата: «слова, начинающиеся на букву кI идут в словаре раньше слов, начинающихся на букву к» ([Словарь-2007, с. 20](https://www.smg.surrey.ac.uk/media/134417/archi-dictionary-printed-version.pdf)).
   - Surrey-онлайн: порядок латинской транскрипции.
   - Omniglot: свой порядок (Ы после АI, Ъ перед Э).
   - Английская Википедия: Ы после А́I, ГӀ после Гь, Ъ в конце.
   - Единого закреплённого алфавитного порядка нет (**вывод**).
10. **Символ палочки.** В первичных источниках — латинская I (U+0049). На Omniglot и в английской Википедии — U+04C0. В русской Википедии — смесь U+04C0, U+04CF и латиницы (подробно — 5.2).
11. **Число согласных.** 70 у Словаря-2007, 81 у PHOIBLE, 74–82 у английской Википедии, 76 фактических единиц в данных Surrey (см. 4.1).
12. **Фарингализация.** Словарь-2007 считает её супрасегментной, PHOIBLE — сегментным признаком (см. 4.1).
13. **Ударение или тон.** Словарь-2007 — «динамическое и свободное»; английская Википедия — «high tone».

**Несоответствия внутри источников и заметок.**

- Словарь-2007 заявляет 70 согласных, а в его табл. 2 исследователь насчитал 69 клеток. Причина **не установлена**.
- LD-сравн называет хӀ «звонким ларингалом» в примечании про хьӀ, а в своей же таблице ставит хӀ в строку «глухой».
- «св» есть среди начальных графем печатного словаря, при этом sʷ нет ни в одной транскрипции заглавных слов онлайн-словаря. Аналогично гъв, св, цв даны в LD-прим с примерами (бигъвда, свас, цвас), но в заглавных словах Surrey их звуков нет. Как в словарной транскрипции передаются слова на «св», **не установлено**.
- В LD-прим одно и то же слово «доги» переведено как «осел» (строка Г) и как «ишак» (строка Д).
- В рабочих заметках по фонологии значения ккъ, ццӀ, щ, ккъӀ, ккъӀв и щв записаны с обычным двоеточием (q:’, c:’, š:, š:ʷ). В рабочих заметках по Unicode сказано, что LD-сравн пишет долготу знаком ː U+02D0 и что двоеточие U+003A в проверенных источниках как знак долготы не найдено. В отчёте эти значения оставлены как в заметках. Каким символом они набраны в самом PDF, **не установлено**.
- Счёт U+0049 в LD-прим: в рабочих заметках по фонологии — 160 (в арчинских словах и названиях букв), в рабочих заметках по Unicode — 159 «рядом с кириллическими буквами». Вероятно, считались разные множества, но в заметках это не объяснено.
- Рабочие заметки по фонологии пишет, что «в PDF-файлах LangueDOC» палочка набрана латинской I. Для LD-прим и LD-особ это верно. Но в LD-сравн, по рабочим заметкам по Unicode, в прозе и таблице признаков стоит U+04C0 (36 раз), а латинская I — только в ячейках таблицы согласных (см. 5.2).
- По русской Википедии: рабочие заметки по фонологии упоминают в ней палочку, набранную латинскими буквами («XI, хӀ»), а побайтовая проверка в заметках по Unicode нашла в статье только одну латинскую I внутри кириллического слова (`{{Lang-aqc|аршаттен чIат}}`). Есть ли в таблице алфавита латинская «X» вместо кириллической «Х», не проверено.
- В рабочих заметках по фонологии сказано, что вне списка LD-прим подтверждаются «ещё девять сочетаний», но перечислено десять (ъ, ччӀ, дв, ссв, цӀв, цц, ль, ииӀ, ееӀ, ууӀ). В таблице этих дополнительных сочетаний есть ещё бв и аь, всего двенадцать.

**Не установлено или не проверено.**

- Собственные формулировки и цифры работ Кибрика и др. 1977, Kibrik 1994, Кибрика и Кодзасова 1990, Bond и др. 2016, гл. 2: эти работы не открывались.
- Есть ли у арчинского ударения тональная составляющая (по первичному фонетическому описанию).
- Статус буквы ф и запись заимствований со звуком [ф].
- Какая редакция (с «э» или без) использовалась в публикациях после 2007 г.
- Частотность графем и функций палочки по связным текстам: считались только заглавные слова словаря.
- Примеры для ккъӀв, ччӀ, дв, ссв, ииӀ, ееӀ, ууӀ, ль, аь: в открытых источниках их нет.
- Значения слов даъи́м, наъи́б, суъа́л, мела́ъик, кьекьдут, ва́бво-ва́дйоо, апи́цер, апи́рацийа, чIаIпIа́IтI, хьIва́лур, пу́IрщыхъIат: по карточкам не выписывались.
- Аварские значения: первоисточники не открывались. Как в аварском пишутся лабиализованные согласные, не установлено.
- Полный печатный PDF постранично не просматривался. Перечня букв алфавита в предисловии и в разделе «Как пользоваться словарём» (с. 1–20) не найдено.

---

[← 3. Документированные кириллические орфографии](03-cyrillic-orthographies.md) · [Содержание](README.md) · [5. Unicode и цифровая запись →](05-unicode.md)
