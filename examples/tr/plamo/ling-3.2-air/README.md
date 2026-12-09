# examples/tr/plamo/ling-3.2-air/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: ling-3.2-air-sq-96 (inclusionAI's [Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air), 124B total and 5.5B active per token, MoE, Strata's SQ-96 quantization, the number being its approximate required RAM in GB, run with Strata), its context set to 131,072 tokens, more than PLaMo's 32,768 that the whole text and its translation need in one request
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), no CoT (`--no-think`) and the server's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/. Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all but four, each of which loops until the output stops:

- **Basque**: on line 7, Camille's answer, loops on the English `because` after translating its start (7 lines).
- **Armenian**: on line 12, Luc's line on the wave of possibilities, loops on `որպես` ("as") (12 lines).
- **Burmese**: on line 4, Luc's introduction, repeats a phrase (`နေ့နေ့ရဲ့ အကြံပြုချက်တစ်ခု၊ ဒါမှမဟုတ် အချိန်တွေ့ရှိ`) (4 lines).
- **Sinhala**: on line 6, Luc's line on particles as waves, loops on `තියෙනී` (6 lines).

Of the others, **Azerbaijani** keeps the 99 lines but gives Camille's `Okay.` (line 73) to Luc, so Luc speaks three lines in a row. **Cebuano** leaves one Chinese word (`存在`, "exist") in line 6.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 92.2 | Minor stylistic choices scattered across one to three lines |
| French | 90.8 | Slightly less idiomatic phrasing |
| German | 86.8 | Rigid literal syntax and unnatural dialogue |
| Vietnamese | 86.5 | awkward conversational fillers |
| Italian | 86.3 | Slightly stiff phrasing |
| Japanese | 86.2 | Slightly stiff literal phrasing |
| Dutch | 86.1 | Noticeable calques from English |
| Arabic | 85.7 | Syntactic stiffness and unnatural phrasing |
| Thai | 84.4 | Awkward phrasing and literal translations reduce fluency |
| Chinese (Traditional) | 84.4 | Awkward phrasing and literal translations |
| Russian | 83.8 | Pervasive translationese and grammatical errors |
| Korean | 82.1 | Inconsistent honorifics and awkward phrasing |
| Indonesian | 81.8 | Lacks conversational fluency and naturalness |
| Catalan | 80.8 | Translationese and lexical errors |
| Malay | 80.6 | Lacks fluency and naturalness due to omissions and literal phrasing |
| Croatian | 79.2 | Persistent grammatical errors and non-standard terminology |
| Chinese | 78.4 | Inclusion of untranslated English |
| Serbian | 76.0 | Fluency issues with grammar and idioms |
| Hungarian | 74.3 | Grammar errors and unnatural phrasing |
| Hindi | 73.5 | Grammatically flawed with incorrect word choices |
| Slovak | 73.0 | Czech intrusion and poor grammar |
| Persian | 72.4 | Pervasive mechanical errors and garbled text |
| Hebrew | 71.1 | Severe grammar and technical mistranslations |
| Belarusian | 70.8 | Severe fluency issues from misuse of transitional filler words |
| Bulgarian | 70.7 | Excessive untranslated English words |
| Urdu | 70.1 | Inconsistent tone and lexical errors |
| Polish | 69.4 | Significant literalism and technical errors |
| Bengali | 65.8 | Frequent misspelling of function words |
| Slovene | 61.6 | Critical semantic errors and translationese |
| Uzbek | 56.6 | Severe grammatical errors and terminology failures |
| Lithuanian | 55.9 | Unintelligible gibberish |
| Tagalog | 55.9 | Severe terminology errors and incomprehensible phrasing |
| Javanese | 55.7 | Severe grammatical errors and nonsensical structure |
| Azerbaijani | 54.0 | Pervasive broken syntax and terminology |
| Estonian | 53.4 | Severe grammatical and terminology errors |
| Latvian | 53.2 | Severe grammatical errors and mixed languages |
| Nepali | 52.2 | Severe machine-translation artifacts and grammar |
| Georgian | 50.7 | Severe grammatical and semantic breakdowns |
| Marathi | 50.4 | Severe grammatical errors and nonsensical phrasing |
| Gujarati | 49.4 | Severe linguistic and scientific errors |
| Punjabi | 48.2 | Severe grammatical errors and garbled wording |
| Kazakh | 43.2 | Severe grammatical errors and unnatural phrasing |
| Tamil | 41.0 | Severe linguistic and technical failures |
| Malayalam | 39.4 | Severe grammatical and terminological breakdown |
| Telugu | 38.5 | Lexical hallucination and invented words |
| Swahili | 37.9 | Complete nonsense and corrupted phrasing |
| Basque | 35.7 | Collapse into repetitive "because" loop |
| Cebuano | 33.3 | Severe hybridization with English |
| Khmer | 33.1 | Severe hallucinations and nonsensical phrasing |
| Armenian | 23.2 | Critically flawed and incomplete with severe errors |
| Sinhala | 17.5 | Translation cut off and descends into gibberish |
| Burmese | 15.0 | Severe repetition and truncation |
