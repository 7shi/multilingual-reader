# examples/tr/plamo/deepseek-v4.1-flash-1214/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: DeepSeek V4.1 Flash, the 2026-12-14 snapshot, through OpenRouter (`deepseek/deepseek-v4.1-flash-1214`)
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), thinking not turned off (no `--no-think`) and the API's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/, which has the earlier build as [onde/deepseek-v4.1-flash](../../onde/deepseek-v4.1-flash/) (`deepseek/deepseek-v4.1-flash`, translated in October 2026). Unlike the line-by-line translation there (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all of them, with each line's speaker as in the source and no line skipped, repeated, split or joined. The labels that [onde/deepseek-v4.1-flash](../../onde/deepseek-v4.1-flash/) drops in every language, and the back-channel it overwrites with the line before, do not occur here. Text in another language or script is left in a few lines:

- **Russian**: line 88, Luc's remark on how the concepts are woven together, is left in English after the label (`Люк: Fascinating — fascinating to see how all these concepts, …`).
- **Thai**: the Chinese `它具有` ("it has") in Camille's line 37.
- **Bengali**: the Arabic-script `سطح` ("surface") in `পানির سطحের` on line 6.
- **Persian**: the English `linked` on line 27.
- **Hindi**: glosses `साई स्क्वायर` with `(psi squared)` (lines 17 and 33).
- **Khmer**: `រលក evanescent` for "evanescent waves" (line 72).

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 94.5 | Excellent technical accuracy and fluency |
| French | 94.0 | Virtually no structural defects or major errors |
| Slovak | 91.1 | Adheres too closely to English syntax |
| Serbian | 90.5 | Slight stiffness in phrasing |
| Catalan | 90.2 | Occasional phrasing less idiomatic than native speech |
| Italian | 90.2 | Slight syntactic rigidity |
| Chinese (Traditional) | 90.0 | Retention of stiff "translationese" phrasing |
| Indonesian | 89.8 | Awkwardly literal phrasing reduces naturalness |
| Polish | 89.2 | minor stylistic rigidity and literal phrasing |
| Dutch | 89.1 | Minor fluency issues |
| Bulgarian | 88.8 | Occasional stiffness and literalisms |
| Malay | 88.6 | Slightly awkward lexical choices and phrasing |
| Japanese | 88.5 | Translationese hinders fluency |
| Hungarian | 88.2 | Occasional slight stiffness in sentence structures |
| German | 88.0 | Slightly stiff phrasing and less idiomatic flow |
| Armenian | 88.0 | Slight stiffness in phrasing and punctuation artifacts |
| Vietnamese | 87.9 | Translationese style and stiff syntax |
| Croatian | 87.7 | Minor stiffness in phrasing and tone |
| Georgian | 87.7 | Slightly stiff phrasing and formal tone |
| Korean | 87.6 | Unidiomatic phrasing and unnatural transliteration of $\psi$ |
| Chinese | 87.3 | Slightly rigid phrasing |
| Latvian | 87.2 | Slight awkwardness and literalness |
| Estonian | 87.0 | Slightly stiff phrasing |
| Belarusian | 86.7 | Occasional stiffness in phrasing |
| Lithuanian | 86.6 | Slightly stiff phrasing |
| Arabic | 86.3 | Noticeable foreignizing tone and literal interjections disrupt naturalness |
| Azerbaijani | 86.3 | Lacks conversational naturalness |
| Hindi | 85.8 | Literal conversational fillers and rigid syntax |
| Uzbek | 85.8 | awkward phrasing and syntax |
| Gujarati | 84.7 | Lacks natural flow |
| Malayalam | 84.7 | Fluency issues due to stiff syntax |
| Slovene | 84.7 | Occasional meaning errors and awkward phrasing |
| Marathi | 84.0 | Stiff and literal phrasing |
| Tamil | 83.5 | Rigid and overly literal phrasing |
| Kazakh | 83.4 | Literal phrasing lacking idiomatic ease |
| Swahili | 83.4 | Overly literal and awkward phrasing reduces fluency |
| Thai | 83.3 | Contains untranslated Chinese text |
| Hebrew | 83.0 | Stiff and unnatural fluency |
| Javanese | 82.4 | Literal calques disrupt fluency |
| Khmer | 82.0 | Fluent but stiff dialogue |
| Sinhala | 81.6 | Literal phrasing and register mismatch |
| Urdu | 81.5 | Translationese |
| Punjabi | 80.5 | Stiff phrasing and imprecise terminology |
| Bengali | 80.3 | Inconsistent tone and register |
| Basque | 80.3 | Lexical inaccuracy regarding "clever" |
| Burmese | 80.0 | Unnatural conversational flow |
| Persian | 79.5 | Untranslated English word "linked" present in Persian text |
| Russian | 78.6 | English sentence in Russian text |
| Tagalog | 78.1 | Rigid literalness and non-standard terminology |
| Cebuano | 76.2 | Stilted formal tone |
| Telugu | 75.0 | Unnatural phrasing and literal calques |
| Nepali | 74.8 | Rigid syntax and poor fluency |
