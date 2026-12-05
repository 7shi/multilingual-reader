# examples/tr/plamo/qwen4-35b/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: qwen4 (Qwen4 35B-A3B, MoE, run with Ollama), its context set to 32,768 tokens (`OLLAMA_CONTEXT_LENGTH=32768`), which the whole text and its translation need in one request
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), no CoT (`--no-think`) and the server's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in [onde/](../../onde/). The model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language, and kept the source's 99 lines in all but five:

- **Marathi**: loops on `myndmynd…` after Luc's opening line on line 4, then writes its own commentary (`Lyne correction: keeping faithful`, `Final translation:`) and starts the opening again four times (30 lines).
- **Punjabi**: on line 6, Luc's line on particles as waves, switches to the English `something something …` and stops (6 lines).
- **Arabic**: 102 lines. A stray `لوك:learning` on line 66, and Luc's line about the wavelength split in three on lines 74-76 with a Camille `…` between the parts.
- **Malayalam**: 101 lines. Camille's `Yes...` on line 47 is followed by `(തുടരുന്നു)` ("continuing") and a second `Yes...`. On line 9, a garbled `STHASTHA` in Camille's answer. On line 81 it also gives Luc's `Super-resolution isn't magic.` to Camille.
- **Georgian**: 97 lines. Luc's line on the wavelength limit and Camille's `Hmm hmm.` after it are skipped, and Luc's next line, `But... be careful`, goes to Camille.

Chinese characters are left in the text of about twenty other languages, a few characters each (22 in Thai), and Hangul in Japanese (6).

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 83.2 | Mixed-language glitch and awkward phrasing |
| Catalan | 81.2 | Unnatural phrasing and awkward lexical choices |
| Lithuanian | 80.2 | Grammatical errors and awkward phrasing |
| Vietnamese | 79.8 | Stiff and unnatural phrasing |
| Chinese | 77.7 | Presence of untranslated English words |
| German | 77.5 | Unnatural calques and non-idiomatic phrasing |
| French | 77.5 | Mixed-language errors |
| Uzbek | 75.5 | Stiff phrasing and lack of naturalness |
| Italian | 74.8 | Grammar error and language mixing |
| Russian | 74.6 | Foreign language intrusions disrupt coherence |
| Slovak | 73.8 | Noticeable "translationese" and grammatical awkwardness |
| Serbian | 73.0 | Mixed-language errors and terminology inconsistencies |
| Indonesian | 72.4 | Mixed-language intrusions |
| Estonian | 72.0 | Severe grammatical errors and fabricated terms |
| Dutch | 71.9 | Inconsistent language use with English words |
| Gujarati | 71.3 | Unnatural, rigid phrasing and syntax |
| Malay | 70.5 | Intrusion of English words and awkward phrasing |
| Polish | 70.0 | Intrusion of untranslated English text |
| Arabic | 69.7 | Severe mixed language defects |
| Latvian | 68.7 | Severe grammatical and lexical errors |
| Hindi | 68.6 | Language mixing and typographical errors |
| Croatian | 67.8 | Contains Chinese characters and non-Croatian words |
| Persian | 67.2 | English code-switching breaks coherence |
| Nepali | 66.5 | Severe grammatical errors and language contamination |
| Armenian | 65.6 | Pervasive gibberish tokens break intelligibility |
| Bengali | 63.7 | Severe code-switching with Chinese and English intrusions |
| Chinese (Traditional) | 63.1 | Sporadic inclusion of untranslated foreign words and characters |
| Kazakh | 62.9 | Severe linguistic errors and nonsensical word choices |
| Urdu | 61.2 | Severe Chinese character intrusions |
| Belarusian | 60.9 | Severe typographical and orthographic errors |
| Azerbaijani | 60.5 | Severe lexical and grammatical errors |
| Telugu | 60.5 | Severe foreign language intrusions |
| Bulgarian | 59.6 | Severe mixed language artifacts and semantic errors |
| Swahili | 59.4 | Severe scientific inaccuracies and lexical errors |
| Tagalog | 57.9 | Severe grammatical errors and vocabulary misuse |
| Khmer | 57.5 | Presence of Chinese characters and untranslated English |
| Basque | 56.8 | Severe Spanish contamination and grammatical errors |
| Slovene | 55.5 | Untranslated Chinese characters and garbled phrases |
| Sinhala | 54.5 | Severe code-switching and Chinese characters |
| Georgian | 53.4 | Severe mixed-language errors (Chinese) and grammar flaws |
| Tamil | 52.0 | Severely flawed with mixed languages and structural defects |
| Burmese | 51.7 | Severe mixed language and grammar errors |
| Hungarian | 50.7 | Severe code-switching with foreign languages |
| Korean | 50.7 | Severe structural defects and significant language mixing |
| Japanese | 50.5 | Severe Chinese and Korean code-switching |
| Punjabi | 50.0 | Severe truncation with placeholder text |
| Malayalam | 49.8 | Severe mixed-language intrusions and broken syntax |
| Thai | 49.2 | Heavy mixed-language intrusions |
| Cebuano | 49.1 | Severe code-switching and inconsistent terminology |
| Hebrew | 47.4 | Extensive untranslated English fragments |
| Javanese | 46.6 | Severe mixed language defects |
| Marathi | 14.2 | Severe structural defects and incomplete segments |
