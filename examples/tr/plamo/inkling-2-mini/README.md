# examples/tr/plamo/inkling-2-mini/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: inkling-2-mini-sq-20 (Thinking Machines' Inkling 2 Mini, 26.4B total and 3.4B active per token, MoE whose middle layers run three times per token, Strata's SQ-20 quantization, the number being its approximate required RAM in GB, run with Strata), its context set to 131,072 tokens, more than PLaMo's 32,768 that the whole text and its translation need in one request
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), no CoT (`--no-think`) and the server's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/. Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language. It kept the source's 99 lines, each with its speaker, in all but ten:

- **Chinese**: merges Camille's lines 13 and 15 into one and drops Luc's `Okay.` between them (97 lines).
- **Malayalam**: merges Camille's lines 61 and 63 into one and drops Luc's `Yes...` between them (97 lines).
- **Urdu**: on line 28, gives Luc's `Exactly! Why this extra step?` to Camille, then repeats it as Luc's (100 lines); later gives Luc's `The famous Abbe limit!` (line 64) to Camille.
- **Lithuanian**: after the last line, appends two glossary entries as JSON (`"probability of presence": "buvimo tikimybė",` and the next), closed with `}` (101 lines).
- **Uzbek**: gives Luc's line 22 to Camille, and ends with a `}` on a line of its own (100 lines).
- **Japanese**: gives Camille's line 31 to Luc, with a note naming her inside the line (`Luc: カミーユ（訳注：Camille）: ...`).
- **Korean**: gives Luc's line 42 to Camille.
- **Marathi**: gives Camille's line 43 to Luc.
- **Arabic** and **Russian**: write the speaker names in the target script (`كاميل`, `لوك`; `Камиль`, `Люк`), in the right order.

The Lithuanian and Uzbek endings are part of a wider pattern: in 20 languages the last line ends with a stray `"`, as if closing a JSON string, and Estonian's also with `}`.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| French | 93.4 | No defects mentioned; praise only |
| Spanish | 92.7 | Minor filler adaptation issues |
| Dutch | 85.8 | Awkward phrasing and literalisms |
| Chinese (Traditional) | 83.8 | Unnatural phrasing and missed localization |
| Persian | 81.5 | unnatural phrasing and literal calques |
| Vietnamese | 81.1 | Unnatural fluency and pronoun inconsistency |
| Chinese | 80.1 | Minor lexical error and stiff flow |
| Indonesian | 79.9 | Mechanical tone and inconsistent pronouns |
| Russian | 79.5 | Significant linguistic awkwardness and literal translation errors |
| Italian | 78.0 | Unnatural phrasing and stiff flow |
| Thai | 77.7 | Significant lack of fluency and naturalness |
| Polish | 77.5 | Grammatical errors and awkward phrasing |
| Croatian | 76.2 | Severe grammatical errors and lexical mistranslations |
| Catalan | 75.8 | Fluency issues and specific inaccuracies |
| German | 75.1 | Grammatical errors and non-existent words |
| Serbian | 75.0 | Grammatical errors and unnatural phrasing |
| Bulgarian | 74.5 | Untranslated English word and awkward phrasing |
| Japanese | 72.6 | Speaker tag inconsistency and meta-commentary |
| Malay | 72.5 | Lexical inaccuracies and unnatural phrasing |
| Arabic | 72.2 | Major grammatical and transliteration errors |
| Korean | 72.0 | Inappropriate tone and interjections |
| Slovak | 71.7 | Severe linguistic errors render text incomprehensible |
| Slovene | 71.2 | Significant linguistic inaccuracies and unnatural phrasing |
| Lithuanian | 70.1 | Numerous grammatical errors and mixed JSON |
| Kazakh | 68.8 | Significant linguistic friction and unnatural phrasing |
| Bengali | 68.7 | Major defects including language leakage and spelling errors |
| Hindi | 65.8 | Flawed fluency and naturalness |
| Nepali | 65.0 | Severe fluency and terminology issues |
| Swahili | 63.6 | Severe grammatical and syntactic breakdowns |
| Tamil | 60.2 | Severe grammatical errors and mixed scripts |
| Marathi | 59.2 | Severe grammatical errors and incorrect terminology |
| Hebrew | 59.1 | Systematic substitution of "המסורת" for fillers |
| Uzbek | 58.7 | Severe scientific and semantic errors |
| Hungarian | 56.2 | Mixed-language artifact and multiple semantic errors |
| Tagalog | 56.2 | Flawed translation with severe errors |
| Latvian | 55.9 | Severe grammatical and terminology errors |
| Azerbaijani | 55.2 | Severe grammatical and lexical errors |
| Belarusian | 54.3 | Severe semantic and grammatical errors |
| Cebuano | 53.5 | Incomprehensible machine-generated word salad |
| Georgian | 52.7 | Severe linguistic errors and nonsensical interjections |
| Urdu | 51.8 | Severe grammatical and terminology errors |
| Javanese | 50.9 | Systematic misuse of "Ojo" reverses dialogue meaning |
| Burmese | 50.5 | Severe scientific terminology errors |
| Gujarati | 49.5 | Severe code-switching and broken syntax |
| Malayalam | 49.5 | Garbled meaning and untranslated English terms |
| Estonian | 49.3 | Severe grammatical and vocabulary errors |
| Armenian | 45.9 | Severe untranslated English words and broken syntax |
| Punjabi | 45.4 | Severe hallucination and nonsense |
| Khmer | 44.3 | Severe terminology errors and hallucinations |
| Telugu | 42.7 | Severe grammatical and lexical errors |
| Basque | 41.9 | Severe grammatical errors and language mixing |
| Sinhala | 32.8 | Severe Hallucinations and Non-Sense |
