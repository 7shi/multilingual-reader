# examples/tr/plamo/muse-glimmer-1.5/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: Meta's Muse Glimmer 1.5, through OpenRouter (`meta/muse-glimmer-1.5`)
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), thinking not turned off (no `--no-think`) and the API's default temperature, as for the other API models, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/, which has the earlier version, Muse Glimmer 1.0 (30B, dense) on Ollama, as [onde/muse-glimmer](../../onde/muse-glimmer/). Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all of them, with each line's speaker as in the source and no line skipped, repeated, split or joined. Korean leaves out the speaker label on Luc's line 10 (`: 그렇군요...`), and Khmer spells Luc's label `ល្យុក` up to line 44 and `លុក` from line 46 on.

Letters drop out of words, speaker labels among them:

- **Armenian**: throughout, as in `ֆիիկայում` for `ֆիզիկայում` ("in physics") and `ւղարկում` on line 1, and in the labels `Կաիլ`, `Կամի` (Camille, lines 1, 31, 37, 57, 71, 99) and `յուկ` (Luc, lines 36, 80).
- **Burmese**: in places, Camille's label among them (`ကာမီ်` on lines 1 and 19, `ကာမလ်` on lines 27 and 35) and Luc's on line 18.
- **Tamil**: Camille's label `காில்` on lines 45 and 81.
- **Japanese**: `子、例えば電子` for `粒子、例えば電子` on line 6, and Camille's label `カミー` on lines 1 and 3.

Text in another language or script is left in a number of lines:

- **English**:
  - **Azerbaijani**, **Estonian**, **Basque**, **Uzbek** and **Tagalog**: `implacable` on line 29; Azerbaijani, Estonian and Basque also leave `echo` on line 83.
  - **Russian**: `enormously` (line 60) and `crucial` (line 69).
  - **Marathi**: `undulate` on line 6.
  - **Hindi**: glosses `साई स्क्वायर` with `(psi squared)` on line 17, and `E squared` on line 37, as do **Bengali** and **Urdu**.
  - **Malayalam** and **Tamil**: `lambda over two` on lines 66 and 70.
  - **Vietnamese**: `perplexing` on line 9, and `Wow` for Luc's line 38.
  - **Indonesian** and **Malay**: `gelombang evanescent` on line 72, as does **Khmer** (`evanescent`); Malay also leaves `well` on line 1.
  - **Cebuano**: English words in several lines, such as `welcome` (line 1), `screen` (20), `coincidence` (42), `stop` (56) and `Incredible` (84), the last also in **Basque**.
  - **Tagalog**: English words in several lines, such as `established` (line 9), `phenomenon` (18), `pattern` (22) and `tool` (94).
- **Other languages and scripts**:
  - **Marathi**: the Portuguese `fenômeno` on line 18.
  - **Georgian**: the Russian `широки` (line 45) and `слушает` (line 91).
  - **Malayalam**: Cyrillic letters in `ഹൈзенബർഗ്` (Heisenberg, line 56).
  - **Sinhala**: Hebrew letters in `וואව්` for Luc's "Wow." on line 38, and an Arabic-script `پژ` on line 83.
  - **Burmese**: Georgian letters on line 42 (`မთხვევ`), Arabic-script `پد` on line 61 and a Sinhala letter on line 87.
  - **Khmer**: a stray Latin `erg` where "somewhere" stands, on lines 12 and 31.

Khmer and Burmese also leave the names Born, Heisenberg and Abbe in Latin script, and Bulgarian keeps the speaker names Camille and Luc in Latin script, in the labels and in the text.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 93.7 | Minor lack of naturalness |
| Catalan | 93.2 | Minor syntactic stiffness |
| French | 91.2 | Slightly formal moments in casual dialogue |
| Dutch | 88.7 | Translation-heavy and unnaturally literal phrasing |
| Chinese (Traditional) | 87.0 | Fluency and naturalness issues with colloquialisms |
| Indonesian | 86.2 | minor calques from English structures |
| Persian | 85.6 | Literal translation artifacts and stiffness |
| Bulgarian | 85.4 | Unnatural phrasing suggests literal translation style |
| Polish | 85.4 | Awkward phrasing and literal calques |
| Malay | 85.1 | Translationese artifacts and unnatural phrasing |
| Chinese | 84.4 | Awkward phrasing and insufficient localization |
| Hindi | 84.3 | Literal phrasing and awkward flow |
| Slovak | 84.1 | Literal sentence structure causes unnatural phrasing |
| Serbian | 83.8 | Noticeably stiff and unnatural phrasing |
| Slovene | 83.5 | Grammatical errors and awkward phrasing |
| Arabic | 83.2 | Grammatical errors and unnatural phrasing |
| Italian | 83.2 | Slight syntactic stiffness |
| German | 81.7 | Inconsistent grammatical precision |
| Hungarian | 81.3 | Awkward idiomatic phrasing disrupts flow |
| Japanese | 81.2 | Numerous glaring typos |
| Thai | 80.9 | Grammatical errors and inconsistent gender |
| Lithuanian | 79.7 | Lacks fluency due to literal phrasing |
| Latvian | 78.9 | Literal and unidiomatic phrasing |
| Croatian | 78.1 | Literal calques and minor vocabulary choices |
| Hebrew | 76.8 | Mechanical errors and awkward phrasing |
| Gujarati | 76.2 | Awkward phrasing and robotic tone |
| Russian | 75.8 | Jarring English artifacts |
| Malayalam | 74.8 | Significant typos and unnatural phrasing |
| Nepali | 74.8 | Awkward literal phrasing |
| Punjabi | 74.3 | pervasive typographical and orthographic errors |
| Vietnamese | 73.4 | Retains English words like Wow |
| Estonian | 73.2 | Untranslated English word 'Implacable' |
| Uzbek | 73.1 | Severe grammatical errors and untranslated English terms |
| Korean | 72.2 | Frequent omission of names and symbols |
| Javanese | 71.8 | Inconsistent register usage |
| Georgian | 71.3 | Inconsistent language and mechanical errors |
| Swahili | 69.8 | Pervasive lexical inaccuracies and terminology errors |
| Urdu | 69.8 | Critical misuse of "ہم" for "Hmm" |
| Marathi | 68.5 | Significant fluency issues and awkward phrasing |
| Tamil | 67.6 | Pervasive typographical errors and inaccurate terminology |
| Bengali | 67.5 | Inaccurate technical terminology and unnatural phrasing |
| Tagalog | 67.5 | Awkward literal phrasing and inaccurate terminology |
| Azerbaijani | 67.4 | Severe linguistic and terminology errors |
| Telugu | 65.8 | Severe terminology errors and grammatical flaws |
| Sinhala | 65.7 | Incoherent due to Hebrew fragments and major errors |
| Belarusian | 65.6 | Severe lexical errors and unnatural phrasing |
| Kazakh | 64.7 | Grammar errors and inaccurate terminology |
| Cebuano | 63.2 | Severe lexical and grammatical errors |
| Basque | 63.0 | Fundamentally flawed and largely incomprehensible |
| Khmer | 57.2 | Severely flawed and unusable |
| Armenian | 54.1 | Catastrophic accuracy and terminology failures |
| Burmese | 49.8 | Severe orthographic and typographical errors |
