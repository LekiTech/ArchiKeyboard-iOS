# Archi Keyboard for iOS

Research towards a native iOS keyboard for the Archi language (арчинский
язык, ISO 639-3 `aqc`), a [LekiTech](https://github.com/LekiTech) project
next to the Avar, Lezgi, Dargwa, Kumyk, Tabasaran, Lak, Aghul, Rutul,
Tsakhur and Nogai keyboards.

**Status: research only. There is no keyboard yet** — no layout has been
chosen, no code written and no dictionary built.

> **По-русски.** Здесь лежит исследование арчинской письменности и способов
> набора арчинского текста: [docs/research](docs/research/README.md).
> Клавиатуры пока нет, ни одна раскладка не выбрана. Если вы пишете
> по-арчински, замечания и поправки очень нужны — их можно оставить в Issues
> этого репозитория.
>
> **Имран Гаджилов (@gdzhlv)**, носитель арчинского языка из села Алчуниб,
> предложил альтернативную практическую раскладку арчинской клавиатуры,
> включая дополнительные клавиши и варианты символов при долгом нажатии.

## What the research found

- **The language.** Archi is a Lezgic language that stands apart inside its
  branch, spoken by about 1,200 people in the hamlets of Archib
  (Charodinsky District, Dagestan).
- **Writing.** There is no generally accepted writing system. A practical
  Cyrillic orthography on the Avar model was proposed in 2006–2007 by the
  Moscow State University expedition (A. E. Kibrik, M. A. Daniel,
  S. V. Kodzasov) and used in the 2007 Archi dictionary of the Surrey
  Morphology Group. Two editions of it differ in one letter.
- **Letters.** 28–29 Russian letters and the palochka. Complex sounds are
  written as sequences of two to five characters (кӀ, хъ, къӀ, ххьӀв);
  Unicode has no single characters for them.
- **Palochka.** It is needed in 42.5 % of the dictionary's headwords, and
  the sources encode it with four different characters.
- **Keyboards.** No keyboard for Archi Cyrillic was found on any of the
  platforms checked.
- **Two approaches, neither chosen.** One is the set of requirements that
  follow from the documented orthography. The other is the layout proposed
  by Imran Gadzhilov, a native speaker: the Russian ЙЦУКЕН layout with an
  extra row and ready-made letter pairs on a long press. Counted on the
  dictionary's
  headword list, the ready pairs save about 10 % of the key actions; for
  connected text this has not been checked.
- **Data.** The Surrey dictionary (4,644 entries) is the main lexical
  resource, but it carries no licence. All openly available connected text
  is written in transcription, and there are no frequency counts for the
  Cyrillic spelling.

## The report

The report is in Russian, in twenty sections:
[docs/research](docs/research/README.md). Its first page gives the summary
and the table of contents.

- Sections 1–5: the language, the history of its writing, the documented
  Cyrillic orthographies, the letters and letter sequences, Unicode.
- Sections 6–9: Imran Gadzhilov's layout, transcribed from his images and
  compared with the documented orthography.
- Sections 10–15: existing input tools, dictionaries, morphology, text
  corpora, frequency data, researchers and publications.
- Sections 16–20: disagreements between sources, questions for the speaker,
  gaps of the research, the two approaches side by side, conclusions and
  open decisions.

Every statement says how it is known: seen on the layout images, confirmed
by a linguistic source, inferred, or not verified. Sources are linked where
they are used. The report quotes single words as examples; it contains no
word list and no dictionary data.

## The alternative layout and its author

**Imran Gadzhilov (@gdzhlv)**, a native speaker of Archi from the village of
Alchunib, proposed an alternative practical layout for the Archi keyboard,
including additional keys and character variants on a long press.

He is the author of this variant of the layout. The Cyrillic orthography
itself was developed by the researchers named above; see sections 2, 3 and
6 of the report.

## License

All rights reserved — see [LICENSE](LICENSE). Quoted sources remain under
the terms of their authors and publishers.
