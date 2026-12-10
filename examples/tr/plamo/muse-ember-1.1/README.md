# examples/tr/plamo/muse-ember-1.1/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: Meta's Muse Ember 1.1, through OpenRouter (`meta/muse-ember-1.1:free`)
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), thinking not turned off (no `--no-think`) and the API's default temperature, as for the other API models, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/. Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all of them, with each line's speaker as in the source and no line skipped, repeated, split or joined. A few English words are left in the text:

- **Hindi**: glosses `साई स्क्वायर` with `(psi squared)` (lines 17 and 33).
- **Marathi**: `necessarily` in Camille's question on line 45.
- **Khmer**: `'រលក evanescent'` for "evanescent waves" (line 72).
- **Burmese**: `podcast` in Camille's opening line (line 1).

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 93.3 | mostly met with minor scattered flaws |
| French | 92.2 | No significant revisions needed |
| Croatian | 91.5 | Subtle phrasing choices slightly less idiomatic |
| Italian | 91.2 | Scattered minor flaws across one to three lines |
| Russian | 91.0 | Minor stylistic hindrance to podcast feel |
| German | 90.2 | Minor conversational rigidities |
| Lithuanian | 90.1 | Slightly stiff phrasing and syntax |
| Chinese | 90.0 | Occasional slight translationese |
| Dutch | 89.8 | Inconsistent gendered pronouns for wave function |
| Slovak | 89.8 | Slightly rigid sentence structures |
| Chinese (Traditional) | 89.8 | Excessive redundant clarifying brackets for symbols |
| Catalan | 89.7 | Minor phrasing choices could be polished for idiomatic flow |
| Hungarian | 89.5 | Slightly less idiomatic literal calques |
| Japanese | 89.4 | Slight stiffness in conversational flow |
| Serbian | 89.2 | Minor terminology and fluency issues |
| Vietnamese | 89.1 | Minor stylistic rigidity and Anglicized structure |
| Persian | 88.8 | Occasional stiffness in phrasing |
| Latvian | 88.8 | Occasional stiff filler words and transitions |
| Polish | 88.2 | Somewhat stiff fluency; terms accurate |
| Belarusian | 88.1 | occasionally feels stiff or literal |
| Slovene | 88.1 | Slightly stiff fluency; content complete |
| Malay | 87.9 | Stiff fluency despite complete content |
| Korean | 87.5 | Slightly stiff fluency; content complete |
| Thai | 87.2 | Slightly stiff conversational flow |
| Indonesian | 87.0 | Fluency is the weak point; terms and content intact |
| Hindi | 86.4 | Scattered minor errors confined to one to three lines |
| Basque | 85.8 | Fluency lags behind otherwise sound terms and content |
| Arabic | 84.8 | Scattered minor errors spanning one to three lines |
| Armenian | 84.2 | Slightly awkward and literal phrasing |
| Azerbaijani | 83.7 | Retains a significant degree of "translationese" |
| Javanese | 83.7 | Significant translationese |
| Estonian | 83.4 | Grammatical errors and typos |
| Bulgarian | 82.8 | Stiff and unnatural dialogue style |
| Uzbek | 82.3 | Unnatural phrasing and mechanical syntax |
| Georgian | 82.2 | Awkward phrasing and translationese |
| Urdu | 82.0 | Slightly stilted flow |
| Malayalam | 81.7 | Awkward phrasing and rigid syntax |
| Tamil | 81.4 | Minor scattered issues confined to few lines |
| Kazakh | 81.3 | Awkward phrasing |
| Khmer | 80.8 | Awkward flow and stilted phrasing |
| Hebrew | 80.6 | Stiff fluency with some terminology wobble |
| Marathi | 80.6 | Lack of fluency and naturalness |
| Punjabi | 80.5 | Stiff and mechanical phrasing |
| Tagalog | 79.2 | awkward mixed-language scientific terms |
| Burmese | 79.0 | awkward phrasing and lacks native-like flow |
| Swahili | 78.8 | Heavy reliance on literal phrasing and rigid syntax |
| Sinhala | 78.7 | Notably weak fluency and naturalness |
| Nepali | 78.3 | awkward phrasing and unnatural tone |
| Gujarati | 77.3 | Stiff translated tone lacking organic flow |
| Bengali | 76.5 | Stiff dialogue flow and literal syntax |
| Cebuano | 76.1 | Clunky and unnatural phrasing disrupts dialogue flow |
| Telugu | 67.0 | Awkward phrasing lacks idiomatic flow |
