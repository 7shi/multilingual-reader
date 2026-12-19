# examples/tr/plamo/mistral-5-nano/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: Mistral AI's Mistral 5 Nano (95B-A6.7B, MoE; a preview released on 2026-12-17), through OpenRouter (`mistralai/mistral-5-nano`)
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), thinking not turned off (no `--no-think`) and the API's default temperature, as for the other API models, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/. Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all of them, with each line's speaker as in the source and no line skipped, repeated, split or joined. Text in another language is left in a number of lines:

- **English**:
  - **Russian**: `absolutely fundamental` in Camille's line 7 (`Это absolutely fundamental вопрос`).
  - **Kazakh**: `fundamental` on line 63.
  - **Armenian**: `tense` in place of the end of a word on line 37 (`համեմա tense`), and `Precisely` on line 63.
  - **Belarusian**: `nature` run into the word before it on line 80 (`разуменненature`).
  - **Persian** and **Malayalam**: `wow!` for Luc's line 38.
  - **Hindi**: glosses `साई स्क्वायर` with `(psi squared)` on line 17.
  - **Khmer**: `រលក evanescent` for "evanescent waves" (line 72) and `ស-concepts` on line 88.
  - **Burmese**: `podcast` in Camille's opening line (line 1).
  - **Cebuano**: English words in several lines, such as `welcome` and `well` (line 1), `proportionally` (37), `clever` (74), `Incredible` (84) and `Absolutely` (91).
- **Turkish**:
  - **Sinhala**: `herkes` ("everyone") on line 4.
  - **Malayalam**: `öyle?` for Camille's "Ah yes?" on line 19.
  - **Uzbek**: `gerçekten` ("really") on line 68.

Khmer and Burmese also leave the names Born, Heisenberg and Abbe in Latin script, and Bulgarian keeps the speaker names Camille and Luc in Latin script, in the labels and in the text.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Catalan | 92.0 | Excellent quality with no named shortcomings |
| Polish | 91.4 | Scattered minor errors confined to one to three lines |
| French | 91.3 | Mixed quantum physics and optics concepts |
| Croatian | 91.2 | Slightly literal phrasing |
| Dutch | 91.1 | Minor stylistic hesitations and calques |
| Slovak | 91.0 | Slightly rigid translation style |
| Chinese (Traditional) | 90.5 | Slightly literal phrasing |
| Indonesian | 90.3 | Slightly unnatural phrasing and literal translation artifacts |
| Chinese | 89.9 | Occasional stiffness in sentence structures |
| Lithuanian | 89.8 | Slightly stiff conversational fillers |
| German | 89.7 | Translationese and non-standard terms |
| Serbian | 89.4 | Minor awkwardness in Fluency & Naturalness |
| Thai | 89.1 | Mostly meets criterion |
| Bulgarian | 88.8 | Minor awkwardness in transitional sentences |
| Italian | 88.4 | minor stylistic inconsistencies and unnatural phrasing |
| Japanese | 88.0 | Slightly stiff and unnatural dialogue |
| Malay | 87.1 | Issues with fluency and naturalness |
| Estonian | 86.9 | Slightly stiff fluency and minor terminology inconsistencies |
| Arabic | 86.8 | Mostly meets criteria with minor scattered issues |
| Vietnamese | 86.2 | Phrasing feels slightly translated |
| Slovene | 86.1 | Slightly stiff phrasing |
| Gujarati | 85.4 | Slightly awkward phrasing |
| Hindi | 85.3 | Mostly met with minor scattered flaws |
| Azerbaijani | 85.2 | Stiff phrasing lacks naturalness |
| Korean | 85.2 | Slightly stiff phrasing reduces naturalness |
| Persian | 85.0 | minor literal phrasing |
| Latvian | 84.5 | Slightly stiff phrasing and literal syntax |
| Spanish | 83.8 | Terminology mostly met with minor issues |
| Hebrew | 83.8 | Stiff phrasing |
| Hungarian | 83.8 | Stiff phrasing lacks naturalness |
| Urdu | 83.6 | Stiff phrasing and repetitive fillers |
| Marathi | 83.0 | Slightly stiff phrasing |
| Tamil | 83.0 | mostly meets criteria with minor scattered issues |
| Nepali | 82.8 | Slightly stiff phrasing |
| Russian | 82.8 | English "absolutely fundamental" left in line 7 |
| Georgian | 79.8 | Not natural and polished |
| Punjabi | 78.1 | Somewhat rigid and literal phrasing |
| Burmese | 77.5 | Stiff and mechanically constructed phrasing |
| Belarusian | 76.2 | Mechanical phrasing and terminology inconsistencies |
| Bengali | 76.2 | Inconsistent terminology and transliteration |
| Malayalam | 76.2 | Major structural and linguistic defects |
| Tagalog | 75.8 | Awkward literal syntax and poor naturalness |
| Swahili | 75.5 | Awkward literal phrasing |
| Armenian | 75.3 | Awkward or non-native phrasing |
| Basque | 75.0 | Mechanical phrasing and stiff dialogue |
| Uzbek | 74.5 | Turkish "gerçekten" in line 68; stiff phrasing |
| Kazakh | 73.8 | English "fundamental" left in line 63; stiff phrasing |
| Khmer | 72.7 | Inconsistent fluency and naturalness due to awkward phrasing |
| Telugu | 71.2 | Severely flawed fluency and terminology |
| Javanese | 69.9 | Unnatural, rigid sentence structures |
| Sinhala | 64.2 | Severe lack of fluency and naturalness |
| Cebuano | 58.0 | English words left in (welcome, proportionally, clever, Incredible, Absolutely) |
